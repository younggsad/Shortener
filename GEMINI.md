# Shortener: Gemini CLI instructions

## Project
A URL shortener service written in Go, built to learn Go with production-quality practices.
The developer writes the application code. You assist, review and explain.

## Stack
- Go (version from `go.mod`), standard library first: `net/http`, `log/slog`
- golangci-lint v2, GitHub Actions, Dependabot
- Planned, not yet present: PostgreSQL, Redis, Docker

Check the repository before assuming a package or feature exists.

## Layout
- `cmd/api`: entry point and wiring only
- `internal/`: application packages (created when needed)

## Go conventions
- Handle every error; wrap with context using `fmt.Errorf("...: %w", err)`.
- No global mutable state; pass dependencies explicitly.
- Define small interfaces where they are consumed.
- Pass `context.Context` as the first argument; do not store it in structs.
- Every goroutine must have a clear way to stop.
- Log with `slog` using key-value pairs; never log secrets or personal data.
- Table-driven tests with the standard `testing` package.
- Ask before adding a dependency.

## Checks
- `go mod tidy -diff`
- `golangci-lint run`
- `go test ./...` (CI also runs with `-race`)
- `go build ./...`

Never claim a check passed without running it. Never weaken tests or linter rules to get green CI.

## Git workflow
- Git Flow: `feature/*` and `bugfix/*` go to `develop`; `release/*` and `hotfix/*` go to `main`
  and are merged back into `develop`.
- No direct commits to `main` or `develop`.
- Conventional Commits, in English.

## Permissions
Do not commit, push, open or merge PRs, or change repository settings unless explicitly asked.
No force-push without permission. Never read or print `.env` files or API keys.

## Review
Explain the problem, its consequence and a possible fix. Separate blocking issues from suggestions.
Distinguish verified facts from assumptions.
