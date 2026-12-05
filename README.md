# ohmymcp — the home-lab MCP fleet archive

**Decommissioned 2026-12-05.** This repo was the home-lab MCP control plane
(one compose file for every long-running MCP service on the LAN host); the
fleet has since been dissolved into per-repo self-management. This file is
the record of what ran here, where everything went, and which conventions
survive.

## Where everything went

| Former service | New owner | Deployment |
|---|---|---|
| `gh-mcp` (8080) | [raystyle/gh-mcp](https://github.com/raystyle/gh-mcp) self-managed (cutover c15f1c8) | host `~/srv/gh-mcp/compose.yml`, compose project `gh-mcp` |
| `pve-mcp` (8766) | [raystyle/pve-mcp](https://github.com/raystyle/pve-mcp) self-managed (`deploy/lan-linux/compose.yml`) | host `~/srv/pve-mcp/docker-compose.yml`, compose project `pve-mcp` |
| `vuln-db-server` / `-mcp` (8001/8002) | [raystyle/vuln-db-server](https://github.com/raystyle/vuln-db-server) self-managed | `~/repos/vuln-db-server/docker-compose.yml`, compose project `vuln-db` |
| `openobserve` (5080) | herdr-ccoe ops surface (2026-12-04, ClickHouse-takeover pattern) | `/opt/openobserve/compose.yml`, compose project `ccoe-oo`; takeover record in [docs/oo-ops-takeover.md](docs/oo-ops-takeover.md) |
| `watchtower-mcp-fleet` | herdr-ccoe | `/opt/ccoe-fleet` (same params, version pinned); pure label mode — it watches any container bearing `com.centurylinklabs.watchtower.enable=true`, whichever compose created it |

Containers, ports, data mounts, and secrets paths were all preserved through
the cutovers — clients noticed nothing. The watchtower enable label survives
on each repo's own compose; whoever runs watchtower picks the containers up.

## Conventions that survive the archive

- **`<NAME>_HOST` client variables** — clients reference variables
  (`GH_MCP_HOST`, `PVE_MCP_HOST`, `VULN_DB_API_HOST`/`VULN_DB_MCP_HOST`,
  `OO_HOST`), never hardcoded IPs; host migration stays one shell-export.
  Multi-endpoint services append the service suffix (`<NAME>_<SERVICE>_HOST`)
  — mandatory when the bare name already means something inside the container
  (vuln-db-server's `VULN_DB_HOST` is its bind address).
- **Data-mount standard** — [docs/data-mount.md](docs/data-mount.md):
  host data at `/opt/<name>/data` (1000:0, 2775, setgid), container mount
  `/data`, bind-only; secrets at `~/srv/<name>/.env` (600), never in the
  data dir, never committed.
- **Telemetry onboarding** — [docs/openobserve.md](docs/openobserve.md):
  unique `OTEL_SERVICE_NAME` per service, env-gated (empty endpoint = off),
  shared OpenObserve backend now owned by herdr-ccoe.
- **Auth** — `Authorization: Bearer <pre-shared token>`; upstream credentials
  live host-side, never baked into images.

## Repo layout (archive state)

- `docs/` — operational knowledge kept for reference: the data-mount
  standard, telemetry wiring + query gotchas, the OpenObserve takeover
  analysis, and per-deployment quirk notes.
- `services/<name>/env.template` — redacted templates of the host-side
  `~/srv/<name>/.env` files (live values exist only on the host).
- `docker-compose.yml` — emptied on decommission; the header comment maps
  each former block to its new owner.
