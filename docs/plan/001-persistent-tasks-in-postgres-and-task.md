---
plan_id: 001-persistent-tasks-in-postgres-and-task
spec: 001-persistent-tasks-in-postgres-and-task
feature: Persistent tasks in Postgres and task list in the web UI
gitops_app: ika100-demo/taskboard54-gitops
status: draft
repos:
  - id: taskboard54-gitops
    shape: system
    summary: Postgres resource for the task API, 2 API replicas in dev, API URL for the web UI
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.4, AC-001.5]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard54-api}
      - {replicas: 2, component: taskboard54-api, instance: dev}
      - {env: {API_URL: 'http://taskboard54-api'}, component: taskboard54-web}
    depends_on: []
    done: false
  - id: taskboard54-api
    shape: service-python
    summary: Store tasks in Postgres instead of process memory
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.8]
    criteria:
      - "Given DATABASE_URL points to an empty Postgres database, when the service starts, then it creates its task table itself and GET /tasks answers 200 with [] (system AC-001.1)"
      - "Given tasks were created through POST /tasks, when the service process is restarted against the same database, then GET /tasks returns the same tasks with unchanged id, title, due_date and created_at, oldest first (system AC-001.1) (replaces AC-001.8)"
      - "Given tasks were created, when a caller sends GET /tasks, then the response is 200 with a JSON array of every stored task, each with id, title, due_date and created_at as returned at creation, ordered by creation, oldest first, and every new task gets a positive integer id higher than every existing task's id (gaps allowed) (system AC-001.1) (replaces AC-001.3)"
      - "Given two service instances use the same database, when a task is created through one instance, then GET /tasks on the other instance contains that task (system AC-001.2)"
      - "Given the database is unreachable or does not answer within 5 seconds, when a caller sends POST /tasks or GET /tasks, then the response is 503 with {\"detail\": \"Task storage is unavailable\"}, no task is stored, and GET /ready answers 503 (system AC-001.3)"
      - "Given the database was unreachable, when it becomes reachable again, then GET /ready answers 200 and POST /tasks and GET /tasks work again without a restart of the service (system AC-001.3)"
      - "Given storage in the database, when a caller sends POST /tasks with an invalid title or due_date, then the response is the unchanged 422 naming the field, and when 1000 tasks are stored in the database, even with creates arriving at two instances at once, a valid POST /tasks answers 409 {\"detail\": \"Task limit of 1000 reached\"}; in both cases no task is stored (system AC-001.8)"
    arguments: |
      DATABASE_URL is injected by the gitops `uses: postgres`; GET /health stays 200 during a database outage
      (liveness must not restart pods), only /ready reflects the database. The 409 limit check and the insert
      run in one transaction serialized across instances (for example an advisory lock), so two instances
      cannot exceed 1000.
    depends_on: []
    done: false
  - id: taskboard54-web
    shape: web-nextjs
    summary: Task list and create form on the start page
    acs: [AC-001.4, AC-001.5, AC-001.6, AC-001.7]
    criteria:
      - "Given GET /tasks on the API returns tasks, when a visitor opens /, then the page lists every task in the order the API returns them, each with its title and its due_date as YYYY-MM-DD or the text \"No due date\" (system AC-001.4)"
      - "Given GET /tasks on the API returns [], when a visitor opens /, then the page shows \"No tasks yet\" (system AC-001.4)"
      - "Given / is open, when the visitor enters a title, optionally picks a due date in the date picker and submits, then the web server sends POST /tasks to API_URL with the title as entered and due_date as YYYY-MM-DD or null, and on 201 the new task appears in the list without a manual reload and the form is emptied (system AC-001.5)"
      - "Given / is open, when the visitor submits an empty or whitespace-only title, then \"Title is required\" is shown next to the form, or for a title longer than 200 characters \"Title must be at most 200 characters\"; no request is sent, the entered values stay and no task is added (system AC-001.6)"
      - "Given / is open, when the API answers POST /tasks with 409, then \"Task limit of 1000 reached\" is shown next to the form, or with 422 naming title the matching title message, or with 422 naming due_date \"The task could not be saved. Please try again.\"; the entered values stay and no task is added (system AC-001.6)"
      - "Given the API is unreachable, does not answer GET /tasks within 5 seconds, or answers with any status other than 200, when a visitor opens /, then the page still loads with status 200 and shows \"Tasks could not be loaded. Please try again later.\" instead of the list (system AC-001.7)"
      - "Given the API is unreachable, does not answer POST /tasks within 5 seconds, or answers with a status the contract does not list (including 503), when the visitor submits the form, then the page shows \"The task could not be saved. Please try again.\" and keeps the entered values (system AC-001.7)"
    arguments: |
      The browser never calls the API: the list is fetched on the web server (server component, no caching)
      and the create goes through a server action or route handler that calls API_URL. API_URL is read from
      the environment at request time, not baked into the build. Replaces the template's landing content on /.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard54-api
    overlay: dev
    apply_after: taskboard54-api
    note: the Postgres resource and DATABASE_URL land with the before-merge system PR, so the new API image can roll out as soon as its PR merges
  - service: taskboard54-web
    overlay: dev
    apply_after: merge_of_all
    note: the UI is pinned once the persistent API is live, so a created task survives the next API redeploy
