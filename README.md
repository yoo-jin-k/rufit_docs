# 루핏(Rufit) 프로젝트 문서

루핏은 운동 중에 세트를 기록하고, 다음 운동에서 지난 기록을 다시 확인할 수 있는 앱입니다. 휴식 타이머와 운동 달력, 체중·근력 분석, 친구와 공유하는 오운완을 지원합니다.

처음이라면 [스쿼트와 플랭크를 기록하는 예시](design/user-flow.md)를 따라가 보세요. 개발자는 [기기에 먼저 저장하는 이유](backend/storage.md)와 [중복 저장을 막는 방법](decisions/record-identity.md)부터 읽으면 좋습니다.

## 문서 찾기

| 영역 | 문서 |
| --- | --- |
| 프로젝트 개요 | [루핏이 기록을 다루는 방식](overview/README.md) · [앱에서 서버까지의 구조](overview/architecture.md) |
| 기능 명세 | [기능별 구현 범위](planning/features.md) |
| 사용자 흐름 | [운동 시작부터 오운완 공유까지](design/user-flow.md) |
| 프론트엔드 | [화면과 기기 저장](frontend/structure.md) |
| 백엔드 | [로그인과 계정 연결](backend/authentication.md) · [기기 저장과 서버 재시도](backend/storage.md) |
| API | [세트와 휴식 요청 예시](api/examples.md) · [API 색인](api/index.md) |
| 데이터베이스 | [운동 날짜와 세트 저장 규칙](database/records.md) |
| 개발 환경 | [개발 환경과 배포 전 확인](infrastructure/verification.md) |
| 테스트 | [장애 사례와 회귀 검사](testing/incidents.md) · [검증 기록과 재현 방법](testing/scenarios.md) |
| 설계 결정 | [중복 저장과 동시 수정 구분하기](decisions/record-identity.md) |
| 변경 이력 | [문서 변경 이력](changelog/README.md) · [제품 변경 이력](changelog/product.md) |

## 문서 기준

2026년 12월 19일 기준으로 앱과 서버의 구현을 정리했습니다. [검증 기록](testing/scenarios.md)에서는 자동 검사로 확인한 결과와 실제 휴대폰에서 확인할 동작을 구분합니다.
