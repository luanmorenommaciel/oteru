# oteru-collector

**OpenTelemetry Collector** sandbox (custom OCB distribution, otelcol v0.155.0)
for the Oteru platform. Receives OTLP telemetry, applies a bounded privacy
policy, prints the result to stdout (`debug`) and persists it to disk (`file`).
It is the **receiving** end — its pair is the
[`oteru-emitter`](../oteru-emitter), which forges the traffic.

The collector image is built locally (`oteru-collector:0.155.0`, see
`builder-config.yaml` + `Dockerfile`). The builder stage is
`golang:1.26.10-bookworm` pinned by digest (`GOTOOLCHAIN=go1.26.10`);
core/contrib stay on v0.155.0 and stable core on v1.61.0. It is not
pulled from a registry. After `docker compose build`, pin the result
by digest:

```bash
docker inspect --format='{{.Id}}' oteru-collector:0.155.0
```

`OTERU_PII_HMAC_KEY` is read only at runtime from `.env` (empty placeholder in
`.env.example`). It is never an image ARG/ENV, never a Makefile default.

```
emitter / Claude Code / POD-1   ──OTLP──► privacy policy ──►  debug (stdout)
        (gRPC :4317 | HTTP :4318)                            └─►  file  (telemetry/)
```

## Prerequisites

- **Docker** running.
- A stable `OTERU_PII_HMAC_KEY` in the environment or in gitignored `.env`.
  Generate it once with `python -c 'import secrets;print(secrets.token_hex(32))'`
  and keep it for every restart. Missing or invalid keys make the Collector
  refuse startup.
- Encryption is opt-in. To use policy v3, keep an installation keyring in a
  protected host file and activate the `docker-compose.encrypt.yml` override;
  see the [privacy runbook](../docs/privacy.md). The regular Compose stack
  continues to use the committed hash policy and does not mount an encryption
  key.

## Commands

```bash
docker compose up --build               # build OCB distribution; foreground
docker compose up -d --build            # build and run in background
docker compose logs -f oteru-collector  # follow the output
docker compose down                     # stop
```

From the monorepo root, `make up` / `make down` / `make demo` (start + send 5
emitter batches + show the logs) do the same via the Makefile.

For policy changes on a running installation, use the profile-aware activation
command from [the privacy runbook](../docs/privacy.md). It builds the custom
distribution first, then stops ingestion before compilation; a policy or startup
failure after stop leaves the Collector stopped. For other Collector config
changes, rebuild and recreate the stack:

```bash
docker compose up -d --build --force-recreate
```

## Local ClickStack (HyperDX all-in-one)

For a fully local ClickHouse + HyperDX backend with persistent volumes and
automated API-key bootstrap, see [`docs/clickstack.md`](../docs/clickstack.md):

```bash
make up-direct            # ClickStack alone; emitter ingests direct on :4318
make up-clickstack-local  # collector + ClickStack (collector forwards internally)
```

Direct ingest bypasses the Collector privacy policy. Use `up-clickstack-local`
for telemetry that requires its masking and dropping rules.

## Optional reversible encryption

Policy v3 can encrypt the six cataloged identity fields in log and trace
attributes with AES-256-GCM. It does not encrypt prompts, tool I/O or log bodies.
Metrics with an encrypted identity dimension are rejected to preserve series
aggregation. Enable it only after reviewing the key custody and local decrypt
audit limitations in the [privacy runbook](../docs/privacy.md).

## Forwarding to ClickStack (optional)

