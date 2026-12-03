# Fleet data-mount standard

One convention for every fleet service's persistent state — decided
2026-12-02 (vuln-db-server proposal, adopted fleet-wide). The rule exists
because three services had drifted: data under `~/srv` (gh-mcp), data under
the PVE home dir (pve-mcp), data under `/opt` (vuln-db). This file is the
standard; deviations are migration debt, not style choices.

## The four rules

| Rule | Value | Why |
|---|---|---|
| Host data path | `/opt/<name>/data` | System-level services keep state under `/opt` (precedent on the LAN host: chdb, ch-gateway). Browseable, backupable, one place to look. |
| Host secrets path | `~/srv/<name>/.env` (mode 600) | Config and data live in different domains: secrets sit beside the fleet repo (`~/srv/ohmymcp`), never inside the data dir, never committed. |
| Secret files the container reads | owner = the container's runtime uid, mode 640 | Mode 600 on a mounted config file (e.g. `config/pve-mcp.toml`) locks out the non-root container user: pve-mcp (uid 999) crash-looped with "daemon did not become ready" while the real error — EACCES on the config — only showed when running the daemon by hand inside the container. `.env` files are read by the Docker CLI as the host user, so 600 stays right for them. |
| Container mount point | `/data` (uniform) | One mental model across services; configs/scripts reference `/data` regardless of the host layout. |
| Volume type | **bind mount only** | No named volumes. SQLite wants direct host access (DB Browser, `sqlite3`, backup tools); named volumes also make "wipe and reseed" an extra Docker-API detour instead of `rm`. |

## Ownership rule for shared data

`/opt/<name>/data` is owned `1000:0` with `chmod 2775` (setgid). Any
container writing it runs with **gid 0**; the setgid bit makes new files
inherit the shared group, and a per-service umask of `002` makes
WAL/secondary files group-writable — so two containers (e.g. an API
service and an ETL container) can co-write one SQLite database. This is
battle-tested on vuln-db-server (API + airflow co-writing silver.db).

## Current fleet state

| Service | Data | Status |
|---|---|---|
| `vuln-db-server` | `/opt/vuln-db/data` → `/data` | ✅ **compliant + deployed via fleet compose** (reference implementation; secrets `~/srv/vuln-db/.env`; cutover verified 2026-12-02: integrity ok, 45738 rules intact, airflow cross-stack resolution green). `<name>` in the paths is the short host-side name `vuln-db`, while the repo/compose service name is `vuln-db-server`. |
| `gh-mcp` | `/opt/gh-mcp/data` → `/data` | ✅ migrated (6ab03d5, verified) |
| `pve-mcp` | no persistent state (lock/port files are per-process) | ✅ n/a — the data rules don't apply; its only mount is the config file, which carries secrets and therefore lives in the `~/srv` secrets domain |
| `openobserve` | `~/srv/openobserve/data` → `/data` | ops handed to herdr-ccoe (2026-12-04); the `~/srv`→`/opt` move is ccoe's call now — root-owned dir, do NOT apply the 1000:0/2775 template (see docs/oo-ops-takeover.md) |

## Migration steps (per service)

1. Stop the service: `docker compose stop <name>` (in its owning compose).
2. Move host data: `sudo mkdir -p /opt/<name> && sudo mv ~/srv/<name>/data /opt/<name>/data`.
3. Normalize ownership: `sudo chown -R 1000:0 /opt/<name>/data && sudo chmod -R 2775 /opt/<name>/data`.
4. Update the compose mount to `/opt/<name>/data:/data` and the container
   side to `/data` where it differs.
5. `docker compose up -d <name>`, then verify from inside the container
   (`ls /data`) and from the host (`ls -la /opt/<name>/data`).
6. Confirm telemetry still flows (service restart re-registers the
   `OTEL_SERVICE_NAME` streams in the shared OpenObserve).

Secrets do not move: they already live in `~/srv/<name>/.env` and the
compose `env_file` references stay untouched.
