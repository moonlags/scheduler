# Repository Guidelines

Diploma project: a Go web app for automatic shift scheduling of store staff
(prototype use case: cashiers). The written thesis is Latvian; code, comments
and commits are English; chat with the user is English.

Keep it simple: standard library + `chi` + `html/template` + `sqlx` + SQLite.
No ORM, no frontend framework, no JS build step. Extend existing patterns
instead of adding packages or layers.

## Project Overview

The binary is a self-contained server: migrations, templates and static assets
are compiled in with `go:embed`; the only runtime input is a SQLite path.

Implemented today: env config, SQLite via `sqlx` with embedded goose
migrations, cookie sessions (only the token hash is stored), hourly session
purge, per-IP rate limiting, cross-origin protection, and the
index/login/dashboard/logout pages.

Not implemented: schedule generation (`internal/schedule` does not exist),
routed employee UI, invite-based registration, profile management,
organizations/branches, the four-role model, day-off/sick-leave requests,
audit log, e-mail. `users.is_admin` is a placeholder for the real role model.
Migration `00001_init.sql` predates the planned 14-table schema in
`docs/pdf/documentation.tex` §3.3/§4.1 (`company`, `branch`, role subtables,
workloads, `shifts`, requests, history).

Product scope lives in `docs/pdf/documentation.tex` (requirement IDs like
`1.2.8.9` are stable; cite them in reviews/tests). Key rules that constrain
future code:

- Roles: `Darbinieks < Vecākais darbinieks < Uzņēmuma administrators`; a higher
  role inherits the lower role's actions within its own scope. `Sistēmas
  administrators` is not under company admin and does not manage branches,
  employees or schedules; it inherits only registered-user capabilities.
  Enforce server-side per request, never in templates.
- Invite-only registration: single-use link, 7 days, role + company (+ branch
  for senior/employee, + workload for employee) baked into the link; link code
  stored in plain text. No public sign-up. Email-change confirmation link: 24 h,
  single-use, hash stored in DB.
- Scheduling: month norm = working days × 8 h × workload (0..1; planned
  classifier `workloads.hour_count` 160/120/80/40, fraction = hours/40); one
  continuous shift per employee per day, inside branch hours, ≤ max length,
  respecting min rest between shifts; shifts never cross midnight. Generate
  only current/future months, replacing from today and preserving earlier days;
  approved day-offs and sick leave are never scheduled; prefer employees with
  fewer planned hours. Generation must not exceed month norm; manual edits may
  exceed it only after a warning/confirmation.
- Hour summary, shortage report and free shifts are computed on every read,
  never stored. Free shifts are derived from branch settings minus existing
  shift records (no row without an employee) and visible to seniors/company
  admins only.
- Approving a day-off or filing sick leave deletes the employee's affected
  shifts from today onward; the freed interval is computed as a free shift.
  Free shifts cannot be edited/deleted directly; past shifts cannot be changed.
- Every data-changing action runs in one `sqlx` transaction; the audit entry is
  written in the same transaction. Audit entries are immutable (DB-enforced
  against UPDATE/DELETE), reference the acting user/company/branch, and survive
  logical deletions. Display name/surname/role are read from the saved user
  record, not duplicated in history. Operational entities (`company`, `branch`,
  `users`) use deletion flags, not physical deletion.
- Optimistic concurrency via conditional update (schedule version or request
  status) and affected-rows check; on mismatch show "Grafiks ir mainīts,
  atsvaidziniet skatu" / "Pieteikums jau ir izskatīts" and save nothing.
- UI text/messages are Latvian (e.g. `Nepareizs e-pasts vai parole`); dates
  `DD.MM.YYYY` (`DD.MM.GGGG` in the thesis), times `HH:MM`; shift times are
  Latvia-local, system event times UTC.
- Never store a sickness reason/diagnosis. Vacation request reasons are stored
  and visible only to senior/company admins. Never put passwords, link codes,
  vacation or sickness reasons in the audit log or e-mail; rejection e-mail
  includes only the senior's rejection reason.
- Validate everything server-side mirroring `documentation.tex` requirements.
  SMTP e-mail is sent only after the DB commit, best-effort, failure logged,
  and must not block or roll back the action.
- Planned schema uses SQLite `STRICT` tables with `CHECK`/`UNIQUE`/composite-FK
  constraints from `documentation.tex` §3.3–§3.4, and versioned migrations.

## Architecture & Data Flow

One module: `github.com/moonlags/ikeaScheduler` (capital `S` — imports must
match exactly). One-way dependencies:

```text
cmd/scheduler ──► internal/config
              ──► internal/store ◄── internal/web
