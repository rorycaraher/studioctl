# studioctl

A Go CLI for one solo music producer's files on one computer: backing up
Directories, listing and converting Demos, finding Peaks, and tidying DAW
Projects.

## Every task

- Tools are pinned with [mise](mise.toml), not a package manager
  (`mise install`). `mise run check` (gofmt, vet, golangci-lint, tests) must
  pass before committing.
- Use the vocabulary in [CONTEXT.md](CONTEXT.md) in code, docs and commit
  messages, and avoid the terms it lists under _Avoid_.
- Any command that changes the user's files prefers "leave it and report"
  over deleting or overwriting.
- Git: you may create a branch, commit, push it and open a PR. Never commit or
  push to `main`, merge a PR, or create or push a `v*` tag. Read
  [docs/agents/git.md](docs/agents/git.md) before any git write.

## Read when relevant

| Before you… | Read |
|---|---|
| change or add an `internal/` package, or file-changing behaviour | [docs/agents/architecture.md](docs/agents/architecture.md) |
| change or add a command, flag, output or completion | [docs/agents/cli.md](docs/agents/cli.md) |
| write or change tests | [docs/agents/testing.md](docs/agents/testing.md) |
| touch lint config, hooks, workflows or releases | [docs/agents/tooling.md](docs/agents/tooling.md) |
| commit, push or open a PR | [docs/agents/git.md](docs/agents/git.md) |
| change config, Directories or Remotes | [ADR 0004](docs/adr/0004-named-directories-with-remotes.md) |
| add anything multi-artist, a registry or a track catalog | [ADR 0001](docs/adr/0001-single-workspace-mvp.md) (removed on purpose) |
| add DAW support or a DAW-specific command | [ADR 0005](docs/adr/0005-detect-the-daw-from-project-layout.md) |
| link Demos to Versions | [ADR 0003](docs/adr/0003-demos-link-to-versions-by-filename.md) (parked) |
| propose a new feature | [IDEAS.md](IDEAS.md) (deliberately deferred) |

User-facing docs (install, configure, usage) are in [README.md](README.md).
