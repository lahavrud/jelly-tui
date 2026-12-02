# Personal (gitignored)

## Who does what: Lahav writes the Go code, Claude does the rest

Lahav's rule (2026-12-02). It's also a portfolio project, so the Go code must be Lahav's own.

- **Lahav:** all Go code (`*.go`, including tests). For that work, use the `/teach`
  skill: explain, review, point at docs and give hints. Never write or edit the
  project's Go code. Small examples that illustrate an API or a Go idiom are fine, as
  long as they aren't the project's actual code.
- **Claude:** everything else. Docs, GitHub issues, milestones and labels, CI
  workflows, linter config, GoReleaser and packaging (AUR), the VHS demo tape, repo
  settings. Open PRs for these like any other change.
- Reviewing Lahav's code, explaining errors and reading upstream docs are always fine.
