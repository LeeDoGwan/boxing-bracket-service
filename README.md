# boxing-bracket-service

Boxing bracket and tournament advice service.

## 저작권 / Copyright

Copyright (c) 2026 LeeDoGwan. All rights reserved.

이 프로젝트의 원본 소스 코드, 화면 디자인(UI), 문서, 설정, 데이터베이스 마이그레이션 및 테스트의
저작권은 **LeeDoGwan 개인에게 있습니다.**

LeeDoGwan의 사전 서면 허가 없이 위 저작물을 복제, 수정, 공개, 배포, 재허락, 판매하거나
상업적으로 이용할 수 없습니다.

제3자가 제공한 라이브러리, 프레임워크, 글꼴, 아이콘, 이미지 등은 각 권리자의 소유이며
해당 자료의 라이선스 조건을 따릅니다.

자세한 내용은 [LICENSE](LICENSE)와 [저작권 및 라이선스 정책](docs/copyright-and-licenses.md)을 참고하세요.

## Status

Sprint 1 core backend flow and tournament schedule management are implemented.

Implemented core areas:

- Auth login/logout/me APIs, role access policy, and BCrypt password hashing
- Audience home, notice banners, ring status, current bout, official bout list/search/detail
- SSE event stream for bout updates
- Judge score submission and judge-specific score query filter
- Supervisor score overview, penalty history, penalties, and result confirmation
- Ring Manager assigned-ring workflow with server-validated state transitions, round sequencing, and next-bout selection
- Admin tournament, ring, athlete, bout, notice, and account management APIs
- Admin bout CSV and Excel import API
- Audience React MVP with live bout updates and official bracket search
- Judge React scoring desk with authenticated login and round score submission
- Supervisor React review desk with penalty history, result confirmation, and reasoned result correction
- Audience schedule list for bouts, breaks, meals, performances, and events
- Ring Manager React operations desk with ring bout control and round transitions
- Operations React monitoring desk with ring progress and exception tracking
- Audit log React desk with operational filters and paginated change history
- Tournament admin React desk with tournament CRUD management
- Ring admin React desk with per-tournament ring CRUD management
- Athlete admin React desk with searchable athlete CRUD management
- Notice admin React desk with tournament-scoped notice publishing management
- Schedule admin React desk with tournament-scoped schedule CRUD management
- Bout admin React desk with bout CRUD and CSV/Excel import; bout numbers are generated per tournament by the server
- Account admin React desk restricted to service managers, with keyword, role, and status filters
- Tournament operation status summary for game and service managers
- Idempotent bout, round, score, and result requests with transaction-safe SSE delivery
- Immutable administrator audit logs for operational, admin, and authentication mutations
- Korean, English, and Japanese UI with browser-language detection and a persistent language selector

## Documentation

- [Product requirements](docs/requirements.md)
- [System design](docs/design.md)
- [Multilingual UI design and maintenance](docs/i18n-design.md)
- [Frontend wide-frame architecture](docs/frontend-wide-frame.md)
- [Single-server deployment runbook](docs/deployment-runbook.md)
- [Sprint 1 scope](docs/sprint-1.md)
- [Test inventory and verification](docs/testing.md)
- [Database migration policy](docs/database-migration.md)
- [Backend review](docs/backend-review.md)
- [Backend CI workflow](.github/workflows/backend-ci.yml)
- [Frontend CI workflow](.github/workflows/frontend-ci.yml)
- [Administrator audit log](docs/audit-log.md)
- [Copyright and license policy](docs/copyright-and-licenses.md)
- [Korean user guide index](docs/user-guide.md)
- [Restart verification and remaining work](docs/restart-status.md)
- [Audience guide](docs/user-guide-audience.md)
- [Participant guide](docs/user-guide-participant.md)
- [Judge guide](docs/user-guide-judge.md)
- [Supervisor guide](docs/user-guide-supervisor.md)
- [Ring Manager guide](docs/user-guide-ring-manager.md)
- [Game Manager guide](docs/user-guide-game-manager.md)
- [Service Manager guide](docs/user-guide-service-manager.md)
- [Frontend README](front/README.md)

## Repository Layout

