# Hermes default agent customization

This repository contains the default Hermes profile's `SOUL.md` instructions at `agent/SOUL.md`.

## Install on a Hermes VPS

Copy `agent/SOUL.md` into the default Hermes home on the VPS (usually `~/.hermes/SOUL.md`, or `$HERMES_HOME/SOUL.md` if a custom home is configured). Keep VPS-specific provider/model settings and credentials local to that machine.

This repository intentionally excludes `.env`, `config.yaml`, auth data, sessions, databases, logs, backups, skills, plugins, and memory files.
