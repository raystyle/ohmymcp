# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

**An archive.** ohmymcp was the home-lab MCP control plane — one compose
manifest for every long-running MCP service on the LAN host. It was
decommissioned 2026-12-05: every service now self-manages its own compose,
and shared resources (watchtower, the OpenObserve telemetry backend) moved
to the herdr-ccoe ops surface. Nothing here deploys anything anymore.

Do not add services to `docker-compose.yml` — it is intentionally empty
(`services: {}`) with a header comment mapping each former block to its new
owner. Deploy-model instructions below describe how the fleet *used to*
work, kept so the docs make sense.

## What is still alive in this repo

- `docs/data-mount.md` — the data/secrets layout standard (`/opt/<name>/data`
  bind mounts, `~/srv/<name>/.env` secrets, ownership rules). Per-repo
  compose files still follow it; treat it as authoritative when reviewing
  deployment changes in the member repos.
- `docs/openobserve.md` — telemetry onboarding reference (env keys, query
  gotchas, Python/Rust SDK init patterns). The OpenObserve instance itself is
  owned by herdr-ccoe; consuming services still point at it.
- `docs/oo-ops-takeover.md` — the OpenObserve ops-takeover analysis and
  cutover record; the template used for all subsequent stack splits.
- `services/<name>/env.template` — redacted host-side env templates. When a
  service's endpoint or credentials change, syncing its template here is the
  one cross-repo touchpoint that remains.
- README "Where everything went" — the ownership map for every former fleet
  service, including which repo/compose file now runs it.

## How the fleet works now

Each member repo (gh-mcp, pve-mcp, vuln-db-server) carries its own
deployment compose under its `deploy/` directory and deploys with
`docker compose -f <file> -p <name> up -d` on the LAN host. Containers keep
their original names, ports, data mounts, and secrets paths. watchtower runs
under herdr-ccoe in pure label mode: any container bearing
`com.centurylinklabs.watchtower.enable=true` is auto-updated regardless of
which compose created it. The `<NAME>_HOST` client-variable convention
survives — clients never hardcode IPs.
