# Target: Claude Code on the web

Anthropic-hosted cloud environments. This target uses only the settings a
**personal** environment offers on every plan, so no Team or Enterprise feature
is involved.

| Setting | Value |
|---|---|
| Image | Ubuntu 24.04 on x86_64. Fixed; no custom image. |
| Setup script | Runs as root before Claude Code starts, and is cached when it finishes in about five minutes. |
| Network access | **Full**, so data fetches and image pulls reach any domain. |

The setup script for this target will be **emitted** from this repo's `cloud`
candy by charly's shell emitter. It is never written by hand. Its only
knowledge is the charly package repository and the package name; apt resolves
every other tool as a dependency of that package.

Until then, `check-claude-web` (repo root `charly.yml`) proves the install path
locally on Ubuntu 24.04.5 LTS: the published charly from the charly-ubuntu apt
repository, installed as root.
