# 로그인과 계정 연결

운동을 저장한 계정과 다시 로그인한 계정이 같은지 먼저 확인합니다. 로그인이 성공해도 이전 계정의 대기 기록을 새 계정으로 보내면 안 됩니다.

## 소셜 로그인 한 번의 흐름

1. 앱이 검증용 난수를 만들고 그 값으로 만든 PKCE 챌린지를 `POST /api/v1/auth/login-attempts`에 보냅니다. 응답의 authorizationUrl을 시스템 브라우저에서 엽니다.
2. 인증 제공자가 서버의 `/api/v1/auth/callback/{provider}`로 돌아옵니다. 앱은 돌아온 일회용 코드와 처음 보관한 검증값으로 `POST /api/v1/auth/session-exchanges`를 호출합니다.
3. 앱을 다시 켜면 저장한 세션을 복원합니다. 갱신은 `POST /api/v1/auth/refresh`, 로그아웃은 `POST /api/v1/auth/logout`에서 처리합니다. 인증값은 화면 캡처나 로그에 남기지 않습니다.

## 응답을 받기 전에 앱이 닫히면

서버가 토큰을 교체했어도 기기에는 교체 전 값만 남을 수 있습니다. V44는 이전 토큰과의 관계를 기록합니다. 서버는 후속 토큰 사용 여부와 10분 유예 조건을 확인해 제한적으로 재시도를 허용합니다. 같은 요청을 계속 반복하지 않습니다. [로그인 회귀 검사](../testing/incidents.md)에서 장기간 기기 확인과 서버 검사를 구분합니다.

## 수단 추가와 계정 병합

| 목적 | 요청 경로 | 확인할 결과 |
| --- | --- | --- |
| 현재 로그인 수단 조회 | GET /api/v1/account/login-methods | 변경 전 연결 상태를 확인합니다. |
| 이메일 연결 | POST /api/v1/account/email-link-requests 및 하위 confirm | 인증을 마친 뒤 연결된 수단을 다시 읽습니다. |
| 소셜 수단 추가 | POST /api/v1/account/social-link-attempts 및 social-link-exchanges | 현재 계정에서 새 수단을 사용할 수 있는지 확인합니다. |
| 기존 계정 병합 | POST /api/v1/account/social-merge-exchanges | 별도 동의를 거쳐 대상과 결과를 확인하고 기록을 재조회합니다. |

탈퇴는 DELETE /api/v1/account에서 처리합니다. 시험 계정으로 성공 응답 204와 기존 인증의 거절 401을 확인합니다. 신고 보존 예외가 있으므로 실제 삭제 범위와 보관 기간은 출시 전 최신 정책과 대조합니다.
