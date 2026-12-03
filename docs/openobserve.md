# Shared OpenObserve (observability backend)

**Ownership note (2026-12-04)**: deploy/upgrade/disk-level ops for this
instance moved to the herdr-ccoe ops surface (pinned v1.2.0, per-stream
retention 30d, root credentials in the ccoe vault). This file stays as the
fleet's telemetry-onboarding reference — endpoint, credentials locations,
query gotchas, and SDK init patterns are unchanged for consuming services.
Takeover analysis and cutover record: [oo-ops-takeover.md](oo-ops-takeover.md).

One instance serves every MCP service on the LAN. Services separate
themselves by `OTEL_SERVICE_NAME`; the backend and credentials are shared.

- **Endpoint**: `http://<lan-linux>:5080` (tailsnet IP from the compose host's
  perspective; containers reach the host LAN IP)
- **Credentials**: host file `~/srv/openobserve/.env` (root user, 600).
  Per-service ingest credentials in OTLP env form:
  `~/srv/openobserve/clients/otlp.env` — every service reads the same Basic
  token.
- **Querying**: logs/traces/metrics search is `POST /api/default/_search`
  with a `type=traces|metrics` query parameter (without it only logs streams
  are searched and you get "stream not found"); time windows are in
  **microseconds**; run `SELECT *` first to discover field names
  (`operation_name`, not `span_name`). There is also an MCP endpoint at
  `/api/default/mcp` (Basic auth) exposing SearchSQL / GetLatestTraces tools.
- **Metrics streams are per-metric**: OTLP metrics land as one stream per
  metric name (e.g. `vuln_db_api_requests`, `mcp_requests`), not a single
  `metrics` stream — query with `_search?type=metrics` and
  `FROM <metric-stream-name>`.
- **Two credentials, two uses**: the Basic token in
  `~/srv/openobserve/clients/otlp.env` is an **ingest** credential for
  services. Queries against `_search` need the **root** credentials from
  `~/srv/openobserve/.env`.
- **Gotchas**: the root user email must be a syntactically valid domain (no
  TLD → startup panic); metric streams land ~1 minute after the periodic
  export; `doc_num` in stream stats lags flush.

## Python services (gh-mcp pattern)

`openobserve-python-sdk`, env `OPENOBSERVE_URL / OPENOBSERVE_ORG /
OPENOBSERVE_AUTH_TOKEN` + `OTEL_SERVICE_NAME`, `openobserve_init()` at
startup. Reference implementation: `src/gh_mcp/observe.py` in raystyle/gh-mcp
(env-gated: unset URL = zero overhead, no OTLP imports).

## Rust services (pve-mcp, vuln-db-server)

Standard OpenTelemetry + tracing, same minor series across crates:

```toml
opentelemetry = "0.32"
opentelemetry_sdk = "0.32"
opentelemetry-otlp = { version = "0.32", features = ["trace", "metrics", "logs"] }
opentelemetry-appender-tracing = "0.32"
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["registry", "fmt", "env-filter"] }
tracing-opentelemetry = "0.33"
```

```bash
# env (no hardcoding): shared token from ~/srv/openobserve/clients/otlp.env
export OTEL_EXPORTER_OTLP_ENDPOINT="http://<lan-linux>:5080/api/default"
export OTEL_EXPORTER_OTLP_HEADERS="Authorization=Basic <token>"   # space as %20
export OTEL_SERVICE_NAME="pve-mcp"        # unique per service
export OTEL_RESOURCE_ATTRIBUTES="deployment.environment=lan"
```

Init early in `main()`: build SpanExporter/MetricExporter/LogExporter
(`with_http()`), set the three global providers, bridge `tracing` via
`OpenTelemetryTracingBridge` + `tracing_opentelemetry::layer()`, and
**shutdown all providers before exit** or buffered data is lost. Instrument
request handlers with `#[tracing::instrument]`. Full example: the
OpenTelemetry for Rust guide on openobserve.ai.

### Rust pitfalls found in production (vuln-db-server, commit 1c030dc)

- **MetricExporter needs the reqwest *blocking* client.** With the async
  client, `PeriodicReader` exports from its own background thread where no
  Tokio reactor exists: the export panics ("there is no reactor running"),
  the service keeps running and **metrics silently never ship**. Build the
  MetricExporter over a blocking reqwest client
  (`opentelemetry-otlp` `http` feature + `reqwest::blocking::Client`), spans
  and logs are unaffected. Verified shipping after the switch.
- Reference implementation with all three signals green:
  `crates/vuln-db-cli/src/observe.rs` in the vuln-db-server repo — worth
  reading before writing your own.
