# 주차 현황 조회 HTTPS/TCP 설계안

기준: 원본 Pages 설계 명세서의 공통 HTTPS 규칙과 통합 결과 코드표, 박은빈 씨의 `메인서버_주차현황조회.md`. 이 문서는 주차 현황 조회를 UDP 보조 서버 대신 주차 서버의 HTTPS 조회로 통일하는 설계안이다. 기존 보고서와 담당자 문서는 아직 수정하지 않았다.

## 전송 방식과 선택 근거

- 앱은 주차 서버 `parking-reservation.example.com:443`에 HTTPS로 접속한다. 전송 계층은 TCP, HTTP 버전은 HTTP/1.1, 문자 인코딩은 UTF-8이다.
- 주차 현황은 화면이 열려 있는 동안 3초마다 다시 조회한다. 가능하면 기존 HTTPS 연결을 재사용한다.
- 팀의 UDP 시험에서는 이 서비스의 조회 조건에서 TCP 방식과 큰 성능 차이를 확인하지 못했다. 성능 수치와 시험 조건은 별도로 제시해야 한다. 현재 요구사항은 기존 HTTPS 조회만으로 처리할 수 있으므로 UDP 포트 `50000`, 애플리케이션 헤더, `sequenceNumber`, UDP에서 HTTPS로 전환하는 절차를 최종 조회 방식에서 사용하지 않는다.
- TCP는 전송 중 패킷 유실을 재전송하지만, 연결 종료나 시간 초과로 앱이 완전한 HTTP 응답을 받지 못하는 상황은 남는다. 이때 앱은 아래의 조회 절차에 따라 새 GET 요청을 보낸다.

## 메시지 규격

| 항목 | 설계 값 |
| --- | --- |
| 요청 메시지 이름 | `PARKING_STATUS_REQ` |
| 응답 메시지 이름 | `PARKING_STATUS_RES` |
| 전체 층 조회 | `GET /api/v1/parking/status` |
| 특정 층 조회 | `GET /api/v1/parking/status?floor={floor}` |
| 요청 본문 | 없음 |
| 요청 헤더 | `Host`, `Authorization: Bearer {token}`, `X-Request-ID` |
| 응답 헤더 | `Content-Type: application/json`, `Content-Length`, 요청의 `X-Request-ID` |
| 응답 본문 | UTF-8 JSON, 최대 16,384바이트 |

`floor`는 선택 항목이며 최대 10바이트 문자열이다. 생략하면 전체 층을 조회한다. `X-Request-ID`는 요청마다 새 UUID를 만들고 응답에서 그대로 돌려받는다. 현황 조회는 예약 상태를 바꾸지 않으므로 `Idempotency-Key`를 사용하지 않는다. HTTP 응답 본문은 `Content-Length`에 적힌 UTF-8 바이트 수만큼 모두 받은 뒤 해석한다. 길이가 맞지 않거나 연결이 중간에 끊긴 응답은 화면에 반영하지 않는다.

요청 예시:

```http
GET /api/v1/parking/status?floor=B1 HTTP/1.1
Host: parking-reservation.example.com
Authorization: Bearer [token]
X-Request-ID: 550e8400-e29b-41d4-a716-446655440000
```

성공 시 `HTTP/1.1 200 OK`, `resultCode: 0`, `message: SUCCESS`를 반환한다. `data.updatedAt`은 서버가 현황을 확인한 시각이다. `data.floors[]`에는 층별 `floor`, `totalSpaces`, `availableCount`, `availableSpaces[]`, `evChargingZones[]`가 들어간다. `availableSpaces[]`의 `spaceId`는 `B1-01` 같은 문자열이며 원소당 최대 16바이트다. 충전 구역에는 `chargerId`와 `status`가 들어간다.

성공 응답 JSON 예시:

```json
{
  "resultCode": 0,
  "message": "SUCCESS",
  "data": {
    "updatedAt": "2026-11-16T10:00:00Z",
    "floors": [
      {
        "floor": "B1",
        "totalSpaces": 50,
        "availableCount": 2,
        "availableSpaces": ["B1-01", "B1-02"],
        "evChargingZones": [
          {"chargerId": "EV-B1-01", "status": "AVAILABLE"},
          {"chargerId": "EV-B1-02", "status": "IN_USE"}
        ]
      }
    ]
  }
}
```

## 화면 갱신과 응답 유실 처리

