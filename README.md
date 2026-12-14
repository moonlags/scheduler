# scheduler

Web application in Go for automatic shift scheduling of store staff.
Prototype use case: cashiers, whose monthly schedule is currently made by hand.

## Status

Early development. Done so far:
- HTTP server on chi: request logging, panic recovery, per-IP rate limiting,
  cross-origin request protection
- Login with sessions (only the token hash is stored; expired sessions are
  purged in the background)
- Bootstrap admin account from environment (created or password updated on
  startup)
- Server-rendered pages (html/template) with partial rendering for HTMX requests
- Database access via sqlx with embedded goose migrations
- Templates and static assets embedded into the binary
- Placeholder employee store, handlers and templates (unrouted; the `employees`
  table is not in a migration yet)

Not implemented yet: schedule generation, routed employee UI, employees and
contract hours, day-off and sick-leave requests, roles and invite-based
registration, profile management, organizations/branches, audit history,
e-mail notifications.

## Planned
- Four roles: Darbinieks, Vecākais darbinieks, Uzņēmuma administrators,
  Sistēmas administrators; invite-only registration links
- Organizations (companies) and branches, branch opening hours, staffing
  intervals, max shift length and min rest between shifts
- Generate a monthly schedule from staffing needs per weekday/time of day,
  workloads (full / 3/4 / half / quarter), approved days off and sick leave;
  prefer employees with fewer planned hours, keep manual edits within branch
  limits, and report hour shortages
- Hour summary and shortage report computed on every read; free shifts computed
  from settings and existing shifts, with substitute suggestions
- Audit history and e-mail notifications

## Layout

```
cmd/scheduler/main.go        entrypoint: config -> database -> HTTP server
internal/config/             environment configuration
internal/store/              database connection, queries, migrations
internal/store/migrations/   SQL migrations (embedded)
internal/web/                HTTP handlers, routing, middleware
internal/web/templates/      html/template pages and fragments (embedded)
internal/web/static/         CSS and JS assets (embedded)
docs/pdf/                    thesis LaTeX source (product scope, planned schema) and PDF
docs/diagrams/               drawio diagram sources
docs/media/                  rendered diagram images
docs/presentation/           presentation sources
docs/requirements/           assignment and style requirements
```

The binary is self-contained: migrations, templates and static files are
compiled in with `go:embed`, so it only needs a database path at runtime.

## Documentation

Thesis material lives in `docs/`: product scope, requirements and planned data
model in `docs/pdf/documentation.tex`, diagram sources in `docs/diagrams/`,
rendered diagrams in `docs/media/`.

## Run

Copy `.env.example` to `.env`, adjust it, then:

```
go run ./cmd/scheduler
```

`DB_URI` is required; `PORT`, `ADMIN_EMAIL` and `ADMIN_PASSWORD` have defaults.
The admin account is created (or its password updated) on startup.

## Test

```
go test ./...
```
