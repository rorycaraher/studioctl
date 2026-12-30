# Testing

- `mise run test` runs everything; `mise run check` adds format, vet and
  lint.
- Test each `internal/` package on its own against fixture data. See
  `internal/*/*_test.go` for the pattern.
- Core logic must be testable without `rclone` or `ffmpeg` installed. Inject
  machine lookups, as `configcheck.Env` does.
- A test that needs a real binary must skip when it's missing, as
  `requireFfmpeg` does in `internal/demos/demos_test.go`. A pass on a machine
  without `ffmpeg` therefore doesn't cover conversion.
