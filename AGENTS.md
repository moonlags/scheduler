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

Product scope lives in `docs/documentation.md` (requirements IDs `§1.2.x` are
stable; cite them in reviews/tests). Key rules that constrain future code:

- Roles, hierarchy `Darbinieks < Vecākais darbinieks < Uzņēmuma administrators
  < Sistēmas administrators`; a higher role may do the lower role's actions
  within its own scope. Enforce server-side per request, never in templates.
- Invite-only registration, single-use link, 7 days, role + company/branch
  baked into the link. No public sign-up.
- Scheduling: month norm = working days × 8 h × workload (0..1); one continuous
  shift per employee per day; shift inside branch hours and ≤ max length; min
  rest between shifts; planned hours may exceed norm only with a manual-edit
  warning; approved day-offs and sick leave are never scheduled; prefer
  employees with fewer planned hours.
- Hour summary and shortage report are computed on every read, never stored.
- Approving a day-off or filing sick leave clears the employee from affected
  future shifts, keeping date/time as a free shift. Free shifts are visible to
  seniors/admins only.
- Every multi-table write runs in one `sqlx` transaction; the audit entry is
  written in the same transaction as the action.
- Optimistic concurrency via a schedule `version`; on mismatch fail with
  "changed since opened" and do not save.
- UI text/messages are Latvian (e.g. `Nepareizs e-pasts vai parole`); dates
  `DD.MM.YYYY`, times `HH:MM`; shift times are Latvia-local, system event
  times UTC; shifts never cross midnight.
- Never store day-off/sick-leave reasons in the audit log or e-mail. Audit
  entries snapshot display names/roles and are immutable; they intentionally
  have no FK integrity so history survives deletions. Operational data
  cascades; history does not.
- Validate everything server-side; SMTP e-mail is best-effort and must not
  block or roll back the action.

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
| `docs/` | Latvian thesis, requirements, diagrams, presentation |
| `docs/diagrams/` | drawio sources (UML, use case, ER) |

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

**Security.** bcrypt for passwords; cookies `HttpOnly` + `SameSite=Lax`, and
`Secure` only on HTTPS (so local HTTP works); server-side validation mirrors
`docs/documentation.md` §1.2. Cross-origin protection is
`http.NewCrossOriginProtection` — there are no per-form CSRF tokens yet.

## Important Files

| Path | Notes |
|---|---|
| `cmd/scheduler/main.go` | startup chain; `log.Fatalf("step: %v", err)` |
| `internal/config/config.go` | four env vars; `DB_URI` is the only required one |
| `internal/store/store.go` | `Open`, pragmas, embedded goose `Up` |
| `internal/store/migrations/00001_init.sql` | `users`, `sessions`, `organizations`, `roles` (seeded 1–3) |
| `internal/store/user.go` | `User`, bcrypt hashing, `EnsureAdmin` upsert |
| `internal/store/session.go` | save/delete/purge; token is a SHA-256 BLOB |
| `internal/store/employee.go` | employee CRUD; **the `employees` table is not in any migration yet** |
| `internal/web/server.go` | route table and middleware order |
| `internal/web/auth.go` | login/logout, `withUser`, `requireUser`, `requireAdmin` |
| `internal/web/session.go` | cookie `sid`, 30-day TTL, Secure detection |
| `internal/web/render.go` | `//go:embed templates static`, page/fragment rendering |
| `internal/web/handlers.go` | index/dashboard, HTMX-aware `redirect` |
| `internal/store/store_test.go` | only test file; `newTestStore` pattern |

Known traps:

- `employees` is queried by `internal/store/employee.go` but no migration
  creates the table. Add the migration before routing those handlers.
- `EnsureAdmin` re-hashes and overwrites the admin password on every
  startup, so DB-side password changes are lost.
- `users.is_admin` predates the four-role model; move to
  `roles`/`organizations`/branch memberships when the first non-admin feature
  lands.
- `internal/schedule` does not exist; all scheduling rules are still to be
  implemented.
- README still points at a nonexistent `docs/explaining.txt`.

## Runtime/Tooling Preferences

- Go 1.27.1 (`go.mod`), single module, no `go.work`, no `toolchain` pin.
- Direct deps: chi v5, httprate, sqlx, godotenv, oklog/ulid v2, goose v3,
  `golang.org/x/crypto` (bcrypt), `modernc.org/sqlite`.
- No Makefile, Dockerfile, CI workflow, linter config or `.editorconfig`.
  `go fmt ./...`, `go build ./...`, `go vet ./...` and `go test ./...` are the
  whole toolchain; run them manually.
- Embedded assets mean a rebuild is required after changing templates,
  static files or migrations; no asset mounts or external migration step.
- Docs conversion tooling (when refreshing thesis sources): `pandoc` for
  `.docx`, `pdftotext -enc UTF-8 -layout` for `.pdf` (UTF-8 is required for
  Latvian diacritics); keep converted Markdown next to its source under
  `docs/`.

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

For HTTP tests, build the router with `web.New(store)` and use the exposed
`Server.Handler()`; no test HTTP helpers exist yet. Once scheduling rules
land (`docs/documentation.md` §1.2), add table-driven tests for them. There is
no coverage threshold; add tests for behavior that can plausibly break, not
for wiring.
