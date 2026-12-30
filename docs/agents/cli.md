# Command layer

Commands use [cobra](https://github.com/spf13/cobra). Each lives in its own
file in `cmd/studioctl/` as a `newXCmd()` constructor registered in
`newRootCmd()` (`root.go`). `demos` is in `demos_list.go`; `demos.go` is
`convert-demos`.

- Keep logic out of this layer; it belongs in `internal/`
  ([architecture.md](architecture.md)).
- Return errors from `RunE` rather than printing and exiting. `main.go`
  prints them as `studioctl: <err>` and exits 1.
- Add `--config` with `addConfigFlag`, and only to commands that read the
  config file. `find-orphans` and `collect` take explicit paths instead.
- Long flags are `--double-dash` only (pflag). Flags may appear before or
  after positional arguments.
- Give flags with a fixed value set a `RegisterFlagCompletionFunc`, and path
  arguments a `ValidArgsFunction`. Completion itself is cobra's built-in.
- Styles (lipgloss) live in `style.go`. Output must degrade to plain text
  when stdout isn't a terminal or `NO_COLOR` is set; keep piped output free
  of escape codes.
- `backup` runs every copy, carries on past failures, and prints a summary at
  the end.

## Commands that work on Projects

Name commands DAW-agnostically; there is no per-DAW command group
([ADR 0005](../adr/0005-detect-the-daw-from-project-layout.md)). Ask
`discovery` for the DAW (`LoadProject`/`VersionDAW` for an explicit path,
`DiscoverProjects` for the Projects directory), switch on `discovery.DAW`,
and return a "doesn't support … yet" error for a DAW with no implementation.