---

## taskboard54-gitops — Postgres resource for the task API, 2 API replicas in dev, API URL for the web UI

**Shape:** `system` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.4, AC-001.5 · **Depends on:** []

Lands before any component PR merges. `resource: postgres` declares the system's one Postgres (A1: used only by the task API), and `uses: postgres` on `taskboard54-api` injects `DATABASE_URL`, the storage AC-001.1 and AC-001.3 depend on. AC-001.2 states two API instances; the API runs only in `dev` (A9: every environment the components run in), so `replicas: 2` on the `dev` instance makes the shared-storage behaviour real and verifiable after deploy. `API_URL: http://taskboard54-api` lets the web server reach the API by its in-cluster service name (AC-001.4, AC-001.5). Both components are already exposed; no `expose` operation is needed.

## taskboard54-api — Store tasks in Postgres instead of process memory

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.8 · **Depends on:** []

The in-memory `TaskStore` is replaced by a Postgres-backed store reading `DATABASE_URL`. The API owns persistence across restarts and the increasing-id rule (AC-001.1, superseding its own AC-001.8 and the "one higher, starting at 1" part of AC-001.3, A3), a list shared by all instances (AC-001.2), the `503` and `/ready` behaviour during a database outage with recovery without restart (AC-001.3, A5), and keeps the `422`/`409` input rules and the 1000 limit unchanged (AC-001.8, A4). Tasks in memory at the switch are not migrated (A2). The `/tasks` contract below is unchanged except for the new `503`.

## taskboard54-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.4, AC-001.5, AC-001.6, AC-001.7 · **Depends on:** []

The template landing page on `/` becomes the task list and create form (A6). All API calls happen on the Next.js server against `API_URL`, so no cross-origin call leaves the browser and no API URL is exposed to it. The web UI validates the title before sending, shows fixed English messages for the API's refusals (A7), and degrades to the two fixed failure messages when the API is down or slow (AC-001.7). It needs no `depends_on`: the `GET`/`POST /tasks` contract already exists in the deployed API, and the only addition (`503`) is handled as an unlisted response anyway.

One decomposition: the API alone owns storage, the web UI alone owns presentation and talks only to the API (A1), and the gitops repo provides the database and wiring as data. No shared library: the contract is two endpoints with three fields, which each side copies from this section.

## Contract

Provider: `taskboard54-api`. Consumer: `taskboard54-web` (server side only). Both endpoints are at the API's root, unauthenticated (A8), JSON in and out. In-cluster base URL: the value of `API_URL` (`http://taskboard54-api`).

**`POST /tasks`**

Request body (JSON object; unknown fields are ignored):

| Field | Type | Rule |
|---|---|---|
| `title` | string | required; 1 to 200 characters; at least one non-whitespace character; stored exactly as sent |
| `due_date` | string `YYYY-MM-DD` or `null` | optional, default `null`; a real calendar date; past dates allowed |

Responses:

- `201` — the created task:
  ```json
  {"id": 42, "title": "Buy milk", "due_date": "2027-01-15", "created_at": "2026-12-27T10:15:30.123456Z"}
  ```
  `id` is a positive integer higher than every existing task's `id`; gaps are allowed (A3). `created_at` is ISO 8601 UTC ending in `Z`, set by the server. `due_date` is `null` when omitted or sent as `null`.
