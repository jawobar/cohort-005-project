# Research: running time-based work in Cadence

Ticket: [#3](https://github.com/jawobar/cohort-005-project/issues/3) (map: [#1](https://github.com/jawobar/cohort-005-project/issues/1)).
Question: how can Cadence run time-triggered work, such as nudging a Student who stopped watching a course? What does each option cost when you run more than one instance, after restarts and missed runs, in local dev, and in Vitest tests?

This file sets out trade-offs. It does not make the decision.

## 1. How Cadence runs today (from the repo)

- `npm start` = `react-router-serve ./build/server/index.js`, and `npm run dev` = `react-router dev`, which is Vite (`package.json`). `react-router.config.ts` sets only `ssr: true` and has no server hooks.
- `@react-router/serve` 8.3.0 (`node_modules/@react-router/serve/dist/cli.js`) imports the server build, mounts it on an Express app and calls `app.listen`. On `SIGTERM`/`SIGINT` it only calls `server.close()`. **It has no hook for startup code.** The only way to start a timer under it is a module-scope side effect in some server module.
- React Router's docs call the App Server "production-ready but basic". They say it is deliberately not customisable: "if you need to customize the underlying `express` server, we'd rather you manage the server completely". They point to migrating to `@react-router/express`, and they advise against relying on module side effects without your own server. Source: https://reactrouter.com/api/other-api/serve
- The database is one SQLite file, `data.db`, opened lazily through better-sqlite3 in WAL mode (`app/db/index.ts`). SQLite's WAL docs say "All processes using a database must be on the same host computer; WAL does not work over a network filesystem", and "there can only be one writer at a time". Source: https://www.sqlite.org/wal.html
  - **What this means for "more than one instance":** while Cadence stays on one SQLite file, more than one instance can only mean several processes on **one host**. In practice that is the brief overlap during a deploy or restart, or someone adding a process manager cluster. Scaling across hosts would mean leaving the single-file setup, and that is a bigger decision than the scheduler.
- There are no tables for jobs or notifications. The nudge signal would come from `video_watch_events` (`user_id`, `lesson_id`, `created_at`), `lesson_progress` and `enrollments` (`app/db/schema.ts`).
- Vitest runs with `globals: true` and no special environment (`vitest.config.ts`).

### A framing that matters more than the library choice

Time-based work comes in two shapes:

1. **Sweep (state-derived).** Every N minutes, query "enrolled Students whose last watch event is older than X days and who have not been nudged for this stall", then send and record the send. The nudge case fits this naturally: "stopped watching" is the *absence* of an event, so nothing fires at the moment it happens. A sweep is self-healing. A run missed during downtime is caught by the next run, provided the "already sent" record is the idempotency guard.
2. **Delayed per-event job.** When event E happens, do Y at time T, for example "24h after Enrollment, send a welcome follow-up". This needs durable storage of pending work, or a provider that stores it, and it needs cancellation when the condition goes away.

Options A and B below only give you a *tick*. Options C and D give you *durable pending work*. Option E moves both out to a vendor. C and D still need a tick from A or B to poll.

## 2. Options

### A. In-process cron library (croner, node-cron)

- **croner:** "Operates in-memory, with no need for a database or configuration files." It has the options `protect` (overrun protection: "Will block new triggers as long as an old trigger is in progress"), `timezone`, `catch`, `paused`, `startAt` and `nextRun()`. It describes no persistence and no catch-up of runs missed while the process was down. Source: https://github.com/Hexagon/croner
- **node-cron v4** (a TypeScript rewrite): "does not persist state to a database". It has the options `name`, `timezone`, `noOverlap` and `maxExecutions`, and an `execution:missed` event that the README does not describe in detail. Its `distributed: true` option "ensures only one instance executes each scheduled fire… Out of the box it uses an env-var flag; for high availability, plug in a Redis coordinator". The README itself recommends a queue or workflow engine for durable or exactly-once work. Source: https://github.com/node-cron/node-cron
- **More than one instance:** every process schedules its own copy, so each fire runs N times. You need an idempotent job, for example a unique "nudge sent" row, or a lock row in SQLite. node-cron's coordinator assumes Redis, which Cadence does not have.
- **Restarts and missed runs:** fires due while the process was down are lost. This is fine for a sweep and wrong for delayed per-event jobs.
- **Where it starts:** under `react-router-serve` it has to be a module-scope side effect, which the React Router docs advise against (above). In dev, Vite can re-evaluate server modules on change. That is our inference from how Vite HMR works, not something the RR docs state for Vite. It could register duplicate schedules unless the scheduler is guarded on `globalThis`. The clean fix is to switch to an `@react-router/express` custom server and start the scheduler next to `app.listen`.
- **Local dev:** it runs automatically while `npm run dev` is up, which is convenient. A short interval during dev can be noisy.
- **Tests:** keep the job a plain function, such as `runNudgeSweep({ now })`, and test it directly against a test database. Leave the cron wiring untested, or test it with fake timers (see section 3).
- **Implies:** a new dependency, an optional server change, and no new infrastructure. You must design for at-least-once and duplicate execution yourself.

### B. External cron calling a protected route

- A platform scheduler calls something like `POST /internal/cron/nudges` with a shared-secret header. The route action runs the sweep.
- **Platform facts:**
  - Render cron jobs are separate services, use UTC, and "Render guarantees that at most one run of a given cron job is active at a given time". Crucially, "Cron jobs can't provision or access a persistent disk". A Render cron therefore **cannot** open Cadence's `data.db` directly and has to call the web service over HTTP. Source: https://render.com/docs/cronjobs
  - Fly.io describes a Cron Manager (one-off Machines), Supercronic inside the app container ("Only run one copy of the cron process"), Scheduled Machines ("just interval buckets"), and external services such as GitHub Actions. Source: https://docs.fly.io/blueprints/task-scheduling
  - The GitHub Actions `schedule` trigger runs at most every 5 minutes. It "can be delayed during periods of high loads… some queued jobs may be dropped", and in public repos it is disabled after 60 days without activity. That makes it unsuitable as the production tick. Source: https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows
- **More than one instance:** one HTTP call lands on one instance, so you get single execution per tick without coordination. A retried call can still double-run, so the job should stay idempotent.
- **Restarts and missed runs:** if the app is down at tick time, that tick fails. The next tick recovers when the job is a sweep. The scheduler's retry policy is whatever the platform offers.
- **Request limits:** work runs inside an HTTP request, so it is subject to proxy and request timeouts. Keep each sweep bounded, for example by batch size.
- **Local dev:** nothing fires on its own. Trigger it with `curl` or an npm script, which is explicit and predictable.
- **Tests:** call the route's `action` with a `Request` built in Vitest, with and without the secret. The sweep function is tested as in A.
- **Implies:** no in-process timers, no server change and no new npm dependency. You need a secret in env, a hosting-specific scheduler config, and an auth path that bypasses the DevUI session.

### C. Polled job table in SQLite (hand-rolled)

- A Drizzle table such as `jobs(id, type, payload, run_at, status, attempts, locked_until, …)`. Enqueue a row with a future `run_at`. A poller claims due rows atomically and runs them.
- **Atomic claim:** SQLite supports `UPDATE … RETURNING` since 3.35.0, which lets a single statement mark rows `running` and return them. Caveats: the returned row order is arbitrary, and the statement must be top-level, so it cannot sit in a CTE or subquery. Source: https://www.sqlite.org/lang_returning.html. better-sqlite3 is synchronous, and WAL allows one writer at a time, so a claim inside a transaction cannot be double-claimed by another process on the same host (https://www.sqlite.org/wal.html).
- **More than one instance:** safe on one host if claims are atomic. Pollers in several processes simply compete.
- **Restarts and missed runs:** pending rows survive restarts, and overdue rows run on the next poll, which gives natural catch-up. Jobs that were in flight during a crash need a lease (`locked_until`) so they can be reclaimed. This makes delivery at-least-once.
- **Still needs a tick:** the poller is either an in-process `setInterval` (with A's caveats about where it starts) or an external tick from B.
- **Local dev:** works offline against `data.db`. Jobs are inspectable with SQL, and you can trigger the poller by hand.
- **Tests:** enqueue rows, then call `runDueJobs(now)` with an injected clock. This is fully deterministic and needs no timers.
- **Implies:** the most code to own, covering retries, backoff, leases and cleanup. In return it fits the existing Drizzle schema, migrations and seed workflow, and it supports both sweeps and delayed per-event jobs. Growth in write volume shares SQLite's single writer with the app.

### D. SQLite-backed job libraries

These exist, but all are small projects:

- **plainjob:** supports `better-sqlite3` via `better(...)` and `bun:sqlite`. It offers delayed jobs (`queue.add(name, data, { delay })`), cron jobs (`queue.schedule(name, { cron })`), `defineWorker(...)`, `worker.stop()` for graceful shutdown, `defineQueue({ timeout })` for stuck jobs, re-queueing if a worker dies, and cleanup helpers. Its README shows one worker process per CPU sharing the same file. It is MIT-licensed with about 99 stars, and its throughput claim is self-reported. Source: https://github.com/justplainstuff/plainjob
- **liteque** (karakeep-app): "A simple typesafe sqlite-based job queue for Node.js". It has `numRetries`, `timeoutSecs`, `concurrency`, `pollIntervalMs` and a Zod `validator`. The README does not mention delayed or `runAt` jobs, cron, or multi-process use, and does not name its SQLite driver. It is MIT-licensed with about 80 stars. Source: https://github.com/karakeep-app/liteque
- Others found (sqliteq, workmatic, `@inharness-ai/sqlite-queue`) are newer still. Source: search results on npm and GitHub, not evaluated further.
- **Implies:** less code than C, but the dependency is young. The library owns its own tables, outside Drizzle migrations and seed, and you still have to verify how it behaves under `react-router dev` and `react-router-serve` (see A). Restarts, multi-instance use and tests behave as in C, provided the library's claim and lease logic is sound. Its source would need review before relying on it.

### E. Hosted notification provider delays and workflows

- **Knock:** delay steps can be fixed, *dynamic* (an ISO-8601 timestamp or duration taken from trigger data), *relative* to a timestamp, or a time window. The maximum delay is 365 days. Source: https://docs.knock.app/designing-workflows/delay-function. Cancelling uses a `cancellation_key` sent at trigger time. Cancellation applies only while the run is paused in a batch, delay, wait-for-event or fetch step. The call returns `204` when the cancellation is *queued*, and Knock advises waiting at least 5s after triggering. Source: https://docs.knock.app/send-notifications/canceling-workflows. A batch window lasts up to 90 days (https://docs.knock.app/designing-workflows/batch-function). A **fetch** step calls your HTTP endpoint mid-workflow and merges the JSON response into the run's data, with a 15s timeout and 2 retries (https://docs.knock.app/designing-workflows/fetch-function).
- **Novu:** has fixed, scheduled (by subscriber time zone) and dynamic delays (a payload ISO timestamp or duration). Maximum delay depends on the plan: Free 24h, Pro 7 days, Team 90 days, Enterprise custom. Source: https://docs.novu.co/platform/workflow/add-and-configure-steps/action-steps/delay. To cancel pending delays or digests, call `DELETE /v1/events/trigger/{transactionId}` (https://docs.novu.co/api-reference/events/cancel-triggered-event).
- **Courier:** Journeys (current) and Automations (legacy) have delay steps. A run can be cancelled by `cancelation_token` or `run_id`. Sources: https://www.courier.com/docs/api-reference/journeys/cancel-journey-runs, https://www.courier.com/docs/platform/automations/cancel
- **Fit for "stopped watching":** a provider can only delay *after a trigger*. The two patterns are:
  - (i) Trigger "maybe-nudge" on watch activity with a delay and a cancellation key per Student and course, then cancel and re-trigger on each later watch. That is an API call per watch event, and it carries the 5s cancel race on Knock.
  - (ii) Let the workflow's fetch step call back into Cadence to check whether the Student resumed.

  Either way, Cadence must call out on watch events and must expose a route the provider can reach. The alternative is to still run a sweep (A, B or C) and use the provider only for delivery.
- **More than one instance and restarts:** the provider holds pending state, so app restarts do not lose delayed work. The trigger call itself can still fail or be duplicated, so idempotency keys matter (Novu has an `Idempotency-Key` header).
- **Local dev:** needs network access and a provider dev environment. Delays are hard to observe locally. The fetch-step callback cannot reach `localhost` without a tunnel.
- **Tests:** mock the SDK client and assert on trigger and cancel calls. Real delay behaviour is only testable against the vendor.
- **Implies:** time-based work is tied to the build-vs-buy decision. Plan limits (Novu Free caps delays at 24h) and pricing become constraints, and the provider becomes a runtime dependency for nudges.

## 3. Testability with Vitest (applies to all options)

- `vi.useFakeTimers()` fakes `setTimeout`, `setInterval`, `setImmediate` and `Date`, but not `process.nextTick` or `queueMicrotask` unless you list them in `toFake`. `vi.advanceTimersByTimeAsync` also runs asynchronously set timers. `vi.setSystemTime` without fake timers mocks only `Date.*` and `Temporal.Now.*`. Sources: https://vitest.dev/api/vi.html, https://vitest.dev/guide/mocking/timers
- The pattern that works for every option is to keep "what is due" and "do it" as pure or DB functions that take `now` as a parameter. The scheduler (cron, route or poller) then stays a thin adapter, and most tests need no timers at all.

## 4. Side-by-side

| | A. In-process cron | B. External cron → route | C. SQLite job table | D. SQLite job lib | E. Provider delays |
|---|---|---|---|---|---|
| New infra | none | platform scheduler + secret | none | none | vendor account |
| Durable delayed per-event jobs | no | no | yes | yes | yes (vendor-held) |
| Sweep fits | yes | yes | yes | yes (cron jobs) | needs fetch-step callback or still a sweep |
| >1 process, same host | duplicates unless idempotent or locked | single per tick | safe with atomic claim | per library | n/a (vendor) |
| Missed runs after restart | lost (sweep self-heals) | tick fails (sweep self-heals) | caught up from table | caught up | unaffected |
| Fits `react-router-serve` as-is | only via module side effect | yes | poller needs A or B | poller needs A or B | yes |
| Local dev | runs on its own | trigger by hand | offline, inspectable | offline | network, tunnel for callbacks |
| Vitest | test job fn; fake timers for wiring | call `action` with `Request` | `runDueJobs(now)` | depends on lib | mock SDK |
| Code to own | small | small | largest | medium | small locally, logic lives in vendor |

## 5. What each choice implies

- **A or B plus an idempotent sweep** is the smallest step that covers the motivating nudge. B avoids touching the server entry. A can lead to swapping `react-router-serve` for `@react-router/express`.
- **C or D** is needed once v1 includes "do X at time T after event E" Notifications, or wants retries and history that the app owns. They still need A or B as the tick.
- **E** only removes the scheduler if the build-vs-buy ticket picks a provider *and* we accept the trigger-and-cancel or fetch-callback shape for "stopped watching". Otherwise Cadence still needs A, B or C next to it.
