# API 색인

2026년 12월 19일 서버 컨트롤러에서 찾은 HTTP 매핑 선언 105개를 첫 경로별로 묶었습니다. 기본 경로와 메서드 경로를 정적으로 조합한 목록입니다. 실행 가능 여부와 요청 필드는 담당 컨트롤러와 요청 객체에서 확인하세요.

## account (7개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/v1/account` | AccountController |
| GET | `/api/v1/account/login-methods` | EmailAccountController |
| POST | `/api/v1/account/email-link-requests/confirm` | EmailAccountController |
| POST | `/api/v1/account/email-link-requests` | EmailAccountController |
| POST | `/api/v1/account/social-link-attempts` | EmailAccountController |
| POST | `/api/v1/account/social-link-exchanges` | EmailAccountController |
| POST | `/api/v1/account/social-merge-exchanges` | EmailAccountController |

## auth (10개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/auth/callback/{provider}` | AuthController |
| POST | `/api/v1/auth/email/login` | EmailAccountController |
| POST | `/api/v1/auth/email/password-resets/confirm` | EmailAccountController |
| POST | `/api/v1/auth/email/password-resets` | EmailAccountController |
| POST | `/api/v1/auth/email/registrations/confirm` | EmailAccountController |
| POST | `/api/v1/auth/email/registrations` | EmailAccountController |
| POST | `/api/v1/auth/login-attempts` | AuthController |
| POST | `/api/v1/auth/logout` | AuthController |
| POST | `/api/v1/auth/refresh` | AuthController |
| POST | `/api/v1/auth/session-exchanges` | AuthController |

## csrf (1개)

로컬, 테스트 전용 경로입니다. 운영 환경의 인증 절차에는 사용하지 않습니다.

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/csrf` | DevelopmentCsrfController |

## exercises (11개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/v1/exercises/{id}/favorite` | ExerciseFavoritesController |
| GET | `/api/v1/exercises/favorites` | ExerciseFavoritesController |
| GET | `/api/v1/exercises/{id}/rest` | ExerciseRestController |
| GET | `/api/v1/exercises/{id}` | ExerciseController |
| GET | `/api/v1/exercises` | ExerciseController |
| POST | `/api/v1/exercises/{id}/archive` | ExerciseController |
| POST | `/api/v1/exercises/{id}/restore` | ExerciseController |
| POST | `/api/v1/exercises` | ExerciseController |
| PUT | `/api/v1/exercises/{id}/favorite` | ExerciseFavoritesController |
| PUT | `/api/v1/exercises/{id}/rest` | ExerciseRestController |
| PUT | `/api/v1/exercises/{id}` | ExerciseController |

## me (1개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/me` | CurrentAccountController |

## measurements (2개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/measurements/{kind}` | MeasurementController |
| PUT | `/api/v1/measurements/{kind}/{date}` | MeasurementController |

## preferences (4개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/preferences/rest` | RestPreferencesController |
| GET | `/api/v1/preferences/units` | UnitPreferencesController |
| PUT | `/api/v1/preferences/rest` | RestPreferencesController |
| PUT | `/api/v1/preferences/units` | UnitPreferencesController |

## profile (3개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/profile` | ProfileController |
| POST | `/api/v1/profile` | ProfileController |
| PUT | `/api/v1/profile` | ProfileController |

## routines (9개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/routines/search` | RoutineController |
| GET | `/api/v1/routines/{id}` | RoutineController |
| GET | `/api/v1/routines` | RoutineController |
| POST | `/api/v1/routines/from-workout/{workoutId}` | RoutineController |
| POST | `/api/v1/routines/{id}/copy` | RoutineController |
| POST | `/api/v1/routines/{id}/delete` | RoutineController |
| POST | `/api/v1/routines/{id}/start` | RoutineController |
| POST | `/api/v1/routines` | RoutineController |
| PUT | `/api/v1/routines/{id}` | RoutineController |

