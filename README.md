# cloud-charly

[charly](https://github.com/opencharly/charly) and every tool it needs, in cloud
development environments.

The first target is **Claude Code on the web**. Its cloud sessions run Ubuntu 24.04
on x86_64 and start from a setup script you configure once, per environment. This
repo reproduces that environment locally, as an Ubuntu 24.04.5 LTS VM, and proves
that charly installs there from the charly package repository:

```sh
charly check run check-claude-web
```

See [`target/claude-web/README.md`](target/claude-web/README.md) for the
environment settings.