1. 앱이 현황 화면에 들어오면 즉시 GET 요청을 보낸다. 인증과 층 코드가 유효한 동안 화면이 열려 있으면 3초마다 새 현황을 요청한다.
2. 한 번에 현황 조회 요청 하나만 진행한다. 다음 3초 주기까지 완전한 응답을 받지 못하면 해당 요청을 시간 초과로 처리하고 새 `X-Request-ID`로 GET을 다시 보낸다. 이미 시간이 지난 요청의 응답이 뒤늦게 와도 화면에 적용하지 않는다.
3. `200 / 0` 응답을 받으면 `X-Request-ID`가 현재 요청과 일치하는지 확인한다. `updatedAt`이 현재 화면의 현황보다 오래된 경우에는 반영하지 않는다. 정상 응답을 반영할 때 마지막 갱신 시각도 함께 표시한다.
4. 연결이 끊기거나 응답 일부만 도착하면 그 결과를 폐기하고 다음 3초 주기에 다시 조회한다. 갱신에 실패한 동안 기존 현황을 보여줄 수 있지만, 최신 현황으로 표시하지 않고 마지막 갱신 시각과 갱신 실패 상태를 함께 보여준다.
5. 화면을 닫으면 주기 조회를 멈춘다. 재진입하면 즉시 새 GET을 보낸다. 예약 생성 화면에서 주차면을 선택할 때도 화면에 보인 값만 믿지 않고 서버의 예약 생성 결과를 따른다. 이미 예약된 주차면이면 `409 / 3003`을 받고 현황을 다시 조회한다.

같은 GET을 반복해도 예약이 생성되거나 변경되지 않는다. 따라서 예약 생성, 변경, 취소, 연장의 5초 대기와 `Idempotency-Key` 재전송 규칙을 현황 조회에 적용하지 않는다.

## 실패 응답과 앱의 처리

실패 응답의 JSON `data`는 `null`이다. 다음 결과 코드는 원본 보고서의 통합 결과 코드표를 따른다.

| HTTP 상태 | `resultCode` | `message` | 발생 조건 | 앱의 처리 |
| --- | ---: | --- | --- | --- |
| 400 Bad Request | 2001 | `INVALID_FLOOR` | 존재하지 않는 층 코드 | 잘못된 층 선택을 안내하고 유효한 층을 선택한 뒤 다시 조회한다. 같은 잘못된 요청을 자동 반복하지 않는다. |
| 401 Unauthorized | 1004 | `INVALID_TOKEN` | 토큰 누락, 만료 또는 무효 | 주기 조회를 멈추고 재인증한다. 인증 후 새 GET을 보낸다. |
| 503 Service Unavailable | 2002 | `STATUS_DATA_UNAVAILABLE` | 실시간 현황 데이터 사용 불가 | 갱신 실패와 마지막 갱신 시각을 표시하고 다음 3초 주기에 다시 조회한다. |

응답 예시:

```json
{"resultCode":2002,"message":"STATUS_DATA_UNAVAILABLE","data":null}
```

## 시퀀스 다이어그램

```mermaid
sequenceDiagram
    autonumber
    participant A as 모바일 앱
    participant S as 주차 서버
    participant D as 데이터베이스

    A->>S: PARKING_STATUS_REQ, HTTPS GET /api/v1/parking/status?floor=B1, 요청 ID R1
    S->>S: 토큰과 floor 검증
    alt 토큰 또는 층 코드 오류
        S-->>A: PARKING_STATUS_RES, 401 / 1004 또는 400 / 2001
        A->>A: 재인증 또는 층 선택 수정
    else 검증 통과
        S->>D: 최신 층별 현황 조회
        alt 현황 데이터 사용 불가
            D-->>S: 조회 실패
            S-->>A: PARKING_STATUS_RES, 503 / 2002
            A->>A: 갱신 실패와 마지막 갱신 시각 표시
        else 조회 성공
            D-->>S: 현황과 updatedAt
            alt 응답 수신
                S-->>A: PARKING_STATUS_RES, 200 / 0, 요청 ID R1
                A->>A: 최신 현황과 갱신 시각 표시
            else 응답 유실 또는 연결 종료
                S--xA: PARKING_STATUS_RES, 요청 ID R1 미수신
                A->>A: 3초 주기에 이전 요청 시간 초과 처리
                A->>S: 새 PARKING_STATUS_REQ, 같은 조회 조건, 새 요청 ID R2
                S-->>A: PARKING_STATUS_RES, 요청 ID R2
                A->>A: R2 응답만 확인해 화면 갱신
            end
        end
    end
```

## 원본 보고서 반영 시 확인할 곳

- 1절: 주차 현황 조회의 전송 방식을 HTTPS/TCP로 통일하고 UDP 서버 주소, 포트, 헤더 규칙을 최종 규칙에서 제외한다.
- 2절과 3절: HTTPS 조회 메시지 이름을 `PARKING_STATUS_REQ/RES`로 표시하고 요청, 응답 필드와 앱의 실패 처리를 이 문서에 맞춘다.
- 4절: UDP 메시지 형식은 최종 설계에서 제외하고, 실험 기록이 필요하면 별도 비교 자료로 옮긴다.
- 5절과 7절: UDP 적용 기능 표기와 UDP 재전송 및 HTTPS 전환 절차를 새 HTTPS 조회 절차로 바꾼다.
- 다이어그램과 발표 자료: UDP 보조 서버, UDP 헤더, `sequenceNumber`, UDP 실패 후 전환 분기를 제거한다.

전체 층 응답이 JSON 최대 16,384바이트를 넘지 않는지는 실제 주차장 규모로 확인해야 한다. 시험 성능 수치는 이 문서에 없으므로 보고서의 전환 근거에 측정 조건과 결과를 추가해야 한다.