The alternative config `oteru-collector-config.clickstack.yml` keeps `debug` +
`file` and **adds** an `otlphttp/clickstack` exporter that forwards all three
signals to a [ClickStack](https://clickhouse.com/use-cases/observability)
(ClickHouse + HyperDX) ingest collector, authenticated by API key:

```bash
# from the monorepo root — needs both env vars (or oteru-collector/.env,
# copied from .env.example; .env is gitignored)
export CLICKSTACK_ENDPOINT=http://host.docker.internal:4318
export CLICKSTACK_API_KEY=<hyperdx-ingestion-api-key>
make up-clickstack
```

Notes:

- From inside the container, "localhost" on the host machine is
  `host.docker.internal` — use it in `CLICKSTACK_ENDPOINT` for a local
  ClickStack.
- **Never commit endpoint/key values** — they are credentials. Pass them via
  environment or the gitignored `.env` only.
- The plain `make up` / `docker compose up -d` flow is untouched; `make down`
  stops either variant.

## Storing in ClickHouse (self-contained, no external backend)

The override `docker-compose.clickhouse.yml` + config
`oteru-collector-config.clickhouse.yml` run a **bundled ClickHouse** on the
compose network and write to it with the contrib-native `clickhouse` exporter —
no HyperDX, no API key, no second collector hop. The exporter creates the `otel`
database and the `otel_logs` / `otel_traces` / `otel_metrics_*` tables on
startup (`create_schema: true`).

```bash
make up-clickhouse                        # collector + ClickHouse (from the monorepo root)
# send a capture through the emitter:
cd ../oteru-emitter && .venv/bin/oteru-emitter replay samples/telemetry-sample.json --transport http
# verify it landed (default creds otel/otel; HTTP interface on :8123):
curl -s 'http://localhost:8123/?user=otel&password=otel' --data-binary \
  "SELECT count() FROM otel.otel_logs"
make down-clickhouse                      # stop + remove the ClickHouse volume
```

Notes:

- The bundled ClickHouse is a **local dev backend** with throwaway credentials
  (`otel`/`otel`) — fine for the sandbox, not for anything shared. Recent
  ClickHouse requires a password for the `default` user over the network, so a
  dedicated `otel` user is provisioned via the image's env vars.
- Query the data on the host at `http://localhost:8123` (HTTP) or `:9000`
  (native), user `otel`, password `otel`.
- Choose your backend: **`up-clickstack`** forwards to an *external* ClickStack
  (managed / HyperDX UI); **`up-clickstack-local`** forwards to a *local*
  ClickStack all-in-one (see above); **`up-clickhouse`** is fully self-contained
  (raw ClickHouse tables you query with SQL); **`up-hyperdx`** (below) keeps
  that self-contained ClickHouse and puts the HyperDX UI in front of it.

## Views over the raw tables (`make views`)

`clickhouse/views/*.sql` holds plain ClickHouse views over the `otel_*`
tables — typed, named reads of what the exporter stores in attribute maps.
They are `CREATE OR REPLACE`, hold no data, and need the tables to exist, so
apply them after `make up-clickhouse`:

```bash
make views     # from the monorepo root; re-run any time, it is idempotent
```

| View | What it holds |
|---|---|
| `otel.mcp_calls` | one row per MCP span (#42): `method`, `tool_name`, `resource_uri`, `prompt_name`, `session_id`, `request_id`, `side` (client/server), `failed`, `error_type`, `duration_ms` |

```sql
-- slowest MCP tools, failures first
SELECT tool_name, countIf(failed) AS failures, count() AS calls,
       quantile(0.95)(duration_ms) AS p95_ms
FROM otel.mcp_calls
WHERE method = 'tools/call' AND side = 'client'
GROUP BY tool_name ORDER BY failures DESC, p95_ms DESC;
```

The attribute names follow the OTel MCP semantic conventions — see
[`../docs/integration-surface.md`](../docs/integration-surface.md) once #22
lands. `make e2e-signals` replays an MCP fixture and asserts the view's
per-method counts, the failed call and the client/server join.

## Dual retention: hot for query, cold for legal archive (`make up-archive`)

Two stores with two jobs (#44):

| | HOT — ClickHouse | COLD — S3 bucket with Object Lock |
|---|---|---|
| For | dashboards, SQL, every Oteru feature | proving to an auditor what happened |
| Lifetime | `OTERU_HOT_TTL` (default `72h`), then ClickHouse drops the rows | the legal retention, then the object may be deleted |
| Mutable? | yes | **no** — write once, read many (WORM) |
| Format | `otel_*` tables | one gzip OTLP/JSON object per batch, `year=…/month=…/day=…/hour=…/logs_<uuidv7>.json.gz` |

The collector writes every batch to both (`oteru-collector-config.archive.yml`
adds the `awss3/archive` exporter next to `clickhouse`), so a record that ages
out of hot is still in cold.

```bash
make up-archive     # collector + ClickHouse (hot) + MinIO with a locked bucket (cold)
make e2e-archive    # replay → rows in hot, objects in cold, version delete refused
make down-archive   # stop and remove both volumes
```

Read the cold archive back from ClickHouse when it is needed (dev credentials;
ClickHouse reaches the bucket by service name on the compose network):

```sql
SELECT _path, json
FROM s3('http://archive:9000/oteru-archive/year=2026/month=10/**/*.json.gz',
        'oteru-archive', 'oteru-archive-dev-secret', 'JSONAsString', 'json String', 'gzip')
WHERE position(json, 'some-session-id') > 0;
```

The MinIO console is on http://localhost:9001 and the S3 API on `:9002` (9000
is ClickHouse's native port).

Configuration (env vars or the gitignored `.env`, see `.env.example`):

| Variable | Default (dev) | Production |
|---|---|---|
| `OTERU_HOT_TTL` | `72h` | as long as queries need |
| `OTERU_ARCHIVE_RETENTION_MODE` | `GOVERNANCE` (an admin can bypass) | `COMPLIANCE` (nobody can shorten or bypass) |
| `OTERU_ARCHIVE_RETENTION_DAYS` | `1` | the legal period — the EU AI Act asks for automatically generated logs to be kept at least six months (Art. 19 / 26); confirm with legal |
| `OTERU_ARCHIVE_ENDPOINT` / `_BUCKET` | `http://archive:9000` / `oteru-archive` | the real object store |
| `OTERU_ARCHIVE_ACCESS_KEY` / `_SECRET_KEY` | throwaway placeholders | real credentials, never in the repo |

Gotchas:

- **The hot TTL is set when the tables are created.** The `clickhouse`
  exporter applies `ttl` only under `create_schema` (72h becomes
  `toIntervalDay(3)`). Changing `OTERU_HOT_TTL` later does not alter existing
  tables: `make down-archive` first, or `ALTER TABLE … MODIFY TTL`.
- **Object Lock can only be enabled when the bucket is created** — the
  `archive-init` one-shot does it; an existing unlocked bucket cannot be
  converted.
- **A plain DELETE is not refused**, by S3 design: on a versioned bucket it
  adds a delete marker and the locked version survives. Deleting the
  *version* is what Object Lock refuses — and what `make e2e-archive` asserts.
- **Image choice.** MinIO no longer publishes community images on Docker Hub
  (`minio/minio` does not pull), so the override uses Chainguard's
  `cgr.dev/chainguard/minio`, which tracks current releases. It has no shell:
  the bucket is set up with the official AWS CLI image, which also keeps the
  setup portable to any S3.
- **This is not the persistent buffer (#6 / ADR-002 #8).** Cold archive keeps
  what the collector received; a collector that is down still loses what it
  never received. The decoupled buffer is a separate piece.

## Browsing it in HyperDX (local UI, no API key)

The override `docker-compose.hyperdx.yml` adds the HyperDX UI on `:8080` **on
top of** the ClickHouse stack above — it reads the ClickHouse this repo already
runs, it does not bring its own. Stack all three files (or use the make target):

```bash
make up-hyperdx     # collector + ClickHouse + HyperDX (from the monorepo root)
# open http://localhost:8080 and point it at ClickHouse:
#   host http://clickhouse:8123 · user otel · password otel
make down-hyperdx   # stop + remove the ClickHouse, Mongo and HyperDX volumes
```

Notes:

- **Nothing leaves the machine.** Unlike `up-clickstack`, there is no endpoint
  and no API key — which matters, because live Claude Code telemetry carries
  real identity (`user.email`, `user.id`, `organization.id`).
- This is the **standalone** HyperDX image, not the all-in-one: the all-in-one
  bundles its own collector on `4317`/`4318` and would collide with
  `oteru-collector`.
- A `mongo:7` service stores application state only — dashboards, saved
  searches, users, alerts. Telemetry stays in ClickHouse.
- First run asks you to create a local user and connect a data source; both
  persist in the Mongo volume across recreates.

## Resource footprint (memory tuning)

ClickHouse sizes itself from the memory it can *see*. On Docker Desktop
(macOS/Windows) that is the whole VM allocation, and the VM can grow until the
host starts swapping — one crew member watched ClickHouse eat 32 GB on a Mac.
Three knobs keep the sandbox small:

1. **Cap the Docker Desktop VM** (macOS/Windows): Settings → Resources →
   Memory. 4 GB is plenty for this stack. This is the single most effective
   knob — everything below inherits from it.
2. **Cap the containers.** Docker Compose honors `deploy.resources.limits` on
   a plain `up` (no swarm needed). Drop this override next to the other
   compose files — e.g. `docker-compose.limits.yml` — and add
   `-f docker-compose.limits.yml` to the `up` command:

   ```yaml
   services:
     clickhouse:
       deploy:
         resources:
           limits:
             memory: 2G
     oteru-collector:
       deploy:
         resources:
           limits:
             memory: 512M
   ```

   Recent ClickHouse versions read the container's cgroup limit and size
   `max_server_memory_usage` from it, so the container cap alone keeps the
   database in bounds — no ClickHouse config change needed.
3. **Watch it:** `docker stats` shows live per-container usage. Expected
   footprint at sandbox scale: collector ~50–150 MB, ClickHouse ~0.5–1 GB —
   well under 2 GB total. If ClickHouse sits far above that with no load,
   the cap in step 2 is not being applied (older Compose: upgrade, or use
   the legacy `mem_limit: 2g` key instead).

This stack is a **local dev sandbox**; none of these numbers are sizing
guidance for a shared deployment.


## Ports (OTLP ingress)

| Port | Protocol | Use |
|---|---|---|
| `4317` | OTLP/gRPC | emitter `--transport grpc`, production POD-1 |
| `4318` | OTLP/HTTP (`http/protobuf` and `http/json`) | Claude Code CLI, emitter `--transport http` |

Both receivers feed the same pipelines (`traces`, `logs`, `metrics`). Each
pipeline applies the privacy policy before any exporter. Metric records with
identity labels are rejected to avoid merging distinct series; the committed
sample's 934 metric datapoints are all affected by the default policy.

## Exporters

After privacy processing, all three signals fan out to **two** base exporters
(see `oteru-collector-config.yml`):

- **`debug`** (`verbosity: detailed`) — prints human-readable telemetry to
  stdout.
- **`file`** (`/telemetry/telemetry.json`, with rotation) — writes structured
  OTLP/JSON, **one batch per line**. This is the format consumable by
  `jq`/Python and what `oteru-emitter` replays.

`telemetry/` is bind-mounted to the host (`docker-compose.yml`); the `*.json`
content is gitignored (data is not versioned).

## Capturing telemetry

The `telemetry/` folder automatically receives the `file` exporter output.
To follow it:

```bash
tail -f telemetry/telemetry.json                       # Git Bash
Get-Content telemetry\telemetry.json -Wait -Tail 20    # PowerShell
```

Manual pipeline sanity test (HTTP):

```bash
curl.exe -v -X POST http://localhost:4318/v1/logs \
  -H "Content-Type: application/json" \
  -d '{"resourceLogs":[{"scopeLogs":[{"logRecords":[{"body":{"stringValue":"manual test"}}]}]}]}'
```

`200 OK` + a `LogRecord` with `Body: Str(manual test)` in the log = healthy
pipeline.

## Emitting from the Claude Code CLI (hello world, `claude_code.*` namespace)

In another terminal, point Claude Code at this collector (HTTP):

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_METRICS_EXPORTER=otlp
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export OTEL_METRIC_EXPORT_INTERVAL=10000
export OTEL_LOGS_EXPORT_INTERVAL=2000
claude
```

That gives you **logs + metrics** (`claude_code.*`). To generate traffic without
a real session, use the [`oteru-emitter`](../oteru-emitter).

### Traces (opt-in beta)

Spans are **off by default** and need two extra variables on top of the ones
above:

```bash
export CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1
export OTEL_TRACES_EXPORTER=otlp
```

The span hierarchy is `claude_code.interaction` (one per user prompt) →
`claude_code.llm_request` and `claude_code.tool` → `claude_code.tool.execution`.
Prompt text, tool parameters and tool output are **redacted by default**;
`OTEL_LOG_USER_PROMPTS`, `OTEL_LOG_TOOL_DETAILS` and `OTEL_LOG_TOOL_CONTENT`
opt back in — leave them off unless you have a reason, they carry real content.

Reference: [Claude Code monitoring
docs](https://code.claude.com/docs/en/monitoring-usage).

For a longer-lived setup, add the resource attributes and (if the endpoint is
authenticated) the headers:

```bash
export OTEL_RESOURCE_ATTRIBUTES=service.name=claude-code,environment=prod
export OTEL_EXPORTER_OTLP_HEADERS=authorization=<api-key>   # never commit this
```

Credentials belong in env vars or the gitignored `.env` — see
[`.env.example`](.env.example).

## Signal tolerance (partial payloads)

The collector accepts **any combination of signals**, and needs no extra
configuration to do so: the OTLP receiver routes each signal to its own
pipeline, so a batch with only `resourceLogs` never touches the metrics or
traces pipelines. A body with no records at all is accepted too:

```bash
curl -s -o /dev/null -w '%{http_code}\n' -X POST http://localhost:4318/v1/logs \
  -H 'content-type: application/json' --data '{}'      # -> 200
```

To verify this end to end against ClickHouse — every `--emit` combination
landing in the right tables, with no collector error — run from the repo root:

```bash
make up-clickhouse
make e2e-signals
```
