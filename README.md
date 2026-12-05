# Data Platform (CIS 3339 Project, Group 24)

A community-organization data platform: staff log in, manage **clients**, **events** and
**services**, and register clients for events. MEVN stack:

| Part | Tech | Folder |
| --- | --- | --- |
| Frontend | Vue 3 (`<script setup>`), Vue Router, Pinia, Vite, Tailwind | [`frontend/`](frontend/README.md) |
| Backend | Node.js, Express, Mongoose, JWT, bcrypt | [`backend/`](backend/README.md) |
| Database | MongoDB (MongoDB Atlas for the graded setup) | configured in `backend/.env` |

This project has been developed over time by students in the CIS 4339/3339 course. The
starter template is based on work by Jeremy Griffith and Edwin Charly (Spring 2023) and
Elliot Farmer Garcia, Agatha Molski and Chris Blanco (Fall 2022).

**Jump to:** [How it works](#how-it-works) · [Quick start](#2-quick-start-grader-path) ·
[Rubric checklist](#rubric-checklist) · [How we worked](#how-we-worked-github-workflow) ·
[Team](#team)

---

## How it works

Three pieces talk to each other. The browser never touches the database: it asks the API,
and the API decides what this user is allowed to see.

```mermaid
flowchart LR
    U(["Staff member<br/>admin = editor<br/>user = viewer"]) --> F["Frontend<br/>Vue 3 production build<br/>localhost:5173"]
    F -- "HTTP + login token (JWT)" --> A["Backend API<br/>Node + Express<br/>localhost:3000"]
    A -- "Mongoose" --> D[("MongoDB Atlas<br/>database cis3339")]
```

Every request to the API goes through the same checks, in this order:

```mermaid
flowchart LR
    R["Request"] --> A1{"requireAuth<br/>valid token?"}
    A1 -- no --> E1["401<br/>Authentication required"]
    A1 -- yes --> A2{"requireRole('editor')<br/>(changes only)"}
    A2 -- viewer --> E2["403<br/>You do not have permission"]
    A2 -- editor --> A3["withOrg(filter, req)<br/>adds the user's org<br/>from the token"]
    A3 --> Q{"record in<br/>my org?"}
    Q -- no --> E3["404<br/>not found"]
    Q -- yes --> OK["200 / 201<br/>the data"]
```

Any error, anywhere, ends in **one** error handler that answers `{"error": "..."}` with
`400`, `401`, `403`, `404` or `500`, and never sends a stack trace to the browser.

### In the app

| Same message for any failed login (S1) | Editor: dashboard with live data |
| --- | --- |
| ![Login error](docs/images/login-error.png) | ![Dashboard](docs/images/dashboard.png) |
| **Editor: register a client for an event (B1)** | **Viewer: read-only, no buttons that change data (S1)** |
| ![Register a client](docs/images/register-toast.png) | ![Viewer read-only](docs/images/clientdetails-viewer.png) |
| **Another organization's client → "Client not found" (S1)** | **`otheradmin` only sees the Isolation Test Org** |
| ![Organization isolation](docs/images/isolation-not-found.png) | ![Other org](docs/images/otheradmin-findclient.png) |
| **Clear validation messages** | **Create an event with the org's services** |
| ![Client form validation](docs/images/clientform-errors.png) | ![Event form](docs/images/eventform.png) |

---

## 1. Prerequisites

- **Node.js 20 LTS or newer** (tested on Node 24.15 with npm 12). Check with `node -v`.
- Git.
- A MongoDB database. The committed `backend/.env` already points at the team's course
  MongoDB Atlas database, so graders don't need to install MongoDB. (To use your own, see
  [Using your own database](#using-your-own-database).)

> **Windows PowerShell:** if `npm` fails with "running scripts is disabled on this system",
> type `npm.cmd` instead of `npm` (for example `npm.cmd install`), or use Command Prompt.

## 2. Quick start (grader path)

Run each block in its own terminal, from the repository root.

```powershell
# Terminal 1 - backend
cd backend
npm install
npm run db:init      # creates the org, the demo accounts and sample data (safe to re-run)
npm start            # API on http://localhost:3000
```

```powershell
# Terminal 2 - frontend (production build, which is what the demo uses)
cd frontend
npm install
npm run build        # creates frontend/dist
npm run preview      # serves the production build on http://localhost:5173
```

Open **http://localhost:5173** and log in:

| Role | Username | Password | Can do |
| --- | --- | --- | --- |
| Viewer | `user` | `user` | read clients, events, services, dashboard |
| Editor | `admin` | `admin` | everything a viewer can, plus create / update / delete and register / deregister |

For development with hot reload use `npm run dev` in `frontend/` instead of build + preview
(also on port 5173), and `npm run dev` in `backend/` (restarts on file changes).

Check the backend is up: open **http://localhost:3000/health** →
`{"status":"ok","db":"connected"}` (no login needed).

## 3. Configuration (committed `.env` files)

Both `.env` files are committed **on purpose** so grading is reproducible (course
requirement). Every value in them is dedicated to this course project: a dedicated Atlas
database and least-privilege database user, a project-only JWT secret, and the demo
accounts. Nothing in them is reused anywhere else, and they should be rotated or disabled
after grading. `.env.example` in each folder shows the same variables without our values.

### `backend/.env`

| Variable | What it does |
| --- | --- |
| `MONGO_URL` | MongoDB connection string **including the database name** (`.../cis3339?...`). If the name is missing, `cis3339` is used. |
| `PORT` | Port the API listens on (`3000`). |
| `ORG_ID` | `_id` of this deployment's organization. `db:init` creates it and puts the demo accounts in it. |
| `JWT_SECRET` | Secret that signs and verifies login tokens (at least 16 characters). |
| `CORS_ORIGIN` | The **one** browser origin allowed to call the API: `http://localhost:5173`. |
| `SEED_VIEWER_USERNAME` / `SEED_VIEWER_PASSWORD` | Viewer account `db:init` creates (`user` / `user`). |
| `SEED_EDITOR_USERNAME` / `SEED_EDITOR_PASSWORD` | Editor account `db:init` creates (`admin` / `admin`). |
| `SEED_OTHER_ORG_USERNAME` / `SEED_OTHER_ORG_PASSWORD` | Optional editor in a second "Isolation Test Org", used to demonstrate organization isolation (`otheradmin` / `otheradmin`). |
| `JWT_EXPIRES_IN` | Optional. Token lifetime, default `8h`. |
| `SEED_ORG_NAME` | Optional. Name for the organization `db:init` creates, default `Community Health Partners`. |

The backend checks these on startup and stops with a clear message if one is missing or wrong.

### `frontend/.env`

| Variable | What it does |
| --- | --- |
| `VITE_ROOT_API` | Base URL of the backend, no trailing slash (`http://localhost:3000`). Vite bakes it into the build, so **run `npm run build` again after changing it**. |
| `VITE_BASE` | Optional. Only if the site is served from a sub-path such as `/app/`. Default `/`. |

## 4. Database initialization (`npm run db:init`)

```powershell
cd backend
npm run db:init
```

It replaces the old manual setup and the `create_hash.js` utility (removed). In order, it:

1. checks `backend/.env` and stops with **exit code 1** (changing nothing) if a setting is missing or invalid;
2. connects to `MONGO_URL` (**exit code 2** with a hint if it can't, e.g. Atlas Network Access);
3. creates the indexes the API relies on (`users.username` is **unique**; org/date indexes on events, clients and services);
4. creates the organization whose `_id` is `ORG_ID`;
5. creates `user` (viewer) and `admin` (editor) with **bcrypt-hashed** passwords;
6. adds sample data: 16 services, 18 clients and 16 events, 12 of which have registered clients;
7. adds a small **Isolation Test Org** (its own client, service, event and optional `otheradmin` editor);
8. prints a summary of what was created and what was already there.

**Safe to run again.** Every sample record has a fixed `_id`, so a second run creates nothing
new and never overwrites or deletes data. The only things it repairs are the demo accounts
(if their role, organization or password no longer match `.env`, they are fixed so the
documented logins always work) and any plaintext password it finds (replaced by its bcrypt
hash, so the same password keeps working). There is no reset option: to start from an empty
database, drop the database in Atlas (Browse Collections) or Compass, then run `db:init`.

## 5. Security rules (S1) and how to verify them

| Operation | Requires |
| --- | --- |
| Read clients, events, services, dashboard data | logged in (`requireAuth`) → otherwise `401` |
| Create, update, delete, register, deregister | logged in + editor (`requireRole('editor')`) → viewer gets `403` |

- **Organization isolation:** the organization always comes from the login token
  (`req.user.orgId`), never from the request. One helper, `withOrg(filter, req)`, adds it to
  every client/event/service query, so another organization's record is simply `404 not found`.
- **CORS** only allows `CORS_ORIGIN` (no `*`).
- **Failed login** always says `Invalid username or password`, for a wrong username or a wrong password.

**Try it (PowerShell, backend running):**

```powershell
# log in as the viewer and keep the token
$viewer = (Invoke-RestMethod -Method Post -Uri http://localhost:3000/users/login -ContentType 'application/json' -Body '{"username":"user","password":"user"}').token

# denied viewer action: creating a service -> 403 {"error":"You do not have permission to do that"}
Invoke-RestMethod -Method Post -Uri http://localhost:3000/services -Headers @{ Authorization = "Bearer $viewer" } -ContentType 'application/json' -Body '{"name":"Test"}'

# organization isolation: a client of the Isolation Test Org -> 404 {"error":"Client not found"}
$admin = (Invoke-RestMethod -Method Post -Uri http://localhost:3000/users/login -ContentType 'application/json' -Body '{"username":"admin","password":"admin"}').token
Invoke-RestMethod -Uri http://localhost:3000/clients/id/cb0000000000000000000001 -Headers @{ Authorization = "Bearer $admin" }
```

PowerShell shows the 403 and 404 as red errors that contain the JSON body. To print just the
status and body, wrap a call like this:
`try { <command> } catch { $_.Exception.Response.StatusCode.value__; $_.ErrorDetails.Message }`.

In the app: log in as `admin` and open
`http://localhost:5173/clientdetails/cb0000000000000000000001` → **Client not found**. Log in as
`otheradmin` / `otheradmin` and you only see the Isolation Test Org's one client, event and service.

## 6. Registration rules (B1) and errors (B2)

`PUT /events/register?event=<id>&client=<id>` and `PUT /events/deregister?...` (editor only):

| Situation | Response |
| --- | --- |
| First successful call | `200 {"message":"Client added to event" / "Client removed from event", "eventId", "clientId"}` |
| Register a client who is already registered | `200 {"message":"Already registered"}`, no duplicate |
| Deregister a client who isn't registered | `200 {"message":"Not registered"}` |
| Event or client missing, or in another organization | `404 {"error":"Event not found" / "Client not found"}` |

**Try it (PowerShell, using `$admin` from section 5):** event `e00000000000000000000013` is a
sample event with nobody registered, client `c00000000000000000000001` is Maria Garcia.

```powershell
$h = @{ Authorization = "Bearer $admin" }
$q = 'event=e00000000000000000000013&client=c00000000000000000000001'
Invoke-RestMethod -Method Put -Uri "http://localhost:3000/events/register?$q" -Headers $h     # Client added to event
Invoke-RestMethod -Method Put -Uri "http://localhost:3000/events/register?$q" -Headers $h     # Already registered
Invoke-RestMethod -Method Put -Uri "http://localhost:3000/events/deregister?$q" -Headers $h   # Client removed from event
Invoke-RestMethod -Method Put -Uri "http://localhost:3000/events/deregister?$q" -Headers $h   # Not registered
```

Every error from the API has the same shape, `{"error":"Human readable message"}`: `400` for
validation problems, `401` not logged in, `403` not allowed, `404` not found / other
organization / unknown route, `500` for anything unexpected. Stack traces and raw MongoDB
errors are only written to the server console, never sent to the browser.

## 7. Build, lint and tests

```powershell
cd frontend
npm run build      # production build -> frontend/dist (exits 0)
npm run preview    # serve dist/ on http://localhost:5173 (same as "npm run serve")
npm run lint       # ESLint on src/
npm test           # Vitest: useApi, the error interceptor, login/session restore (15 tests)

cd ../backend
npm run lint       # ESLint + Prettier
npm test           # node:test + supertest: S1, B1, B2, db:init (24 tests)
```

The backend tests **never touch the course database**. Each test file uses its own throwaway
database:

- by default an in-memory MongoDB (`mongodb-memory-server`). The first run downloads a MongoDB
  binary once and caches it (a few hundred MB on Windows). To skip the download, point
  `MONGOMS_SYSTEM_BINARY` at an installed `mongod`;
- or, if `TEST_MONGO_URL` is set (e.g. `mongodb://127.0.0.1:27017`), a randomly named database
  on that server, dropped when the tests finish.

## 8. Deployment

What we use for grading is the **production build served locally** (`npm run build` +
`npm run preview`) against the backend and the Atlas database. To put it on the internet, the
same pieces go to a static host and a Node host:

**Database - MongoDB Atlas** (already used by the committed `.env`)
1. Atlas → create a free M0 cluster → **Database Access** → Add New Database User: password
   auth, a new username/password used for nothing else, **Specific Privileges** → `readWrite`
   on database `cis3339` (ours is `cis3339_app`, which can't touch any other database).
2. **Network Access**: allow the backend host's IP. For grading from any machine we allow
   `0.0.0.0/0`; remove it after grading.
3. **Connect → Drivers**: copy the `mongodb+srv://<user>:<password>@<cluster>.mongodb.net/`
   string, put in the password, add the database name after the last `/` (plus the usual
   options), e.g.
   `mongodb+srv://<user>:<password>@<cluster>.mongodb.net/cis3339?retryWrites=true&w=majority`,
   put it in `MONGO_URL`, then run `npm run db:init`. If the password has `@ : / ? # %` in it,
   URL-encode those characters.

**Backend - any Node host** (example: Render "Web Service")
1. Root directory `backend`, build command `npm install`, start command `npm start`.
2. Set the environment variables from `backend/.env` in the host's dashboard. Set
   `CORS_ORIGIN` to the frontend's public URL exactly (e.g. `https://our-app.netlify.app`, no
   trailing slash). `PORT` is usually provided by the host.
3. After it starts, open `https://<backend-url>/health` → `{"status":"ok","db":"connected"}`.

**Frontend - any static host** (examples: Netlify, Render "Static Site")
1. Set `VITE_ROOT_API` to the backend's public URL (in `frontend/.env` or the host's build
   environment), then build: base directory `frontend`, build command `npm install && npm run build`,
   publish directory `frontend/dist`.
2. **SPA fallback (required):** every unknown path must return `index.html`, otherwise
   refreshing `/clientdetails/<id>` gives the host's 404. `frontend/public/_redirects`
   (`/*  /index.html  200`) is copied into `dist/` and does this on Netlify and Render. On
   other hosts add the rewrite `/* → /index.html (200)`. (`npm run preview` already does it locally.)
3. If the site lives under a sub-path, set `VITE_BASE=/sub-path/` before building.

The browser only allows the frontend to call the API when the API's `CORS_ORIGIN` equals the
page's origin, which is why local dev and local preview both run on `http://localhost:5173`.

### Using your own database

Put your own connection string in `MONGO_URL` (local MongoDB works too, e.g.
`mongodb://127.0.0.1:27017/cis3339`), pick any 24-character hex `ORG_ID`, then run
`npm run db:init`.

## 9. Project structure

```
backend/
  app.js                  Express app: CORS, JSON, /health, routes, error handler
  config.js               reads + validates backend/.env
  auth/authMiddleWare.js  requireAuth, requireRole (S1)
  auth/withOrg.js         withOrg(filter, req) - organization isolation (S1)
  middleware/errorHandler.js   one error handler -> {"error": "..."} (B2)
  models/models.js        Mongoose schemas, validation messages, indexes
  routes/                 clients, events (incl. B1 register/deregister), services, users (login), org
  scripts/db-init.js      npm run db:init (D1); scripts/seed-data.js = sample data
  test/                   backend tests (bonus)
frontend/
  src/api/api.js          every HTTP call + the one error interceptor (F2)
  src/composables/useApi.js    async state composable (F2)
  src/components/DataTable.vue reusable table (F3)
  src/store/loggedInUser.js    session restore, roles (F4)
  src/router/index.js     requiresAuth / requiresEditor guard (F4)
  public/_redirects       SPA fallback for static hosts (D2)
  tests/                  frontend tests (bonus)
```

## 10. Known limitations

- The committed `.env` files contain working course credentials (required for grading). They
  must be rotated/disabled after grading; this is not acceptable practice for a real system.
- The login token is kept in `localStorage` (simple, survives refresh, but readable by any
  script running on the page). There are no refresh tokens: after 8 hours the user logs in again.
- There is no user-management screen or password reset; accounts come from `db:init`.
- No rate limiting on login attempts.
- CORS allows one origin, so the frontend must be served from exactly that origin
  (`http://localhost:5173` locally). Running preview on another port needs `CORS_ORIGIN` changed.
- Event dates are whole days (stored as UTC midnight); there are no start/end times.
- The data model allows a client to belong to several organizations, but the app only ever
  creates or edits clients inside the logged-in user's organization. Deleting a client that is
  shared with another organization only removes it from your organization.
- `db:init` has no reset flag on purpose (non-destructive); emptying the database is a manual step.
- The dashboard shows attendance for the last two months only.
- `npm test` in `backend/` downloads a MongoDB binary on its first run unless
  `MONGOMS_SYSTEM_BINARY` or `TEST_MONGO_URL` is set.
- `npm install` on recent npm versions may warn that install scripts were skipped (bcrypt, esbuild,
  vue-demi, mongodb-memory-server). That is expected: they ship prebuilt files and work without them.

## Rubric checklist

Where each grading item is covered, and how to check it yourself.

| Canvas rubric item | Pts | Where / how to check |
| --- | ---: | --- |
| MongoDB can be accessed remotely | 5 | `backend/.env` points at the course **MongoDB Atlas** cluster (§3). Atlas Network Access allows any IP during grading, so `npm run db:init` and `npm start` connect from any machine (§4, §8). |
| Backend runs without errors | 5 | `npm install` + `npm start` (§2). Settings are checked on startup; `http://localhost:3000/health` → `{"status":"ok","db":"connected"}`. |
| Frontend runs and communicates with the backend | 5 | `npm run build` + `npm run preview` on `http://localhost:5173` (§2), the one origin the API's CORS allows (§5, §8). Every page loads real data from the API; the Sprint 2 mocks are gone. |
| Log in as admin or user, and all functions work | 10 | `admin`/`admin` (editor) and `user`/`user` (viewer), created by `db:init` (§2, §4). Clients, events, services, registration, dashboard: see [How it works](#how-it-works); rules in §5 and §6. |
| Required documentation | 10 | This README (prerequisites, install/start, every `.env` variable, db:init, build/test commands, demo users, deployment with SPA fallback + CORS, known limitations), plus [`backend/README.md`](backend/README.md) (API reference) and [`frontend/README.md`](frontend/README.md). |
| Video presentation (10–15 min) | 10 | Submitted on Canvas. It shows database initialization, logging in as both roles, a denied viewer action, an organization isolation test, the client/event/service workflows, `npm run build`, and the production build running. |

| Sprint 3 requirement | Where |
| --- | --- |
| **S1** `requireAuth` (401), `requireRole('editor')` (403), `withOrg`, CORS locked to `CORS_ORIGIN`, same failed-login message | §5 · `backend/auth/` · `backend/app.js` |
| **B1** register / deregister rules (no duplicates, "Already registered", "Not registered", 404 across orgs) | §6 · `backend/routes/events.js` |
| **B2** one `{ "error" }` handler (400/404/500, no stack traces) + `GET /health` | §6 · `backend/middleware/errorHandler.js` |
| **D1** `npm run db:init` (idempotent, non-destructive, checks config, summary, exit codes, demo users with bcrypt, sample data, indexes) | §4 · `backend/scripts/db-init.js` |
| **D2** deployable production build + deployment docs | §2, §7, §8 · `frontend/public/_redirects` |
| Every frontend mock replaced by a real API call | `frontend/src/api/api.js` (no mock adapter) |
| Committed `backend/.env` and `frontend/.env` with a working config | §3 |
| Bonus: automated tests | §7: backend `npm test` (24), frontend `npm test` (15) |

**Definition of done**, step by step: install (§2) → `npm run db:init` on an empty database (§4)
→ start backend and frontend (§2) → log in as viewer and editor (§2) → check the authorization
and isolation rules (§5) → client, event and service workflows (in the app) →
`npm run build` + `npm run preview` (§7).

## How we worked (GitHub workflow)

Nobody pushes to `main` directly. Each member works on their own branch, commits only their own
files, and opens a pull request that **another** member reviews and merges.

```mermaid
flowchart LR
    M["main"] --> B["your branch<br/>sprint3-name-topic"]
    B --> C["small commits<br/>(your own files)"]
    C --> P["pull request"]
    P --> R["review by another<br/>team member"]
    R --> G["merge into main"]
    G --> M
```

Sprint 3 pull requests, in merge order (each one builds on the ones before it):

| # | Member | What | Reviewer |
| --- | --- | --- | --- |
| 1 | Omoteleola | B2 error handler, `/health`, config check, CORS lock-down | Simisola |
| 2 | Asher | S1 `requireAuth` / `requireRole` / `withOrg`, login with `orgId` | Jude |
| 3 | Simisola | Model validation, org-scoped clients and services | Asher |
| 4 | Jude | Org-scoped events + B1 registration rules; frontend on the real API | Omoteleola |
| 5 | Neso | D1 `npm run db:init`, sample data, Mongoose 8, backend/frontend docs | Asher |
| 6 | Omoteleola | Bonus: backend tests | Jude |
| 7 | Simisola | Bonus: frontend tests | Neso |
| 8 | Jude | Atlas database + committed `backend/.env`, this README | Neso |

## Team

Group 24: Asher, Jude, Neso, Omoteleola, Simisola. Work was split into pull requests per
member (table above) and reviewed by another member before merging. AI assistance (Claude) was
used to draft code and documentation; the team reviewed, ran and tested everything before
committing (see the technical report's AI appendix).
