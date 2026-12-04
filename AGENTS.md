# AGENTS.md — cloud-charly

This repo puts **charly, and every tool it needs, into cloud environments**. It
is the first member of the `cloud-` repo class (umbrella `AGENTS.md`, "Repo
classes and naming"): a cloud-environment target family. The first target is
**Claude Code on the web**, Anthropic's hosted cloud environments, using only
what every individual plan has: a personal environment's setup script and
network setting (Network = Full).

Canonical files:

- `charly.yml` — `ubuntu-noble-vm` (`kind: vm`: the target's OS, Ubuntu 24.04.5 LTS
  x86_64, on a dated noble cloud image sized to the cloud session's ceilings) and
  `check-claude-web`, the disposable bed that proves charly installs there as
  root from the charly package repo.
- `target/<name>/` — one directory per cloud target. `target/claude-web/README.md`
  holds the operator settings for Claude Code on the web.
- `.github/workflows/tag-on-merge.yml` — the CalVer tag at every merge commit.
- `README.md` — user overview only; never agent guidance.

**Not here yet, on purpose.** These come with their producers:
- the generic `cloud` candy, which installs the `charly-cloud` package with every
  tool as a package dependency (DESIGN D-CANDY-6; opencharly/opencharly#1401);
- each target's setup script, emitted by charly's shell emitter and never
  hand-written.

The plan and its coordination record are on opencharly/opencharly#1390.

## Load these skills first (C0)

- `/charly-check:check` — the bed (`disposable: true`, `charly check run`).
- `/charly-vm:vm` — the `kind: vm` entity (`ubuntu-noble-vm`).
- `/charly-distros:ubuntu` — the Ubuntu guest's apt behaviour.
- `/charly-tools:charly` — the charly package repos and the packaging metadata.

## Build / validate / test

- `charly box validate` at the repo root is the structural check.
- `charly check run check-claude-web` is the R10 bed. Run it with a worktree-local
  `bin/charly` (C10). It boots the disposable VM, asserts charly is absent,
  installs the published package as root, and asserts version, doctor and
  network reachability.
- The merge gate is the **org-wide** `charly/pr-validator` (required check
  `validate / validate`, defined in `opencharly/.github`).

## Adding a cloud target

Add one target candy, one `target/<name>/` directory and one bed. The generic
`cloud` candy never changes per cloud.