- `422` — FastAPI's native validation body; nothing is stored:
  ```json
  {"detail": [{"type": "string_too_long", "loc": ["body", "title"], "msg": "<text>", "input": "<value>"}]}
  ```
  The field is the last element of `loc` (`title` or `due_date`). `type` per case: missing title `missing`; non-string title `string_type`; empty title `string_too_short`; longer than 200 `string_too_long`; whitespace only `value_error`; bad `due_date` `value_error`. Body validation runs before the limit and storage checks.
- `409` — 1000 tasks are already stored in the database; nothing is stored:
  ```json
  {"detail": "Task limit of 1000 reached"}
  ```
- `503` — the database is unreachable or did not answer in time; nothing is stored:
  ```json
  {"detail": "Task storage is unavailable"}
  ```

**`GET /tasks`**

- `200` — JSON array of every stored task, ordered by creation (`created_at`, then `id`), oldest first, each in the `201` shape with the values returned at creation; `[]` when there are none. No query parameters, no pagination.
- `503` — `{"detail": "Task storage is unavailable"}` as above.

**`GET /ready`** — `200` `{"status": "ready"}` when a database round trip succeeds, `503` otherwise. **`GET /health`** stays `200` regardless of the database.

**Web UI messages** (fixed English text, shown next to the form or in place of the list):

| Situation | Text |
|---|---|
| list empty | `No tasks yet` |
| task without due date | `No due date` |
| title empty or whitespace only (client check, or API `422` on `title` with `missing`/`string_too_short`/`value_error`) | `Title is required` |
| title longer than 200 (client check, or API `422` on `title` with `string_too_long`) | `Title must be at most 200 characters` |
| API `409` | `Task limit of 1000 reached` |
| list could not be fetched | `Tasks could not be loaded. Please try again later.` |
| create failed for any other reason | `The task could not be saved. Please try again.` |

No events.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard54-api
    consumers: [taskboard54-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard54-api
    consumers: [taskboard54-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard54-api
    consumers: [taskboard54-web]
```

Prose rules no tool checks: a title of only whitespace is refused (`value_error`); the web UI applies the same check (`title.trim() === ""`) but sends the title untrimmed. `due_date` must be a real calendar date in `YYYY-MM-DD`; the web UI's date picker (`<input type="date">`) only produces that form, and an empty picker is sent as `null`. At most 1000 tasks are stored; only the API checks this (`409`).

### Errors

`service-python` provider:

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "The task could not be saved. Please try again."}
  shown: {taskboard54-web: fixed}
```

The web UI never shows the API's `msg` or `detail` text; it maps the listed cases to the fixed messages above. Any response the contract does not list (`503`, other `5xx`, other `4xx`, a `422` on `due_date`, a body that is not the documented JSON) is treated as a failure: on `GET /tasks` the page shows `Tasks could not be loaded. Please try again later.`, on `POST /tasks` it shows `The task could not be saved. Please try again.`, keeps the entered values and adds nothing to the list. The web UI never retries a `POST` automatically, so a task is never created twice.

### Timeouts

- `taskboard54-web` → `GET /tasks`: 5 seconds total; on timeout or connection error the page renders with status `200` and the load-failure message. No retry within the request.
- `taskboard54-web` → `POST /tasks`: 5 seconds total; on timeout or connection error the save-failure message, entered values kept. No retry.
- `taskboard54-api` → Postgres: connect timeout 3 seconds and statement timeout 5 seconds; on either, or a refused connection, `POST`/`GET /tasks` answer `503` and `/ready` answers `503`. The connection pool reconnects on the next request, so the endpoints recover without a restart once the database is back.

## System repo PR

The before-merge PR of `taskboard54-gitops` applies the four operations in order (postgres resource, `uses` on the API, 2 API replicas in `dev`, `API_URL` on the web) and is merged before any component PR. After Argo reconciles `dev`: the Postgres instance is ready, the API pods have `DATABASE_URL` and there are 2 of them, the web pod has `API_URL=http://taskboard54-api`.

Pins: `taskboard54-api` in `dev` right after its PR merges; `taskboard54-web` in `dev` after all PRs merged. Verify after each reconcile: `POST /tasks` on `taskboard54-api.taskboard54-dev.localhost`, delete one API pod, `GET /tasks` still returns the task (AC-001.1, AC-001.2); open `taskboard54-web.taskboard54-dev.localhost`, the task is listed, create one from the form and see it appear (AC-001.4, AC-001.5). Staging and prod have no instances of either component, so nothing is pinned there.
