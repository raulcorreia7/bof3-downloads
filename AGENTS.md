# Agent guide

## Repo scope, ownership, and entry points

- `bof3-downloads` is the public downloads and links hub for BOF3 projects. Product
  repositories own binaries, release artifacts, and release notes; older binary releases
  here are historical.
- Read [README.md](README.md) and [CONTRIBUTING.md](CONTRIBUTING.md) before changing a
  link or release reference. Keep the README as the single home for current download
  links.
- Structural entry points: `README.md` for current links, `CONTRIBUTING.md` for
  contribution rules, and `CHANGELOG.md` for historical changes.
- Related public repositories: [bof3-enhanced](https://github.com/raulcorreia7/bof3-enhanced),
  [bof3-classic](https://github.com/raulcorreia7/bof3-classic),
  [bof3-player](https://github.com/raulcorreia7/bof3-player),
  [bof3-tools](https://github.com/raulcorreia7/bof3-tools),
  [bof3-mods](https://github.com/raulcorreia7/bof3-mods), and
  [bof3-previews](https://github.com/raulcorreia7/bof3-previews).
- This repository is links-only: it has no build, no lockfile, and no generated site.
  Check changed links and Markdown before opening a pull request.

## Engineering and craft rules

- Fix broken or stale links at their source instead of adding redirects, duplicate
  notes, or compatibility pages; leave zero debt, slop, or duplication in touched areas.
- Keep docs and data boundaries explicit: release links belong in `README.md`,
  historical changes in `CHANGELOG.md`, and contribution rules in `CONTRIBUTING.md`.
  Keep each page single-responsibility and data-driven with privacy-safe links.
- Prefer shallow interfaces over deep implementations in any helper or check. Keep
  functions cohesive and small, target CCN `<= 15`, and never exceed 25.
- Ablate aggressively: delete dead files, redundant scripts or wrappers, duplicate link
  lists, and low-value or tautological checks. Keep docs lean and every link purposeful.
- Prefer native tools (`rg`, `fd`, `ast-grep`, `lychee`, `git`) over custom wrappers. Do
  not add standalone scripts when `lychee` and Markdown review cover the gate.
- Prefer explicit CLI flags and Make variables over new environment variables when
  adding configuration.
- Keep prose present tense with sentence-case headings, one fact per home, and no
  changelog or last-updated sections inside guides.

## Previewing changes and PR previews

- Visual proof and preview links point to the shared
  [bof3-previews](https://github.com/raulcorreia7/bof3-previews) workbench, never
  `bof3-status`.
- Preview metadata lives in `public/previews/site.json` and
  `public/previews/catalog.json` (`schema: 1`, `share.summary`, `share.og`, and
  declarative `repro` steps), with media under `public/previews/`; adding a preview is
  pure data with zero code edits to the workbench.
- In `bof3-previews`, run `make preview` for the local gallery and
  `make preview-pr PR=<N>` to inspect a pull request bundle. Link the live track and
  reproduction steps instead of copying preview media here.
- Preview MP4s are 6-12 second full-arc clips at `>= 1280x720`: Before lead-in, During
  effect and impact, then After with reaction and settle, `<= 8 MB`, `+faststart`
  H.264/AAC with real `--audio-out` audio.
- Keep retail game data, local paths, and private repository or runner names out of
  pages and previews.

## Worktrees, gates, privacy, and commits

- Work in a topic branch and worktree outside `/tmp` (`git worktree add
  ../bof3-downloads-<topic> -b <topic>`), set `core.fsmonitor=false`, and never edit
  shared `main` or `enhanced` checkouts as a workspace.
- Shift left with the narrowest local gate: review changed links and run
  `lychee --no-progress README.md CONTRIBUTING.md AGENTS.md` when `lychee` is installed;
  keep CI and `CONTRIBUTING.md` aligned with this links-only check.
- Group related edits into one consolidated pull request. Route visual, UI, and
  adversarial QA through Astra.
- Public privacy boundary: never commit or name game data, retail assets, local
  filesystem paths, home directories, retail disc paths, or private repositories and
  runner names.
- Author commits naturally as the repository owner. Use no AI co-author trailers, no em
  or en dashes, and no spaced double-hyphen separators. Never amend, force-push, or
  rewrite history.
