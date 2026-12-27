---
spec_id: 001-persistent-tasks-in-postgres-and-task
title: Persistent tasks in Postgres and task list in the web UI
status: done
priority: P1
shape: system
---

# 001 — Persistent tasks in Postgres and task list in the web UI

## Problem

The task API keeps tasks in its process memory: every restart, redeploy or crash loses all tasks, and a second running instance would show a different list. The web UI is still the template's landing page, so the only way to see or record a task is to call the API by hand. People using the task board need their tasks to survive deploys and need a page where they can see and add tasks without tooling. Both are needed now because the system is being deployed regularly, and each deploy currently wipes the board.

## Stories

As a task board user, I want the tasks I recorded to still be there after the system was redeployed or restarted, so that I can rely on the board as my list of work.
**Repos:** taskboard54-api, taskboard54-gitops

As a task board user, I want to open the web UI and see every task with its due date, so that I know what needs doing without calling the API.
**Repos:** taskboard54-web, taskboard54-api, taskboard54-gitops

As a task board user, I want to create a task with a title and an optional due date from the web UI, so that I can record work in the browser.
**Repos:** taskboard54-web, taskboard54-api, taskboard54-gitops

## Acceptance criteria

- **AC-001.1** Given tasks were created through `POST /tasks`, when every instance of the task API is restarted or redeployed, then `GET /tasks` returns the same tasks with unchanged `id`, `title`, `due_date` and `created_at`, oldest first, and the next created task gets an `id` higher than every existing task's `id`.
- **AC-001.2** Given the task API runs with 2 instances, when a task is created through one instance, then a `GET /tasks` answered by either instance contains that task.
- **AC-001.3** Given the database is unreachable, when a caller sends `POST /tasks` or `GET /tasks`, then the response is `503` with a `detail` message saying the task storage is unavailable, no task is created, and the API's readiness check `/ready` answers `503` until the database is reachable again, after which both endpoints work without a restart.
- **AC-001.4** Given tasks exist, when a visitor opens the web UI's start page `/`, then the page lists every task returned by the API, oldest first, each showing its title and its due date as `YYYY-MM-DD` or the text "No due date"; given no tasks exist, the page shows "No tasks yet".
- **AC-001.5** Given the start page is open, when the visitor enters a title and optionally picks a due date in the create form and submits it, then the new task appears in the list without a manual page reload, the form is emptied, and `GET /tasks` on the API contains the task with that `title` and `due_date`.
- **AC-001.6** Given the start page is open, when the visitor submits the form with an empty or whitespace-only title or a title longer than 200 characters, or the API refuses the task because the limit of 1000 tasks is reached, then the page shows an error message next to the form ("Title is required", "Title must be at most 200 characters" or "Task limit of 1000 reached"), keeps the entered values, and no task is added.
- **AC-001.7** Given the task API is unreachable or answers with an error from the web UI, when a visitor opens the start page, then the page still loads and shows "Tasks could not be loaded. Please try again later." instead of the list; when a visitor submits the form in that state, the page shows "The task could not be saved. Please try again." and keeps the entered values.
- **AC-001.8** Given the task API with storage in the database, when a caller sends `POST /tasks` with an invalid `title` or `due_date`, or more than 1000 tasks would be stored, then the response is `422` naming the field or `409` with the limit message exactly as before, and no task is stored. (guard)

## Non-goals

- Editing, completing or deleting tasks, in the API or in the web UI.
- Filtering, sorting options or pagination of the list.
- Authentication, users or per-user task lists: anyone who can reach the web UI or the API may see and create tasks.
- Moving tasks that exist in the API's memory at the time of the switch into the database.
- Database backups and restore.
- Live updates of the list when another person creates a task (a reload shows them).

## Assumptions

- **A1** The database is one Postgres resource of the system, used only by the task API; the web UI never talks to the database and reads and writes tasks only through the task API (other option: the web UI reads the database directly; affects AC-001.4, AC-001.5).
- **A2** Tasks in the API's memory at the time of the switch are not carried over; the board starts empty in the database. They are lost on every restart today anyway (other option: a one-time copy; affects AC-001.1).
- **A3** Task ids stay positive integers that increase with each created task, but may have gaps; "exactly one higher, starting at 1" from the API's in-memory spec no longer holds (other option: keep strictly gapless ids; affects AC-001.1).
- **A4** The limit of 1000 stored tasks and all input rules of the existing task API stay unchanged (other option: raise or drop the limit now that tasks are not in memory; affects AC-001.6, AC-001.8).
- **A5** A database outage answers `503` with a `detail` message and makes the API report not ready (other option: `500`, or keep `/ready` green; affects AC-001.3).
- **A6** The task list and create form replace the template content of the web UI's start page `/`, in the same order as the API (oldest first) (other option: a separate `/tasks` page, or newest first; affects AC-001.4, AC-001.5).
- **A7** The web UI checks the title (required, not blank, at most 200 characters) before sending, shows the API's refusals with fixed English messages, and offers the due date as a date picker, so an invalid date format cannot be entered (other option: show the API's raw error text; affects AC-001.6).
- **A8** The web UI is open to everyone like the API, following the API's earlier decision of no authentication (other option: protect the web UI with a login; affects AC-001.4–AC-001.7).
- **A9** The feature runs in every environment the components run in; no environment limit is set (other option: dev only; affects all criteria).

## Notes for the architect

- In-cluster the web UI can reach the API by its service name (`http://taskboard54-api`); fetching on the web server side avoids exposing a cross-origin API call from the browser.
- `/resource:add postgres` with `uses: [postgres]` on the task API injects `DATABASE_URL`; the API's own in-memory spec (taskboard54-api `001-create-and-list-in-memory-tasks`) has AC-001.8 (tasks lost on restart) and the "one higher" id rule in AC-001.3 that the API's component spec must supersede.

## Open questions

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-27 created
- 2026-12-27 priority P1 proposed: P1: normal bug or feature
- 2026-12-27 approved
- 2026-12-27 building
- 2026-12-27 done
