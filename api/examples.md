# 세트와 휴식 요청 예시

아래 예시는 진행 중인 본인의 운동을 전제로 합니다. 버전 번호는 예시이며 실제로는 가장 최근 서버 응답에서 읽습니다.

## 입력한 세트 복제

`POST /api/v1/workouts/{id}/sets/{setIndex}/duplicate`

```json
{"version": 12}
```

세트 번호는 현재 응답 배열에서 0부터 셉니다. 예를 들어 두 번째 세트를 복제할 때는 1을 사용합니다. 원본 바로 뒤에 같은 값을 가진 미완료 세트 한 개가 생기며 원본의 완료 여부는 유지됩니다.

## 현재 휴식 시간 조정

`POST /api/v1/workouts/{id}/rest/adjust`

```json
{"version": 13, "seconds": 10}
```

seconds는 10 또는 -10을 정수로 보냅니다. 정상 응답은 변경된 운동 정보입니다. 다른 동작이 그사이에 성공해 버전이 달라졌다면 최신 상태부터 확인합니다.

## 자주 만나는 오류

| 응답 | 먼저 볼 곳 |
| --- | --- |
| 400 | 필수 필드, 숫자 형식, 허용되는 조정 단위 |
| 401 | 로그인 상태와 세션 갱신 결과 |
| 409 | 마지막으로 읽은 버전과 현재 운동의 상태 |

다른 요청은 [API 색인](index.md)에서 찾을 수 있습니다.

## 체중을 저장하고 다시 확인하기

`PUT /api/v1/measurements/weight/2026-12-01`에 해당 날짜의 최신 버전과 체중을 보냅니다. 아래 값은 예시입니다.

```json
{"version":2,"weight":70.5}
```

응답에서 date, version, weight를 확인한 뒤 GET /api/v1/measurements/weight의 items에서 같은 날짜를 대조합니다. 409라면 최신 값과 입력값을 먼저 비교합니다.

## 단위와 세트

`PUT /api/v1/preferences/units` 요청 예시입니다.

```json
{"version":0,"weightUnit":"LB"}
```

저장 후 GET으로 단위를 다시 읽습니다. 세트의 setType 기본값은 NORMAL이며 rpe는 생략하거나 5~10으로 보냅니다. 시간 종목은 durationSeconds를 사용하고 횟수를 함께 보내지 않습니다.

## 결과가 불확실할 때

| 요청 | 성공 판단 | 예외 처리 |
| --- | --- | --- |
| POST /api/v1/workouts/import | 이전 결과와 달력의 원본 운동을 대조합니다. | 응답 유실 시 같은 본문과 Idempotency-Key를 사용합니다. |
| PUT /api/v1/social/posts/mine/{sourceId} | 원본별 게시물과 선택한 공개 범위를 다시 읽습니다. | 사진 실패 시 운동을 새로 만들지 않습니다. |
| DELETE /api/v1/account | 204 뒤 기존 인증이 거절되는지 시험 계정에서 확인합니다. | 응답이 불분명하면 반복 삭제 전에 계정 상태부터 확인합니다. |
