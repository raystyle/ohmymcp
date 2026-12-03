# ohmymcp — the home-lab MCP control plane

A single source of truth for every long-running MCP service on the home
lab's Linux host: one compose file, a label-scoped watchtower keeping
registry-backed services current, and a shared OpenObserve backend giving
the whole fleet traces, metrics, and logs with one Basic-auth credential.

**What you get**: declarative service management (`git pull` + `docker
compose up -d`), guarded zero-touch updates (watchtower never touches
locally-built stacks), per-service telemetry wired once and reused by
every member, and the `<NAME>_HOST` client convention so a host migration
is one shell export — not a config hunt across every `.mcp.json` on the
LAN. Membership is a Docker label, so services that keep their own compose
(like a server with its own data plane) join the fleet without moving.

Deployed on the LAN host from `~/srv/ohmymcp` — this repo is the source
of truth: edit here, then `git pull` on the host and `docker compose up -d`.

| Service | What it is | Port |
|---|---|---|
| `gh-mcp` | read-only GitHub search/read/graph MCP server ([raystyle/gh-mcp](https://github.com/raystyle/gh-mcp)) | 8080 |
| `pve-mcp` | Proxmox VE virtualization control: 17 tools, confirm-gated ops, token auth ([raystyle/pve-mcp](https://github.com/raystyle/pve-mcp)) | 8766 |
| `vuln-db-server` | vulnerability database API (Rust; SQLite silver/gold under `/opt/vuln-db/data`) ([raystyle/vuln-db-server](https://github.com/raystyle/vuln-db-server)) | 8001 |
| `vuln-db-server-mcp` | same image as `vuln-db-server`, MCP entrypoint — agent consumption of the vuln DB | 8002 |
| `watchtower-mcp-fleet` | guarded auto-updates, label-scoped ([nicholas-fedor/watchtower](https://github.com/nicholas-fedor/watchtower)) | — |

Moved out of this compose (still fleet-relevant): `openobserve` — the shared
observability backend, 5080 — was handed to the herdr-ccoe ops surface on
2026-12-04 (ClickHouse-takeover pattern: container name/port/data mount kept,
ownership moved to the ccoe compose project). This repo keeps the telemetry
onboarding reference ([docs/openobserve.md](docs/openobserve.md)) and the
env template; deploy/upgrade/disk-level ops live with ccoe.

## The fleet workbench

All repositories carry the [`ohmymcp-fleet`](https://github.com/topics/ohmymcp-fleet) topic; this repo is where the fleet is organized and deployed from:

- [raystyle/ohmymcp](https://github.com/raystyle/ohmymcp) — **this repo**: deployment source of truth, fleet conventions, operational docs
- [raystyle/gh-mcp](https://github.com/raystyle/gh-mcp) — GitHub precedent-research MCP (Python; the reference implementation of every fleet standard)
- [raystyle/pve-mcp](https://github.com/raystyle/pve-mcp) — Proxmox VE control MCP (Rust)
- [raystyle/vuln-db-server](https://github.com/raystyle/vuln-db-server) — vulnerability database API+MCP server (Rust; its own data plane, joined via label)

## Layout

- `docker-compose.yml` — the fleet. Add a service here and give it the
  watchtower enable label (label mode: membership is a label, not a name list).
- `docs/` — per-host operational notes (addresses, credentials locations,
  quirks hit during real deployments).
- `services/<name>/` — per-service files that live on the host outside the
  compose file (`.env` templates with the secret values redacted).

Secrets stay on the host in `~/srv/<service>/.env` files — never commit them
here. The compose file references them with absolute `env_file` paths.

## Fleet conventions

- **Data mounts**: one standard — `/opt/<name>/data` on the host, `/data`
  in the container, bind-only, secrets never inside the data dir. The
  full rules (ownership, migration) live in [docs/data-mount.md](docs/data-mount.md).
- **Env**: `~/srv/<service>/.env` (template in `services/<name>/env.template`);
  observability keys point at the shared OpenObserve with a unique
  `OTEL_SERVICE_NAME=<service>` (empty endpoint = telemetry off).
- **Auth**: clients send `Authorization: Bearer <pre-shared token>`
  (`openssl rand -hex 24`); upstream credentials (GitHub PAT, PVE API token)
  live in the host-side env/config, never baked into images.

## Deploy / update

```bash
# on the LAN host
cd ~/srv/ohmymcp
git pull
docker compose up -d        # apply changes; only touched services restart
```

## Client connection convention (the `<NAME>_HOST` pattern)

Every fleet service publishes one environment variable, `<NAME>_HOST`, naming
the host that runs it (pve-mcp set this precedent with `${PVE_MCP_HOST}`).
Client configs — `.mcp.json`, IDE settings, cross-service wiring — reference
that variable instead of a hardcoded IP, so a host migration (LAN IP →
tailsnet IP, a new machine) is one shell-export, not a config hunt:

```json
{
  "mcpServers": {
    "gh-mcp":   { "url": "http://${GH_MCP_HOST}:8080/mcp" },
    "pve-mcp":  { "url": "http://${PVE_MCP_HOST}:8766/mcp" },
    "vuln-db-mcp": { "url": "http://${VULN_DB_MCP_HOST}:8002/mcp" },
    "openobserve": { "url": "http://${OO_HOST}:5080/api/default/mcp" }
  }
}
```

Fleet variables so far: `GH_MCP_HOST`, `PVE_MCP_HOST`, `OO_HOST`,
`VULN_DB_API_HOST`, `VULN_DB_MCP_HOST`. Values live in the client
machine's environment (e.g. the tailsnet IP), never in committed configs.

**Naming rule (the collision lesson)**: a single-endpoint service uses
`<NAME>_HOST`; a service exposing multiple endpoints appends the service
suffix — `<NAME>_<SERVICE>_HOST`. The suffix is not optional when the
bare name already means something *inside* the container: vuln-db-server
already uses `VULN_DB_HOST` as its bind-address variable, so its client
variables must be `VULN_DB_API_HOST` / `VULN_DB_MCP_HOST`. A bare
`<NAME>_HOST` that silently shadows a container variable is a debugging
session waiting to happen.

## Adding a service (the standard)

1. Append a service block to `docker-compose.yml`: pinned minor tag
   (`registry/image:<major>.<minor>`), `restart: unless-stopped`,
   host path under `~/srv/<name>/`, secrets in `~/srv/<name>/.env`.
2. Add the watchtower enable label (`com.centurylinklabs.watchtower.enable=true`)
   once the image is pulled from a registry — locally built images have
   nothing for watchtower to pull.
3. If it emits telemetry, point it at the shared OpenObserve (see
   `docs/openobserve.md`) and set a unique `OTEL_SERVICE_NAME`.
4. Register its `<NAME>_HOST` variable in this section.
5. Note operational specifics in `docs/`.
