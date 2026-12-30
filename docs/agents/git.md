# Git

## Allowed without asking

- Create and switch to a new working branch. Do this first when on `main`.
- `git add`, `commit` and `push` on any branch except `main`.
- Open a PR from any working branch into `main` with `gh pr create`, once the
  work is ready.

## Stays manual

- Committing or pushing to `main`, and merging into it. `main` is the source
  for releases. The `protect-main` GitHub ruleset requires a PR that is up to
  date with `main` and has a passing CI `check` job, with no bypass. If you
  rename that job in `ci.yml`, update the ruleset too, or no PR can merge.
- Creating, pushing or deleting tags. A `v*` tag publishes a release with no
  review step.
- Merge, rebase, reset, stash, file-restore, switching to an existing branch,
  and deleting branches.

## Commits and PRs

- `mise run check` must pass before committing. If it fails, fix the cause or
  stop and report; never bypass the hooks (`--no-verify`).
- Commit messages and PR titles are terse and lowercase with no type
  prefixes: `backup ableton user library`, not
  `feat: backup user library`.
- PR body: a short Summary and a Test plan.