```

Startup: `main` → `config.Load` → `store.Open` (connect + `goose.Up` on
embedded migrations) → `store.EnsureAdmin` → `web.New` (parse templates,
build routes) → `Server.Run`.

Request: chi global middleware (`RequestID` → `httprate` 64 req/2 min per IP →
`Logger` → `Recoverer` → `http.NewCrossOriginProtection` → `withUser`) →
route group guard (`requireUser`, `requireAdmin`) → handler method on
`*web.Server` → `store` method (`sqlx` `Get`/`Select`/`Exec`) → SQLite.

Auth: cookie `sid` holds a raw random token; `sessions.token` stores its
SHA-256 and `expires_at` as Unix seconds. `withUser` resolves the cookie into
`*store.User` under a private context key; handlers read it via
`userFrom(r.Context())`. Missing/invalid session means anonymous, not an
error.

Rendering: `loadTemplates` parses every page as `layout.html` + all fragments
+ the page; pages are keyed by basename (`login.html`) and define
`{{define "content"}}`. `renderPage` executes `layout.html`; `render` executes
a named fragment for HTMX. Both set `Vary: HX-Request`.

## Key Directories

| Path | Purpose |
|---|---|
| `cmd/scheduler/` | `main.go`; wiring only |
| `internal/config/` | env loading (`Config`, `Load`, `getenv`) |
| `internal/store/` | connection, goose runner, models, all SQL |
| `internal/store/migrations/` | embedded goose SQL (`000NN_description.sql`) |
| `internal/web/` | router, middleware, handlers, auth, session, rendering |
| `internal/web/templates/pages/` | one file per full page, `content` block |
| `internal/web/templates/fragments/` | HTMX partials, named after the file |
| `internal/web/static/` | `bulma.min.css`, `htmx.min.js` (embedded) |
| `docs/pdf/` | Latvian thesis LaTeX source (`documentation.tex`) and PDF |
| `docs/diagrams/` | drawio sources (UML, use case, ER, table schema) |
| `docs/media/` | rendered diagram PNGs |
| `docs/presentation/` | presentation sources |
| `docs/requirements/` | assignment and style requirements |

## Development Commands

Go is installed as `go` (`~/.local/bin/go`); `gofmt` may not be on `PATH`.

```bash
go fmt ./...               # prints changed files; no output means formatted
go build ./...
go vet ./...
go test ./...
go run ./cmd/scheduler
```

Smoke test against a throwaway database:

```bash
DB_URI=/tmp/dev.db PORT=3999 ADMIN_EMAIL=root ADMIN_PASSWORD=root \
  go run ./cmd/scheduler
```

Env: `DB_URI` required (SQLite file path); `PORT` default `3000`,
`ADMIN_EMAIL`/`ADMIN_PASSWORD` default `root`. `.env` is loaded from the
working directory only, and does not override exported variables.

Diagram rendering (not wired into any script):

```bash
mkdir -p /tmp/diagrams
xvfb-run -a drawio --no-sandbox --export --format png \
  --output /tmp/diagrams/er.png docs/diagrams/er_diagramm.drawio
