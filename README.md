# 루핏(Rufit) 프로젝트 문서

루핏은 운동 중에 무게와 횟수를 기록하고 다음 운동에서 지난 기록을 바로 확인할 수 있는 앱입니다. 세트 사이에는 휴식 타이머를 사용하고, 운동을 마치면 달력에서 기록을 보거나 친구에게 운동 사진을 공유할 수 있습니다.

## 연결이 끊겨도 운동 기록을 한 번만 저장하는 방법

루핏은 운동 기록을 기기에 먼저 저장합니다. 예를 들어 운동을 마치고 기록을 전송했는데 서버의 응답이 오기 전에 연결이 끊길 수 있습니다. 기기에 저장한 운동을 다시 보낼 때는 처음과 같은 식별자와 내용을 사용합니다. 서버는 이미 처리한 요청을 알아보고 같은 운동을 두 번 저장하지 않습니다.

두 기기에서 같은 운동을 수정한 경우에는 기록의 버전을 비교합니다. 한 기기에서 저장한 최신 기록을 다른 기기의 오래된 내용으로 덮어쓰는 일을 막기 위해서입니다.

[운동 기록 예시](design/user-flow.md) / [기기 저장과 재전송](backend/storage.md) / [중복 저장과 동시 수정의 차이](decisions/record-identity.md)

## 문서 찾기

| 영역 | 문서 |
| --- | --- |
| 프로젝트 개요 | [루핏이 기록을 다루는 방식](overview/README.md), [앱에서 서버까지의 구조](overview/architecture.md) |
| 기능 명세 | [기능별 구현 범위](planning/features.md) |
| 사용자 흐름 | [운동 시작부터 오운완 공유까지](design/user-flow.md) |
| 프론트엔드 | [화면과 기기 저장](frontend/structure.md) |
| 백엔드 | [로그인과 계정 연결](backend/authentication.md), [기기 저장과 서버 재시도](backend/storage.md) |
| API | [세트와 휴식 요청 예시](api/examples.md), [API 색인](api/index.md) |
| 데이터베이스 | [운동 날짜와 세트 저장 규칙](database/records.md) |
| 개발 환경 | [개발 환경과 배포 전 확인](infrastructure/verification.md) |
| 테스트 | [장애 사례와 회귀 검사](testing/incidents.md), [검증 기록과 재현 방법](testing/scenarios.md) |
| 설계 결정 | [중복 저장과 동시 수정 구분하기](decisions/record-identity.md) |
| 변경 이력 | [운동 기록을 확장한 과정](changelog/README.md), [제품 변경 이력](changelog/product.md) |

## 문서 기준

[검증 기록](testing/scenarios.md)에는 자동 테스트 결과와 실제 휴대폰에서 확인할 항목을 나누어 정리했습니다.

### 사진 변환 오류를 수정한 결과

사진 크기를 조정하다가 오류가 발생하면 앱이 사용하던 자원을 해제하지 못하는 문제가 있었습니다. 수정 후 [사진 처리 테스트 9건](testing/incidents.md)이 모두 통과했습니다. 실제 휴대폰에서 업로드를 재시도할 때 게시물과 운동 달성 일수가 한 번만 반영되는지는 추가 확인이 필요합니다.
