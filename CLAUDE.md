# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A declarative control plane — one compose manifest plus ops docs — for every long-running MCP service on the home-lab LAN host. Not an application repo: there is no build, lint, or test suite. "Correct" here means valid compose config and adherence to the fleet standards below.

Deploy model: this repo is the source of truth; it is deployed on the Linux host at `~/srv/ohmymcp`. Changes land by `git pull && docker compose up -d` on the host (only touched services restart). Nothing here runs on the local Windows machine — `env_file` paths are absolute host paths (`/home/ray/srv/...`), so the compose file only fully resolves on the host.

## Architecture

- `docker-compose.yml` — the entire fleet: gh-mcp, pve-mcp, watchtower, and vuln-db-server + vuln-db-server-mcp (one GHCR image, two entrypoints — API on 8001, MCP on 8002 — sharing one `/opt/vuln-db/data` bind mount; the reference implementation of the mount standard's co-write ownership rules). Project name is pinned (`name: ohmymcp`) so moving the directory doesn't fork compose identity. openobserve is gone from this compose (handed to the herdr-ccoe ops surface 2026-12-04; the fleet still points telemetry at it — see docs/openobserve.md).
- `services/<name>/env.template` — redacted template of each service's host-side `~/srv/<name>/.env`. The live files with real values exist only on the host.
- `docs/` — operational knowledge. `data-mount.md`: the fleet mount standard plus a table of migration debt. `openobserve.md`: telemetry wiring, query gotchas (microsecond timestamps, `type=traces|metrics` param, ingest vs root credentials), and Python/Rust init patterns with production-tested pitfalls.

Watchtower runs in pure label mode: any container bearing `com.centurylinklabs.watchtower.enable=true` is auto-updated, regardless of which compose file (or `docker run`) created it. Only label images pulled from a registry — locally built images have nothing for watchtower to pull.

## The three fleet standards (enforced on every compose change)

1. **Mounts** — `docs/data-mount.md` is authoritative: host data at `/opt/<name>/data` (owned `1000:0`, chmod 2775, setgid), container mount point `/data`, bind mounts only — no named volumes. Secrets stay at `~/srv/<name>/.env` (mode 600), never in the data dir, never committed here. Services with no persistent state (pve-mcp) say so in the compose block and mount nothing. Known deviations are tracked as migration debt in that file's table — document new ones there instead of silently diverging.
2. **Env** — every service sets a unique `OTEL_SERVICE_NAME` and points observability keys at the shared OpenObserve; env-gated, so an empty endpoint means telemetry fully off. Every service gets an `env.template` under `services/<name>/`.
3. **Auth** — clients authenticate with `Authorization: Bearer <pre-shared token>`; upstream credentials (GitHub PAT, PVE token) live host-side, never baked into images.

Adding a service: the checklist is in README "Adding a service". Pin image tags to a minor series (`:0.4`, not `:latest`); the only exception today is watchtower. Register the service's `<NAME>_HOST` variable (`GH_MCP_HOST`, `PVE_MCP_HOST`, `OO_HOST` so far) in README — clients never hardcode IPs.
