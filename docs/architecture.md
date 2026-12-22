# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Keep one React component per capability and use the shared API client for relative `/api` requests. Components render loading, error, empty, and populated states; validation and aggregation stay out of the UI.
- Logic tier decision: Keep HTTP handling in Express routes and capability behavior in the service layer. Validate request data and references at the API boundary, and return deliberate 4xx responses for invalid input or unknown users rather than exposing cast errors.
- Data tier decision: Define required fields, types, defaults, and references in Mongoose schemas. Keep seed data idempotent and avoid clearing records not owned by the demo fixtures.
- Activity tracking approach: Accept `userId`, `teamId`, `type`, and positive `minutes`; validate ID shape and that both records exist before creating anything. Store references as `user` and `team`, compute `points` from minutes (one point per minute), and set `occurredAt` when the activity is created.
- Team management approach: Require a non-empty name and mascot, default omitted members to an empty array, and preserve supplied name, mascot, and member references in create/list responses.
- Leaderboard approach: Aggregate activity points by team, include teams with no activity at zero points, sort descending by total, and assign ranks starting at 1.
- Workout suggestions approach: Find the user by email; prefer workouts matching their fitness goal, using recent activity as the fallback signal. Include a short reason for the selected focus and return a deliberate 4xx when no user matches.

## Test plan

Run focused contract tests from the data tier upward, then run both builds. A contract failure indicates a missing or incorrect behavior at that tier; build failures indicate type-checking or production-bundling problems.

- Data tier: `npm run test:data --prefix octofit-tracker/backend` — verifies model requirements and repeatable, non-destructive seeding. Baseline: 4 failures (required user, team, activity, and workout fields); the seed/idempotency test passes.
- API logic: `npm run test:api --prefix octofit-tracker/backend` — verifies activity and team validation/creation, leaderboard aggregation/ranking, and user-specific suggestions. Baseline: 4 failures; activity/team creation return `501`, the leaderboard is empty, and suggestions do not follow the requested user's goal/activity.
- Presentation: `npm test --prefix octofit-tracker/frontend` — verifies capability data rendering, requested user, loading/empty/error states. Baseline: 15 failures; components are placeholders and do not fetch or present API states.
- Backend build: `npm run build --prefix octofit-tracker/backend` — TypeScript check. Baseline: passes.
- Frontend build: `npm run build --prefix octofit-tracker/frontend` — TypeScript check and Vite production build. Baseline: passes.
