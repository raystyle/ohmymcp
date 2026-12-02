# ohmymcp — LAN MCP fleet

One compose file for every long-running MCP service on the LAN Linux host.
Deployed with `docker compose` from `~/srv/ohmymcp` (this repo is its source
of truth: edit here, then `git pull` on the host and `docker compose up -d`).

| Service | What it is | Port |
|---|---|---|
| `gh-mcp` | read-only GitHub search/read/graph MCP server ([raystyle/gh-mcp](https://github.com/raystyle/gh-mcp)) | 8080 |
| `openobserve` | shared observability backend for all services ([openobserve](https://github.com/openobserve/openobserve)) | 5080 |
| `watchtower-mcp-fleet` | guarded auto-updates, label-scoped ([nicholas-fedor/watchtower](https://github.com/nicholas-fedor/watchtower)) | — |

## Layout

- `docker-compose.yml` — the fleet. Add a service here and give it the
  watchtower enable label (label mode: membership is a label, not a name list).
- `docs/` — per-host operational notes (addresses, credentials locations,
  quirks hit during real deployments).
- `services/<name>/` — per-service files that live on the host outside the
  compose file (`.env` templates with the secret values redacted).

Secrets stay on the host in `~/srv/<service>/.env` files — never commit them
here. The compose file references them with absolute `env_file` paths.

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
    "openobserve": { "url": "http://${OO_HOST}:5080/api/default/mcp" }
  }
}
```

Fleet variables so far: `GH_MCP_HOST`, `PVE_MCP_HOST`, `OO_HOST` (and
`VULN_DB_HOST` when it joins). Values live in the client machine's
environment (e.g. the tailsnet IP), never in committed configs.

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
