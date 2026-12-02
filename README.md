# mymcp — LAN MCP fleet

One compose file for every long-running MCP service on the LAN Linux host.
Deployed with `docker compose` from `~/srv/mcp-fleet` (this repo is its source
of truth: edit here, then `git pull` on the host and `docker compose up -d`).

| Service | What it is | Port |
|---|---|---|
| `gh-mcp` | read-only GitHub search/read/graph MCP server ([raystyle/gh-mcp](https://github.com/raystyle/gh-mcp)) | 8080 |
| `openobserve` | shared observability backend for all services ([openobserve](https://github.com/openobserve/openobserve)) | 5080 |
| `watchtower-mcp-fleet` | guarded auto-updates, scoped by container name ([nicholas-fedor/watchtower](https://github.com/nicholas-fedor/watchtower)) | — |

## Layout

- `docker-compose.yml` — the fleet. Add a service here; append its container
  name to the watchtower `--label-enable` filter so it gets updates.
- `docs/` — per-host operational notes (addresses, credentials locations,
  quirks hit during real deployments).
- `services/<name>/` — per-service files that live on the host outside the
  compose file (`.env` templates with the secret values redacted).

Secrets stay on the host in `~/srv/<service>/.env` files — never commit them
here. The compose file references them with absolute `env_file` paths.

## Deploy / update

```bash
# on the LAN host
cd ~/srv/mcp-fleet
git pull
docker compose up -d        # apply changes; only touched services restart
```

## Adding a service (the standard)

1. Append a service block to `docker-compose.yml`: pinned minor tag
   (`registry/image:<major>.<minor>`), `restart: unless-stopped`,
   host path under `~/srv/<name>/`, secrets in `~/srv/<name>/.env`.
2. Add the container name to the watchtower `--label-enable` list.
3. If it emits telemetry, point it at the shared OpenObserve (see
   `docs/openobserve.md`) and set a unique `OTEL_SERVICE_NAME`.
4. Note operational specifics in `docs/`.
