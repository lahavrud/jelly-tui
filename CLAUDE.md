# jelly-tui

A Go TUI for Jellyfin movies and TV: stream through mpv, download for offline viewing.
Plan and roadmap: [README.md](README.md) and the GitHub milestones.

## Stack

- Go. TUI: Bubble Tea + Bubbles + Lip Gloss.
- Player: mpv, started as a child process and driven over its JSON IPC socket
  (`--input-ipc-server`).
- Local state: SQLite via `modernc.org/sqlite` (pure Go, so the binary stays CGO-free).
  Don't add dependencies that need CGO.
- Check library docs for the version pinned in `go.mod` (`go doc`, pkg.go.dev), not
  memory: Bubble Tea's API has changed between major versions.

## Jellyfin API

- Source of truth: a Jellyfin server's own OpenAPI spec
  (`<server>/api-docs/openapi.json`, Swagger UI at `/api-docs/swagger/`). Target
  Jellyfin 12.x. Many blog posts and older clients describe 10.x endpoints.
- Tests never need a real server: use `httptest` fakes that return recorded responses.

## Checks before every commit

- `gofmt -l .` prints nothing
- `go vet ./...` and `go test -race ./...` pass
- `golangci-lint run` passes (once the config exists)

## Conventions

- Conventional Commits: `feat(download): ...`, `fix(player): ...`, `docs: ...`,
  `ci: ...`. The changelog is generated from them.
- Branches: `<type>/<short-kebab>`. Everything lands on `main` through a PR with green
  CI.
- One issue per PR where possible; reference it (`Closes #12`).

## Privacy

- Never commit real server URLs, usernames or access tokens, in code, tests, fixtures
  or docs. Use `https://jellyfin.example.com` and fake IDs. Scrub recorded API
  responses before adding them as fixtures.
- The access token is stored in its own file with `0600` permissions in the user's
  config dir, never in the main config file.
