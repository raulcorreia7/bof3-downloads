# Agent guide

This is the downloads and links hub for BOF3 projects. Product repositories own binaries and
release notes; older binary releases here are historical. Work in your own branch and worktree;
never edit a shared `main` or `enhanced` checkout as a workspace.

## Rules

- Keep links on the hub pointing to product repositories and current releases; do not duplicate
  release notes or binaries here.
- Keep docs/data boundaries explicit: release links belong in `README.md`, historical changes
  in `CHANGELOG.md`, and no generated build output or game data is committed.
- Retail game fixes belong in `bof3-decomp` `main` via pull request first, then sync through
  `bof3-decomp` `enhanced` into the ports.
- Follow [CONTRIBUTING.md](CONTRIBUTING.md) for content and check rules.
