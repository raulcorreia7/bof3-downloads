# Agent guide

This is the downloads and links hub for BOF3 projects. Product repositories own binaries and release
notes; older binary releases here are historical. Work in a topic branch and worktree outside `/tmp`
(never edit a shared `main` or `enhanced` checkout, never put worktrees or build directories under
`/tmp`, and set `core.fsmonitor=false` per worktree).

## Rules

- Keep links pointing to product repositories and current releases; do not duplicate release notes
  or binaries here.
- Keep docs and data boundaries explicit: release links belong in `README.md`, historical changes in
  `CHANGELOG.md`, and visual previews in
  [bof3-previews](https://github.com/raulcorreia7/bof3-previews) (never here or in `bof3-status`).
- Retail game fixes go to [bof3-decomp](https://github.com/raulcorreia7/bof3-decomp) `main` by pull
  request first, then sync through `enhanced` into the ports.
- **Strict privacy boundary:** This repository is public. Never commit game data, retail assets,
  local paths, generated build output, or private repository references.
- **Zero sprawl (Boy Scout rule):** Avoid adding wrapper scripts or extra helper files, and remove
  dead or redundant files when touching an area.
- **Prose and commit hygiene:** Omit AI co-author trailers, em dashes, en dashes, and spaced double
  hyphens; use sentence-case headings, present tense, and one fact per home. Follow
  [CONTRIBUTING.md](CONTRIBUTING.md).
- **Checks:** This repository is links-only with no build or lockfile. Review changed links and
  run `lychee --no-progress README.md CONTRIBUTING.md AGENTS.md` when the tool is installed.