## social (30개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| DELETE | `/api/v1/social/blocks/{id}` | FriendController |
| DELETE | `/api/v1/social/friends/{id}` | FriendController |
| DELETE | `/api/v1/social/live/{memberId}/{workoutId}/cheer` | LiveWorkoutController |
| DELETE | `/api/v1/social/posts/{id}` | JournalController |
| GET | `/api/v1/social/blocks` | FriendController |
| GET | `/api/v1/social/directory/me` | SocialDirectoryController |
| GET | `/api/v1/social/directory/nickname-availability` | SocialDirectoryController |
| GET | `/api/v1/social/directory/search` | SocialDirectoryController |
| GET | `/api/v1/social/friends` | FriendController |
| GET | `/api/v1/social/live` | LiveWorkoutController |
| GET | `/api/v1/social/members/{id}` | FriendController |
| GET | `/api/v1/social/notifications` | NotificationController |
| GET | `/api/v1/social/posts/feed` | JournalController |
| GET | `/api/v1/social/posts/mine/{sourceId}` | JournalController |
| GET | `/api/v1/social/posts/{id}` | JournalController |
| GET | `/api/v1/social/posts` | JournalController |
| GET | `/api/v1/social/requests` | FriendController |
| POST | `/api/v1/social/blocks/{id}` | FriendController |
| POST | `/api/v1/social/live/{memberId}/{workoutId}/cheer` | LiveWorkoutController |
| POST | `/api/v1/social/notifications/{id}/read` | NotificationController |
| POST | `/api/v1/social/posts/{id}/hide` | JournalController |
| POST | `/api/v1/social/reports` | FriendController |
| POST | `/api/v1/social/requests/{id}/respond` | FriendController |
| POST | `/api/v1/social/requests` | FriendController |
| PUT | `/api/v1/social/directory/me/profile` | SocialDirectoryController |
| PUT | `/api/v1/social/directory/me` | SocialDirectoryController |
| PUT | `/api/v1/social/live/mine/{workoutId}` | LiveWorkoutController |
| PUT | `/api/v1/social/live/sharing` | LiveWorkoutController |
| PUT | `/api/v1/social/posts/mine/{sourceId}` | JournalController |
| PUT | `/api/v1/social/posts/{id}/like` | JournalController |

## workouts (27개)

| 방식 | 경로 | 담당 클래스 |
| --- | --- | --- |
| GET | `/api/v1/workouts/active` | WorkoutController |
| GET | `/api/v1/workouts/calendar/week` | WorkoutCalendarController |
| GET | `/api/v1/workouts/calendar` | WorkoutCalendarController |
| GET | `/api/v1/workouts/exercise-history` | WorkoutController |
| GET | `/api/v1/workouts/exercise-statistics` | ExerciseStatisticsController |
| GET | `/api/v1/workouts/previous-sets` | PreviousExerciseSetsController |
| GET | `/api/v1/workouts/{id}/summary` | WorkoutSummaryController |
| GET | `/api/v1/workouts/{id}` | WorkoutController |
| GET | `/api/v1/workouts` | WorkoutController |
| POST | `/api/v1/workouts/import` | WorkoutController |
| POST | `/api/v1/workouts/{id}/cancel` | WorkoutController |
| POST | `/api/v1/workouts/{id}/delete` | WorkoutController |
| POST | `/api/v1/workouts/{id}/finish` | WorkoutController |
| POST | `/api/v1/workouts/{id}/pause` | WorkoutController |
| POST | `/api/v1/workouts/{id}/rest/adjust` | WorkoutController |
| POST | `/api/v1/workouts/{id}/rest/skip` | WorkoutController |
| POST | `/api/v1/workouts/{id}/resume` | WorkoutController |
| POST | `/api/v1/workouts/{id}/sets/{setIndex}/duplicate` | WorkoutController |
| POST | `/api/v1/workouts/{id}/sets/{setIndex}/remove` | WorkoutController |
| POST | `/api/v1/workouts/{id}/sets` | WorkoutController |
| POST | `/api/v1/workouts` | WorkoutController |
| PUT | `/api/v1/workouts/{id}/draft` | WorkoutController |
| PUT | `/api/v1/workouts/{id}/exercises` | WorkoutController |
| PUT | `/api/v1/workouts/{id}/history` | WorkoutController |
| PUT | `/api/v1/workouts/{id}/note` | WorkoutController |
| PUT | `/api/v1/workouts/{id}/sets/{setIndex}/completion` | WorkoutController |
| PUT | `/api/v1/workouts/{id}/sets/{setIndex}` | WorkoutController |