- `back/` - Spring Boot API, domain, persistence, and backend tests
- `front/` - React/Vite web application and frontend tests
- `docs/` - Requirements, design, sprint scope, migrations, and verification records

## Local Development

### Requirements

- Java 11
- Maven 3.9.x
- Node.js 24.x and npm

### Run tests

Run backend tests from `back/`:

```bash
cd back
mvn test
```

Run frontend verification from `front/`:

```bash
cd front
npm ci
npm test
npm run lint
npm run build
```

Verified on 2026-10-06: 410 backend tests across 73 classes and 94 frontend tests across 25 files passed. The separate MariaDB smoke test was not run locally; see [Testing](docs/testing.md) for commands and scope.

The local backend profile connects to MariaDB and runs Flyway migrations before
Hibernate validates the schema. Create the `boxing_bracket` database and a
least-privilege application account before starting the backend, then set
`BOXING_DB_PASSWORD` in the shell before starting the backend. Local API
authentication is enabled; public audience APIs remain login-free and staff
routes redirect to the shared `/staff/login` screen. Schema changes are
versioned under `back/src/main/resources/db/migration/`.

### Run application

Start the backend from `back/`:

```bash
cd back
mvn spring-boot:run
```

Run the frontend from `front/` in another terminal:

```bash
cd front
npm install
npm run dev
```

Open `/staff/login` to enter the shared staff login. After authentication, use the role-aware operations menu for the Judge, Supervisor, Ring Manager, Operations, Audit Log, and admin desks. These APIs require the matching role account; Judge, Supervisor, and Ring Manager desks load active assigned rings before scoped operations.

## Continuous Integration

GitHub Actions keeps source verification separate from deployment:

- [Backend CI](.github/workflows/backend-ci.yml) runs Java 11 and `mvn -q test` from `back/`, then runs a MariaDB 10.11 migration smoke test.
- [Frontend CI](.github/workflows/frontend-ci.yml) runs Node 24, `npm ci`, `npm test`, `npm run lint`, and `npm run build` from `front/`.
- Each workflow runs on relevant `back/` or `front/` changes, future pull requests, and manual dispatch. Pushes cancel older in-progress runs for the same workflow and ref.
- CI uses read-only repository permissions and does not deploy, create pull requests, or require secrets.

### Health check

```http
GET http://localhost:8080/api/health
```

## Main API Groups

- `POST /api/auth/login`
- `POST /api/auth/logout`
- `GET /api/auth/me`
- `GET /api/events/stream?tournamentId=&ringId=`
- `GET /api/staff/assignments/rings?tournamentId=`
- `GET /api/staff/assignments/rings/{ringId}/bouts`
- `GET /api/home?tournamentId=`
- `GET /api/notices?tournamentId=`
- `GET /api/schedules?tournamentId=`
- `GET /api/bouts?tournamentId=`
- `GET /api/bouts/search?tournamentId=&keyword=`
- `GET /api/rings/status?tournamentId=`
- `POST /api/judge/bouts/{boutId}/rounds/{roundNo}/scores`
- `GET /api/judge/bouts/{boutId}/scores?judgeId=`
- `GET /api/supervisor/bouts/{boutId}/scores`
- `GET /api/supervisor/bouts/{boutId}/penalties`
- `POST /api/supervisor/bouts/{boutId}/penalties`
- `POST /api/supervisor/bouts/{boutId}/result`
- `PUT /api/supervisor/bouts/{boutId}/result` (Supervisor-only correction with reason)
- `GET /api/ring-manager/rings/{ringId}/bouts`
- `POST /api/ring-manager/bouts/{boutId}/start`
- `POST /api/ring-manager/bouts/{boutId}/rounds/{roundNo}/start`
- `POST /api/ring-manager/bouts/{boutId}/status`
- `POST /api/ring-manager/rings/{ringId}/next`
- `/api/admin/tournaments`
- `/api/admin/rings`
- `/api/admin/athletes?tournamentId=`
- `/api/admin/bouts`
- `POST /api/admin/bouts/import`
- `/api/admin/notices`
- `/api/admin/schedules`
- `/api/admin/accounts?keyword=&role=&status=`
- `GET /api/admin/operations/status?tournamentId=`
- `GET /api/admin/audit-logs?tournamentId=&actorAccountId=&actionType=&page=&size=`
