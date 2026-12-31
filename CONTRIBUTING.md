# Contributing to Downloads

This repository is the downloads and links hub. Product repositories own their binaries,
release notes, and assets; older releases here are historical downloads.

## Workspace and branches

- Work in your own topic branch and Git worktree, not in a shared checkout of `main` or
  `enhanced`:

  ```sh
  git worktree add ../bof3-downloads-<topic> -b <topic>
  ```

- Update the product links and compatibility notes without duplicating release notes or assets.
- Use simple domain-facing names and concise instructions; keep the page structure clear.
- Retail game fixes belong in `bof3-decomp` `main` via pull request first, then sync through
  `bof3-decomp` `enhanced` into the ports.

## Engineering rules

- Keep content and data boundaries explicit; one section owns one purpose.
- Prefer small reusable tables/blocks over repeated prose; remove stale or duplicate links.
- Validate links, formatting, and historical notes before reporting done; never commit game
  data, binaries, local paths, or build output.

## Checks

This is a links-only repository with no build, no lockfile, and no files outside the clone. Review
changed links and keep prose in present tense before merge. When `lychee` is installed, run
`lychee --no-progress README.md CONTRIBUTING.md AGENTS.md`.
