# Architecture

`cmd/studioctl/` does only argument handling, orchestration and output
formatting (see [cli.md](cli.md)). All logic lives in `internal/`, one
package per concern. Each package's doc comment says what it does; this file
records the rules and constraints that are easy to break.

## Principles

- **Structural detection over exclude-lists.** Recognise things by a glob or
  a required file's presence, not by a maintained list of names to skip. The
  one allowed name list is each DAW detector's own `generated` folders (for
  Ableton, `Backup/` and `Ableton Project Info/`).
- **Conservative with files.** Prefer "leave it and report" over
  "delete/overwrite" in any new mutating command. The existing guarantees:
  - `backup` uses `rclone copy`, never `sync`, so a local mistake can't
    destroy the remote copy too.
  - `find-orphans --quarantine` moves, never deletes, and skips anything not
    confidently orphaned.
  - `convert-demos` deletes a source only after verifying its replacement.
  - `collect` never overwrites the input `.als`.
- **Small config surface.** One file of named Directories, each a path and
  its Remotes, with `projects` and `demos` the only reserved names. Don't add
  kinds, roles or registries without revisiting
  [ADR 0004](../adr/0004-named-directories-with-remotes.md) and
  [ADR 0001](../adr/0001-single-workspace-mvp.md).

`rclone` (`backup`, `demos --remote`) and `ffmpeg` (`convert-demos`) are
runtime binaries on `PATH`, not Go dependencies.

## Packages

### `config`

Loads `~/.config/studioctl/config.toml`; see
[examples/config.toml](../../examples/config.toml). Use the constants
`config.Projects` and `config.Demos` for the reserved names. `Names()` keeps
file order; a leading `~/` in a path is expanded.

### `configcheck`

Backs `config check`. Returns a list of `ok`/`warn`/`FAIL` results rather
than stopping at the first problem.

- Flags unknown keys at both levels (typos), missing paths, Remotes without
  a `name:` prefix or not in `rclone listremotes`, and missing binaries.
- Fails on a Remote shared by two Directories.
- Warns on nested Remotes or paths, a missing `projects`/`demos`, and a
  non-reserved Directory with no Remotes.
- Machine lookups go through the injectable `Env`.

### `discovery`

Finds Projects and detects their DAW. Every package that needs to know what
a Project is depends on this one; adding a DAW starts with a new entry in
`detectors`.

- `LoadProject` reads one folder.
- `DiscoverProjects` finds Projects at any depth, never descending into a
  Project, a hidden folder or a DAW's generated folders.
- `DetectDAW` takes the first Project's DAW: every Project in the Projects
  directory is assumed to share one.
- `VersionDAW` judges a single Version file by extension.

### `backup`

`BuildJobs` makes one `Job` per Directory per Remote. A Directory with no
Remotes is skipped, or an error if named explicitly. `ListRemote` is the
read-only listing (`rclone lsf`) behind `demos --remote`.

### `samples`

Orphan detection. `als.go` streams the gzipped `.als` XML token by token;
don't replace it with a fixed-schema unmarshal, because Ableton's XML shape
drifts across Live versions. `Scan` classifies each file under `Samples/`:

- `Used`: exact relative-path match, reliable.
- `Uncertain`: filename-only match, never auto-touched.
- `Orphan`: no match at all.

`Quarantine` moves only `Orphan` files into `_unreferenced/`, preserving
their path under `Samples/`.

### `collect`

The largest and most delicate package: a port of Ableton's "Collect All and
Save", reverse-engineered from real before/after `.als` diffs. Read its
package doc comment first for exactly what is and isn't collected.

- It patches the decompressed XML line by line, in place: `scanFileRefs`
  records `(line, value)` locations, `analyze` decides what to copy and
  rewrite, `applyCollect` patches only those lines and re-gzips. Don't switch
  to a full XML round-trip, which would reformat and reorder unrelated parts.
- Output is always a new numbered file (`Song.als` → `Song-01.als`).
- Pack content (`LivePackId` set) and Ableton's bundled content (path
  contains `.app/Contents/`) are always left alone.

### `demolist`

Finds Demos and their Location, by name only, never by content.

- `GroupPaths` groups relative paths into Demos: `.wav .aiff .aif .mp3` only,
  a `.wav`/`.mp3` pair is one Demo, `.asd` is ignored.
- `ListDemos` feeds it from a local walk; `Merge` combines any number of
  places.
- This package never shells out; remote listings come from
  `backup.ListRemote`.

### `demos`

Converts `aiff`/`wav` to 320k CBR mp3 via `ffmpeg`. `ConvertAndCleanup`
removes the original only after the output is verified to exist and be
non-empty; a failed conversion never triggers a delete.

### `peaks`

Pure Go, streaming, no `ffmpeg`.

- Supports WAV (PCM/float, incl. `WAVE_FORMAT_EXTENSIBLE`) and AIFF/AIFF-C
  (`NONE`, `twos`, `sowt`, `fl32`, `fl64`). The container is detected by
  magic bytes, and chunks may come in any order.
- Levels are the max across channels. Crossings within `Hold` (100ms) merge
  into one Peak, reported at its loudest sample.
- `Bar` treats BPM as quarter notes per minute, as Live does, so a 6/8 bar is
  three quarter notes.
