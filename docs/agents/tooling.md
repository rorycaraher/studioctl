# Tooling, CI and releases

The config files are the source of truth: `mise.toml` (tool versions and
tasks), `.golangci.yml`, `.pre-commit-config.yaml`, `.github/workflows/`,
`.goreleaser.yaml`.

- `mise run hooks` installs the pre-commit and pre-push hooks, once per clone.
  `go test` runs on pre-push, not on commit.
- CI runs `mise run check` plus `gitleaks` on PRs and pushes to `main`.
- `actionlint` runs in its own workflow, only when `.github/**` changes, and
  as a pre-commit hook when a workflow file changes.
- Lint is golangci-lint v2 defaults, minus unchecked-`Close` errcheck noise
  (all errcheck in `_test.go`) and staticcheck's `QF1002`/`ST1005`.
- A `v*` tag push runs goreleaser and publishes a GitHub release with no
  review step, so tagging stays manual (see [git.md](git.md)). It uses the Go
  version from `go.mod`, not `mise.toml`, and injects `main.version` via
  ldflags.