xmllint --noout docs/diagrams/er_diagramm.drawio
```

## Code Conventions & Common Patterns

**Handlers.** Methods on `*web.Server`, unexported, named
`handle<Resource><Page|Action>`; page handlers end in `Page`.

```go
func (s *Server) handleEmployeesPage(w http.ResponseWriter, r *http.Request) {
	employees, err := s.store.Employees()
	if err != nil {
		log.Println("handleEmployeesPage:", err)
		http.Error(w, "internal error", http.StatusInternalServerError)
		return
	}
	s.renderPage(w, "employees.html", employees)
}
```

Add a route and its handler together in `internal/web/server.go`; orphaned
handlers/templates already exist (`internal/web/employee.go`,
`employees.html`) and are intentionally unrouted. Return a fragment
(`s.render`) for HTMX requests, a full page (`s.renderPage`) otherwise.

**Errors.** Log once with the handler name, then emit a generic user message.
Form validation errors: 422 with a specific message; bad credentials: 401.
Store writes wrap `fmt.Errorf("<action>: %w", err)`; store reads return the
raw error, and callers use `errors.Is(err, sql.ErrNoRows)`.

**Store.** All SQL lives in `internal/store`; handlers only deal with HTTP.
One query per method; reuse model structs with `db:"snake_case"` tags. Naming:
`Employees()`, `EmployeeByID()`, `InsertEmployee()`, `DeleteEmployee()`,
`SaveSession()`, `EnsureAdmin()`, `PurgeExpiredSessions()`.

**Redirects.** Always through `redirect(w, r, path)`: it sets `HX-Redirect`
for HTMX and otherwise issues 303.

**Templates.** Pages live in `templates/pages/*.html` with
`{{define "content"}}`; fragments in `templates/fragments/*.html` with a
name equal to the file (`employee_row.html`). Use Bulma classes and HTMX
attributes (`hx-post`, `hx-target`, `hx-swap`) in markup.

**Database.**
- Driver `modernc.org/sqlite` (pure Go, no cgo); DSN appends
  `_pragma=foreign_keys(1)&_pragma=busy_timeout(5000)`.
- Never edit an applied migration; add `000NN_description.sql` with
  `-- +goose Up` / `-- +goose Down`. They are embedded and applied on open.
- IDs are ULIDs (`ulid.Make().String()`) unless a table says otherwise;
  timestamps are Unix ints (`expires_at`) or `datetime('now')` text
  (`created_at`).
- Use `?` placeholders, uppercase SQL keywords, and `sqlx` scanning; no ORM.

**Security.** bcrypt for passwords; cookies `HttpOnly` + `SameSite=Lax`,
`Secure` only on HTTPS (so local HTTP works); server-side validation mirrors
`docs/pdf/documentation.tex` requirements `1.2.x.y`. Cross-origin protection is
`http.NewCrossOriginProtection` — there are no per-form CSRF tokens yet
(thesis §1.3.5 requires CSRF protection on state-changing forms).

## Important Files

| Path | Notes |
|---|---|
| `cmd/scheduler/main.go` | startup chain; `log.Fatalf("step: %v", err)` |
| `internal/config/config.go` | four env vars; `DB_URI` is the only required one |
| `internal/store/store.go` | `Open`, pragmas, embedded goose `Up` |
| `docs/pdf/documentation.tex` | product scope, requirements, planned schema (source of truth) |
| `internal/store/migrations/00001_init.sql` | `users`, `sessions`, `organizations`, `roles` (seeded 1–3); predates planned schema |
| `internal/store/user.go` | `User`, bcrypt hashing, `EnsureAdmin` upsert |
| `internal/store/session.go` | save/delete/purge; token is a SHA-256 BLOB |
| `internal/store/employee.go` | employee CRUD against an unmigrated `employees` table; unrouted |
| `internal/web/server.go` | route table and middleware order |
| `internal/web/auth.go` | login/logout, `withUser`, `requireUser`, `requireAdmin` |
| `internal/web/session.go` | cookie `sid`, 30-day TTL, Secure detection |
| `internal/web/render.go` | `//go:embed templates static`, page/fragment rendering |
| `internal/web/handlers.go` | index/dashboard, HTMX-aware `redirect` |
| `internal/store/store_test.go` | only test file; `newTestStore` pattern |

Known traps:

- `employees` is queried by `internal/store/employee.go` but no migration
  creates the table. Add the migration before routing those handlers.
- Current migration `00001_init.sql` uses `organizations`, `users.is_admin`
  and role names that differ from the planned schema (companies, branches,
  role subtables, workloads, deletion flags). Align migrations with
  `documentation.tex` §3.3/§4.1 when implementing features; never edit an
  applied migration.
- `EnsureAdmin` re-hashes and overwrites the admin password on every
  startup, so DB-side password changes are lost. Thesis `1.2.1.13` requires
  restarts not to reset a changed admin password.
- `users.is_admin` predates the four-role model; replace it with the role
  subtables (`employees`, `senior_employees`, `company_admins`) when the first
  non-admin feature lands.
- `internal/schedule` does not exist; all scheduling rules are still to be
  implemented.

## Runtime/Tooling Preferences

- Go 1.27.1 (`go.mod`), single module, no `go.work`, no `toolchain` pin.
- Direct deps: chi v5, httprate, sqlx, godotenv, oklog/ulid v2, goose v3,
  `golang.org/x/crypto` (bcrypt), `modernc.org/sqlite`.
- No Makefile, Dockerfile, CI workflow, linter config or `.editorconfig`.
  `go fmt ./...`, `go build ./...`, `go vet ./...` and `go test ./...` are the
  whole toolchain; run them manually.
- Embedded assets mean a rebuild is required after changing templates,
  static files or migrations; no asset mounts or external migration step.

## Testing & QA

Standard library `testing` only; no mocks, fixtures or test scripts. Tests
sit in the same package as the code (they may touch unexported fields).

Existing coverage: `internal/store/store_test.go` tests admin upsert/password
update and session save/lookup/delete. `internal/web`, `internal/config`,
`cmd/scheduler`, employee CRUD, `PurgeExpiredSessions` and schema integrity
are untested.

Pattern for DB tests — isolated temp-file DB, migrate on open, close in
cleanup:

```go
func newTestStore(t *testing.T) *Store {
	t.Helper()
	st, err := Open(filepath.Join(t.TempDir(), "test.db"))
	if err != nil {
		t.Fatalf("open store: %v", err)
	}
	t.Cleanup(func() { st.Close() })
	return st
}
```

Commands:

```bash
go test ./...
go test ./internal/store        # one package
```
