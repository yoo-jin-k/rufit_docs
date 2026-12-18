# 화면과 기기 저장

운동 기록이 사라진 것처럼 보일 때는 입력 화면, 기기 저장, 서버 이전을 차례로 확인합니다. 각 단계에서 사용하는 데이터가 다릅니다.

## 화면에서 출발하기

| 확인할 동작 | 시작 위치 | 살펴볼 내용 |
| --- | --- | --- |
| 앱을 다시 열 때 | `src/app`과 `features/auth` | 세션 복구와 현재 계정 |
| 종목을 찾을 때 | `features/exercises`와 `features/favorites` | 검색 필터, 즐겨찾기와 보관 상태 |
| 세트를 편집할 때 | `features/workout` | 무게·횟수 입력과 시간 입력 구분, 저장 상태 |
| 운동을 계정에 옮길 때 | `features/sync` | 이전 대상과 처리 결과, 재시도할 요청 |
| 달력에서 다시 볼 때 | `features/calendar`와 `features/analysis` | 운동 날짜와 집계 기간 |
| 오운완을 공유할 때 | `features/posts`와 `features/social` | 사진 준비, 게시물 저장, 친구 공개 범위 |

모든 features 경로는 src 아래에 있습니다. 여러 기능에서 함께 쓰는 화면 요소는 `src/components`, 색상 등 공통 스타일은 `src/theme`에서 확인합니다.

## 연결이 끊어진 경우

1. 입력 중인 값과 완료 표시가 기기에 남아 있는지 확인합니다.
2. 앱을 다시 연 뒤 로그인한 계정과 전송 대기 기록의 소유자가 일치하는지 확인합니다.
3. 운동은 `workoutTransfer.ts`, 측정값은 `measurementTransfer.ts`에서 전송 결과를 구분합니다.
4. 서버 응답이 유실되면 [같은 작업을 재시도하는 규칙](../backend/storage.md)을 적용합니다. 새 운동으로 다시 등록하면 중복될 수 있습니다.
