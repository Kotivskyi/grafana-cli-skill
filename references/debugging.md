> **Reference doc — read on demand.** Vendored and consolidated from the
> [grafana/gcx](https://github.com/grafana/gcx) Claude plugin. This file is NOT a
> skill; it loads only when the `grafana-cli` skill points you here.
>
> Run a structured cross-signal diagnostic workflow; recover from errors; diagnose the Knowledge Graph.

# Debugging & Diagnostics


<!-- ===== from gcx plugin skill: debug-with-grafana/SKILL.md ===== -->
# Debug With Grafana


# Debug with Grafana

A structured 7-step diagnostic workflow for debugging application issues using
Prometheus metrics, Loki logs, and Grafana resources. Follow steps in order —
each step informs the next.

## Prerequisites

gcx must be installed and configured with a valid context before running
any commands. If not configured, use the `setup-gcx` skill first:

```bash
# Verify configuration
gcx config view

# Switch context if needed
gcx config use-context <context-name>
```

## Diagnostic Workflow

### Step 1: Discover Datasources

List all available datasources to identify Prometheus and Loki UIDs. All
subsequent query commands require a datasource UID via `-d <uid>`.

```bash
# List all datasources
gcx datasources list -o json

# Filter by type for scripting
gcx datasources list -t prometheus -o json
gcx datasources list -t loki -o json

# Capture UIDs for use in subsequent steps
PROM_UID=$(gcx datasources list -t prometheus -o json 2>/dev/null | \
  python3 -c "import json,sys; print(json.load(sys.stdin)['datasources'][0]['uid'])")
LOKI_UID=$(gcx datasources list -t loki -o json 2>/dev/null | \
  python3 -c "import json,sys; print(json.load(sys.stdin)['datasources'][0]['uid'])")
```

**Expected output shape:**
```json
{
  "datasources": [
    {"uid": "<uid>", "name": "<display-name>", "type": "prometheus", ...},
    {"uid": "<uid>", "name": "<display-name>", "type": "loki", ...}
  ]
}
```

If no datasources appear, confirm the context is pointing at the correct
Grafana instance. See `references/error-recovery.md` for auth and
datasource-not-found recovery patterns.

> **JSON output piping**: When piping gcx output through external tools, never
> use `2>&1` — gcx writes hints to stderr that break JSON parsers. Use
> `2>/dev/null` to suppress stderr, or use `--json field1,field2` to select
> fields directly without piping:
> ```bash
> gcx datasources list -t prometheus --json uid
> gcx metrics query -d <prom-uid> 'up' --json metric,value
> ```
> Use `--json list` to discover available fields for any command.

### Step 2: Confirm Data Availability

Before querying specific metrics, confirm the target service is instrumented
and data is flowing. This avoids wasting time on empty results.

```bash
# Check that the target service is being scraped
gcx metrics query -d <prom-uid> 'up' -o json

# Verify the relevant job label exists
gcx metrics labels -d <prom-uid> -l job -o json

# For Loki: confirm log streams exist for the service
gcx logs labels -d <loki-uid> -l job -o json
gcx logs series -d <loki-uid> -M '{job="<service-name>"}' -o json

# Spot-check: confirm uptime metrics are present for the service
gcx metrics query -d <prom-uid> 'up{job="<service-name>"}' -o json
```

**Expected output shape:**
```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      {"metric": {"__name__": "up", "job": "<service-name>", "instance": "<host:port>"}, "value": [<timestamp>, "<0-or-1>"]}
    ]
  }
}
```

A `value` of `"0"` means the service is down or not being scraped. Empty
`result` array means the metric is absent — see Failure Mode 3 in
`references/error-recovery.md`.

### Step 3: Query Error Rates

Query the HTTP 5xx error rate over the relevant time window to establish
whether an error spike exists and when it began.

```bash
# HTTP 5xx error rate (range query for trend)
gcx metrics query -d <prom-uid> \
  'rate(http_requests_total{job="<service-name>",status=~"5.."}[5m])' \
  --from now-1h --to now --step 1m -o json

# Visualize the trend
gcx metrics query -d <prom-uid> \
  'rate(http_requests_total{job="<service-name>",status=~"5.."}[5m])' \
  --from now-1h --to now --step 1m -o graph

# Error ratio (errors / total)
gcx metrics query -d <prom-uid> \
  'rate(http_requests_total{job="<service-name>",status=~"5.."}[5m]) / rate(http_requests_total{job="<service-name>"}[5m])' \
  --from now-1h --to now --step 1m -o json

# Break down by status code to identify 500 vs 503 vs 504
gcx metrics query -d <prom-uid> \
  'sum by(status) (rate(http_requests_total{job="<service-name>"}[5m]))' \
  --from now-1h --to now --step 1m -o json
```

**Expected output shape (matrix for range queries):**
```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {"job": "<service-name>", "status": "<code>"},
        "values": [[<timestamp>, "<rate>"], ...]
      }
    ]
  }
}
```

Note the timestamp where the rate increases — this is the incident start time.
Use this window in subsequent steps.

### Step 4: Query Latency

Query request latency to determine whether the service is slow (latency issue)
or failing fast (error issue). High latency often precedes error spikes.

```bash
# P50/P95/P99 latency from histogram
gcx metrics query -d <prom-uid> \
  'histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="<service-name>"}[5m]))' \
  --from now-1h --to now --step 1m -o json

# Visualize P95 latency trend
gcx metrics query -d <prom-uid> \
  'histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="<service-name>"}[5m]))' \
  --from now-1h --to now --step 1m -o graph

# Average latency as a simpler signal if histograms are unavailable
gcx metrics query -d <prom-uid> \
  'rate(http_request_duration_seconds_sum{job="<service-name>"}[5m]) / rate(http_request_duration_seconds_count{job="<service-name>"}[5m])' \
  --from now-1h --to now --step 1m -o json

# Latency by endpoint (if label available)
gcx metrics query -d <prom-uid> \
  'histogram_quantile(0.95, sum by(le, handler) (rate(http_request_duration_seconds_bucket{job="<service-name>"}[5m])))' \
  --from now-1h --to now --step 1m -o json
```

**Expected output shape:**
```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {"job": "<service-name>"},
        "values": [[<timestamp>, "<seconds>"], ...]
      }
    ]
  }
}
```

Compare the latency onset time with the error onset time from Step 3. If
latency rose before errors, a dependency or resource constraint is likely.

### Step 5: Correlate Logs

Query Loki for error logs in the time window identified in Steps 3 and 4.
Logs provide the specific error messages, stack traces, and context that
metrics cannot.

```bash
# Error logs for the service in the incident window
gcx logs query -d <loki-uid> \
  '{job="<service-name>"} |= "error"' \
  --from now-1h --to now -o json

# JSON-parsed logs with level filter (if structured logging)
gcx logs query -d <loki-uid> \
  '{job="<service-name>"} | json | level="error"' \
  --from now-1h --to now -o json

# Error rate from logs (count over time)
gcx logs query -d <loki-uid> \
  'count_over_time({job="<service-name>"} |= "error" [5m])' \
  --from now-1h --to now --step 1m -o json

# Grep for specific error patterns
gcx logs query -d <loki-uid> \
  '{job="<service-name>"} |~ "timeout|connection refused|OOM|panic"' \
  --from now-1h --to now -o json
```

**Expected output shape (streams):**
```json
{
  "status": "success",
  "data": {
    "resultType": "streams",
    "result": [
      {
        "stream": {"job": "<service-name>", "level": "<level>"},
        "values": [["<ns-timestamp>", "<log-line>"], ...]
      }
    ]
  }
}
```

> **LogQL pitfall**: Loki requires at least one non-empty label matcher in the
> stream selector. `{}` and `{} |~ "pattern"` will be rejected. Always include
> at least one label, e.g., `{job=~".+"}` as a catch-all.

Look for:
- Repeated error messages pointing to a specific code path or dependency
- Timestamps of first error matching the metric spike time from Step 3
- Stack traces or panic messages that identify the root cause
- Upstream service names in error messages (database, external APIs)

### Step 5b: Correlate Traces (if Tempo is available)

If a Tempo datasource exists, search for traces matching the incident window.
Traces show individual request paths and identify slow or failing spans.

```bash
# Check for Tempo datasources
gcx datasources list -t tempo -o json

# Search for error traces in the incident window
gcx traces query -d <tempo-uid> '{ status = error }' --from now-1h --to now

# Search by service name
gcx traces query -d <tempo-uid> '{ resource.service.name = "<service-name>" }' --from now-1h --to now

# Search for slow traces (duration > 1s)
gcx traces query -d <tempo-uid> \
  '{ resource.service.name = "<service-name>" && duration > 1s }' \
  --from now-1h --to now

# Fetch a specific trace by ID for analysis (from search results or log trace IDs)
# Always use --llm so Tempo returns its token-efficient LLM trace encoding.
gcx traces get -d <tempo-uid> <trace-id> --llm -o json
```

**TraceQL attribute scoping**: Tempo requires scoped attribute names. Use
`resource.` for resource-level attributes and `span.` for span-level:
- `resource.service.name` (not `service.name`)
- `span.http.status_code` (not `http.status_code`)

Use `name` (unscoped) for the span name, `duration` for span duration,
and `status` for span status. Use `trace:rootService` and `trace:rootName`
for root span attributes (not `rootServiceName` or `rootTraceName`).

When inspecting trace bodies, use `gcx traces get <trace-id> --llm -o json`. Do not fetch the
OTLP-shaped default trace and manually compact it unless the user explicitly
needs raw trace JSON for schema/debugging work.

Discover available labels and values:
```bash
gcx traces labels -d <tempo-uid>
# For agent workflows, request Tempo's compact LLM label-value encoding.
gcx traces tags -d <tempo-uid> -l resource.service.name --llm -o json
```

> **Common mistake**: `gcx traces labels -l service.name` will fail — Tempo
> parses the dot as an identifier boundary. Always fully qualify:
> `-l resource.service.name`, not `-l service.name`.

See [`references/traceql-patterns.md`](references/traceql-patterns.md) for full
TraceQL syntax reference.

### Step 6: Check Related Dashboards and Resources

Check whether relevant dashboards exist that give broader context, and inspect
related Grafana resources that may explain the issue (e.g., alert rules that
are firing).

```bash
# List all alert rules to find any firing for this service
gcx alert rules list -o json | jq '.[] | .rules[]? | select(.labels.job == "<service-name>")'

# Pull dashboards locally to inspect their panel queries
gcx resources pull dashboards -o json

# List available resources to find service-specific dashboards
gcx resources get dashboards -o json | jq '.items[] | select(.metadata.name | test("<service-name>"; "i"))'

# If a relevant dashboard UID is known, get it directly
gcx resources get dashboards/<dashboard-uid> -o json
```

#### Capture a visual snapshot of a relevant dashboard

If a relevant dashboard UID is known, capture a PNG snapshot to visually
inspect panel layout and current state. This is especially useful when
diagnosing layout regressions, missing data, or anomalous panel values.

```bash
# First, discover which template variables the dashboard uses so you can
# pin them to the values relevant to the incident being debugged
gcx resources get dashboards/<dashboard-uid> -ojson | \
  jq '.spec.templating.list[] | {name, type, current: .current.value}'

# Capture a full dashboard snapshot with variables matching the incident context
# (requires grafana-image-renderer plugin on the Grafana instance)
gcx dashboards snapshot <dashboard-uid> --output-dir ./debug-snapshots \
  --var cluster=<cluster> --var job=<service-name> --since 1h

# Capture the incident time window explicitly
gcx dashboards snapshot <dashboard-uid> --from now-1h --to now \
  --var cluster=<cluster> --var job=<service-name> --output-dir ./debug-snapshots

# Capture a specific panel (find panel IDs: .spec.panels[].id in the dashboard JSON)
gcx dashboards snapshot <dashboard-uid> --panel <panel-id> \
  --output-dir ./debug-snapshots

# If stuck with flags: gcx dashboards snapshot --help
```

Cross-reference with metrics and logs:
- Are there alert rules in a firing or pending state for this service?
- Do existing dashboards show additional signals (queue depth, DB connections,
  memory pressure)?
- Do dashboard panel queries reveal which metrics are being monitored?
- Does the dashboard snapshot show unexpected panel states or missing data?

### Step 7: Summarize Findings

After completing Steps 1-6, synthesize the findings into a clear diagnostic
summary for the user.

Structure the summary as:

```
Service: <service-name>
Time window: <from> to <to>
Incident start: <timestamp from error rate onset>

Error signal:
  - Error rate: <trend description, not fabricated value>
  - Status codes: <which codes are elevated>

Latency signal:
  - P95 latency: <trend description>
  - Latency onset: <before/after/same time as errors>

Log evidence:
  - Error pattern: <recurring message or exception>
  - First occurrence: <timestamp>
  - Frequency: <how often in the window>

Related resources:
  - Firing alerts: <names or "none found">
  - Relevant dashboards: <names or UIDs>

Likely root cause:
  - <Primary hypothesis based on all signals>

Recommended next actions:
  1. <Specific action — check dependency, review deploy, inspect resource usage>
  2. <Additional action>
```

Use `-o graph` for any visualizations shared with the user. Use `-o json` for
data retrieved for your own analysis.

---

## Example Scenarios

### Scenario 1: HTTP 500 Error Spike

**Trigger**: User reports "my API started returning 500 errors 30 minutes ago".

**Command sequence:**

```bash
# Step 1: Find datasource UIDs
gcx datasources list -t prometheus -o json
gcx datasources list -t loki -o json

# Step 2: Confirm service is being scraped
gcx metrics query -d <prom-uid> 'up{job="api"}' -o json

# Step 3: Observe error rate over last 2 hours (wider window to see the spike start)
gcx metrics query -d <prom-uid> \
  'rate(http_requests_total{job="api",status=~"5.."}[5m])' \
  --from now-2h --to now --step 1m -o graph

# Identify which status codes are elevated
gcx metrics query -d <prom-uid> \
  'sum by(status) (rate(http_requests_total{job="api"}[5m]))' \
  --from now-2h --to now --step 1m -o json

# Step 4: Check if latency rose at the same time
gcx metrics query -d <prom-uid> \
  'histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="api"}[5m]))' \
  --from now-2h --to now --step 1m -o graph

# Step 5: Get error logs in the spike window
gcx logs query -d <loki-uid> \
  '{job="api"} |= "error"' \
  --from now-2h --to now -o json

# Step 6: Check alert rules
gcx alert rules list -o json | jq '.[] | .rules[]? | select(.state == "firing")'
```

**Expected output shape at Step 3 (matrix):**
```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {"job": "api", "status": "500"},
        "values": [[<timestamp>, "<rate>"], ...]
      }
    ]
  }
}
```

**Interpretation**: Look for the timestamp where `values` shows the rate
increasing from baseline. Match this to log timestamps in Step 5.

---

### Scenario 2: Latency Degradation

**Trigger**: User reports "requests are taking much longer than usual, no errors yet".

**Command sequence:**

```bash
# Step 1: Find datasource UIDs
gcx datasources list -t prometheus -o json

# Step 2: Confirm service health (latency without errors suggests slow dependency)
gcx metrics query -d <prom-uid> 'up{job="api"}' -o json

# Step 3: Error rate (confirm it's not elevated yet)
gcx metrics query -d <prom-uid> \
  'rate(http_requests_total{job="api",status=~"5.."}[5m])' \
  --from now-1h --to now --step 1m -o json

# Step 4: P95 latency is the primary signal — visualize trend
gcx metrics query -d <prom-uid> \
  'histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="api"}[5m]))' \
  --from now-2h --to now --step 1m -o graph

# Break down by endpoint to isolate which routes are slow
gcx metrics query -d <prom-uid> \
  'histogram_quantile(0.95, sum by(le, handler) (rate(http_request_duration_seconds_bucket{job="api"}[5m])))' \
  --from now-1h --to now --step 1m -o json

# Step 5: Check for timeout log patterns suggesting upstream dependency issue
gcx logs query -d <loki-uid> \
  '{job="api"} |~ "timeout|slow|waiting"' \
  --from now-2h --to now -o json

# Check database or downstream service latency if metrics available
gcx metrics query -d <prom-uid> \
  'rate(db_query_duration_seconds_sum{job="api"}[5m]) / rate(db_query_duration_seconds_count{job="api"}[5m])' \
  --from now-2h --to now --step 1m -o json
```

**Expected output shape at Step 4 (histogram):**
```json
{
  "status": "success",
  "data": {
    "resultType": "matrix",
    "result": [
      {
        "metric": {"job": "api"},
        "values": [[<timestamp>, "<seconds>"], ...]
      }
    ]
  }
}
```

**Interpretation**: Rising `values` across all endpoints suggests a shared
resource or dependency. Rising values for one endpoint only suggests a
handler-specific issue. Compare latency onset time with log timestamps.

---

### Scenario 3: Service Down / No Data

**Trigger**: User reports "service seems completely down" or dashboard shows no data.

**Command sequence:**

```bash
# Step 1: Verify datasource connectivity first (simplest possible query)
gcx datasources list -o json

# Step 2: Check whether the service is being scraped at all
gcx metrics query -d <prom-uid> 'up{job="api"}' -o json

# Confirm up metric — value "0" means scrape failure, absent means not scraped
gcx metrics query -d <prom-uid> 'up{job="api"}' -o json

# Check if the job label exists at all (absence = service was never registered)
gcx metrics labels -d <prom-uid> -l job -o json

# Step 3: Without error rate data, check for recent data gaps
gcx metrics query -d <prom-uid> \
  'absent(up{job="api"})' \
  --from now-1h --to now --step 1m -o json

# Step 4: Query latency from any recent data before the outage
gcx metrics query -d <prom-uid> \
  'histogram_quantile(0.95, rate(http_request_duration_seconds_bucket{job="api"}[5m]))' \
  --from now-3h --to now --step 5m -o graph

# Step 5: Check Loki for last known logs before data disappeared
gcx logs query -d <loki-uid> \
  '{job="api"}' \
  --from now-3h --to now -o json

# Crash or OOM signals in logs
gcx logs query -d <loki-uid> \
  '{job="api"} |~ "panic|OOM|killed|crashed|SIGTERM"' \
  --from now-3h --to now -o json

# Step 6: Check alert rules for any firing service-down alerts
gcx alert rules list -o json | jq '.[] | .rules[]? | select(.state == "firing")'
```

**Expected output shape when service is down (up=0):**
```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {"__name__": "up", "job": "api", "instance": "<host:port>"},
        "value": [<timestamp>, "0"]
      }
    ]
  }
}
```

**Expected output shape when service was never scraped (absent):**
```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": []
  }
}
```

**Interpretation**:
- `up=0`: Service is registered but failing health checks — check pod/process status
- Empty result for `up{job="api"}`: Job never existed or was removed from scrape config
- Data present up to a specific timestamp then absent: Service crashed at that time — correlate with crash logs

---

## References

- [`references/error-recovery.md`](references/error-recovery.md) — Recovery
  patterns for auth errors (401/403), datasource not found, empty results,
  query timeouts, and malformed PromQL/LogQL syntax.

- [`references/query-patterns.md`](references/query-patterns.md) — Advanced
  query patterns for Prometheus and Loki datasources, including time range
  formats, aggregation patterns, Loki stream operators, and output format
  reference.

- [`references/traceql-patterns.md`](references/traceql-patterns.md) — TraceQL
  query patterns for Tempo trace search, attribute scoping rules, and the
  distinction between `traces query` and `traces get`.


<!-- ===== from gcx plugin skill: debug-with-grafana/references/error-recovery.md ===== -->
# Error Recovery

# Error Recovery Reference

Recovery patterns for CLI failures encountered during diagnostic workflows.

**Flags verified against**: `cmd/gcx/datasources/query/command.go`, `cmd/gcx/config/command.go`, `cmd/gcx/datasources/`
**Source commit**: HEAD of branch `t1-cli-flag-audit`

---

## Failure Mode 1: Authentication / Authorization Error (401/403)

### Error Message Pattern

```
Error: request failed: 401 Unauthorized
Error: request failed: 403 Forbidden
Error: failed to list resources: 403 Forbidden — user does not have permission
```

### Likely Cause

- The configured API token is expired, revoked, or missing.
- The token exists but belongs to a service account without sufficient permissions for the resource type or namespace.
- The active context points to a Grafana instance that requires a different token.

### Corrective Action

1. Inspect the current context and verify the server URL and credentials are correct:

   ```bash
   gcx config view
   ```

2. If multiple contexts exist, confirm you are using the right one:

   ```bash
   gcx config current-context
   gcx config use-context <context-name>
   ```

3. Re-check the active context after switching:

   ```bash
   gcx config view --minify
   ```

4. If the token is known to be expired, update it with `gcx config set`:

   ```bash
   gcx config set contexts.<context-name>.grafana.token <new-token>
   ```

5. Retry the failing command after the context is corrected. For example:

   ```bash
   gcx datasources list -o json
   ```

---

## Failure Mode 2: Datasource Not Found

### Error Message Pattern

```
Error: datasource not found: <uid>
Error: no datasource with UID "<uid>" exists in this Grafana instance
Error: failed to query datasource: 404 Not Found
```

### Likely Cause

- The datasource UID used in `-d <uid>` does not exist in the current Grafana context.
- The UID was copied from a different environment (e.g., a production UID used against a staging context).
- The datasource has been renamed, deleted, or is provisioned under a different UID.

### Corrective Action

1. List all available datasources to find the correct UID:

   ```bash
   gcx datasources list -o json
   ```

   The output includes `uid`, `name`, and `type` for each datasource.

2. Filter to a specific datasource type (e.g., Prometheus or Loki) to narrow the list:

   ```bash
   gcx datasources list -t prometheus -o json
   gcx datasources list -t loki -o json
   ```

3. Inspect the full details of a specific datasource:

   ```bash
   gcx datasources get <uid> -o json
   ```

4. Retry the query using the correct UID from the listing output:

   ```bash
   gcx metrics query -d <correct-uid> '<expr>' --from now-1h --to now --step 1m -o json
   ```

---

## Failure Mode 3: Query Returns Empty Result Set

### Error Message Pattern

No error is raised; output contains an empty results array:

```json
{"status":"success","data":{"resultType":"vector","result":[]}}
```

Or for a range query:

```json
{"status":"success","data":{"resultType":"matrix","result":[]}}
```

### Likely Cause

- The metric or log stream selector does not match any active time series.
- The time range (`--from` / `--to`) falls outside the retention period or before the service was instrumented.
- The label filters in the query are too restrictive (e.g., a `job` label value that does not exist).
- The datasource is healthy but the service being queried is down and emitting no data.

### Corrective Action

1. Verify that the metric exists and is being ingested:

   ```bash
   gcx metrics metadata -d <uid> -m <metric-name> -o json
   ```

2. Check available label names and values for a Prometheus datasource:

   ```bash
   gcx metrics labels -d <uid> -o json
   gcx metrics labels -d <uid> -l job -o json
   ```

3. For Loki: confirm label names and streams are present:

   ```bash
   gcx logs labels -d <uid> -o json
   gcx logs labels -d <uid> -l service_name -o json
   ```

4. Broaden the time range to confirm whether data exists at all:

   ```bash
   gcx metrics query -d <uid> '<metric>' --from now-24h --to now --step 5m -o json
   ```

5. Simplify the query to remove label filters and verify the base metric returns data:

   ```bash
   # Before: http_requests_total{job="api",code="500"}
   # After (simplified):
   gcx metrics query -d <uid> 'http_requests_total' --from now-1h --to now --step 1m -o json
   ```

---

## Failure Mode 4: Query Timeout or Server Error (5xx)

### Error Message Pattern

```
Error: request failed: 504 Gateway Timeout
Error: request failed: 500 Internal Server Error
Error: context deadline exceeded
Error: failed to execute query: upstream timeout
```

### Likely Cause

- The query is too expensive for the time range and step combination (too many data points returned).
- The Grafana instance or the upstream datasource (Prometheus, Loki) is under high load.
- The step interval is too small, causing the query engine to evaluate too many windows.
- A very broad label selector (`{}`) or high-cardinality metric causes excessive backend processing.

### Corrective Action

1. Reduce the time range to limit the number of data points:

   ```bash
   gcx metrics query -d <uid> '<expr>' --from now-30m --to now --step 1m -o json
   ```

2. Increase the step interval to reduce the resolution and query load:

   ```bash
   gcx metrics query -d <uid> '<expr>' --from now-1h --to now --step 5m -o json
   ```

3. Add label filters to reduce cardinality:

   ```bash
   # Before: rate(http_requests_total[5m])
   # After (scoped):
   gcx metrics query -d <uid> 'rate(http_requests_total{job="api"}[5m])' --from now-1h --to now --step 5m -o json
   ```

4. Check Prometheus scrape targets to confirm the datasource is healthy:

   ```bash
   gcx metrics query -d <uid> 'up' -o json
   ```

5. Verify the Grafana instance is reachable by running a lightweight command:

   ```bash
   gcx datasources list -o json
   ```

   If this also times out, the issue is connectivity or instance-level; check the context configuration:

   ```bash
   gcx config view --minify
   ```

---

## Failure Mode 5: Malformed PromQL or LogQL Syntax Error

### Error Message Pattern

```
Error: bad_data: 1:25: parse error: unexpected <EOF>
Error: bad_data: parse error at char 15: unexpected identifier
Error: query parse error: <details>
Error: bad_data: invalid parameter "query": <details>
```

### Likely Cause

- Unmatched braces, brackets, or parentheses in the expression.
- Missing or misplaced label selectors (e.g., `{job=api}` instead of `{job="api"}`).
- Invalid function name or incorrect function argument count.
- Loki LogQL passed to a Prometheus datasource, or PromQL passed to a Loki datasource.
- Rate or aggregation window not specified (e.g., `rate(metric)` instead of `rate(metric[5m])`).

### Corrective Action

1. Check that the expression is syntactically complete — all `{`, `[`, and `(` must be closed:

   ```bash
   # Broken: rate(http_requests_total{job="api"[5m])
   # Fixed:
   gcx metrics query -d <uid> 'rate(http_requests_total{job="api"}[5m])' --from now-1h --to now --step 1m -o json
   ```

2. Confirm the datasource type matches the query language. List datasources and check the `type` field:

   ```bash
   gcx datasources list -o json
   ```

   Use Prometheus datasource UIDs for PromQL expressions, and Loki datasource UIDs for LogQL expressions.

3. Verify label values use double quotes, not single quotes or no quotes:

   ```bash
   # Wrong: {job='api'}
   # Wrong: {job=api}
   # Correct:
   gcx logs query -d <uid> '{job="api"} |= "error"' --from now-1h --to now -o json
   ```

4. For rate and increase functions, always specify the range window:

   ```bash
   # Wrong: rate(http_requests_total{code="500"})
   # Correct:
   gcx metrics query -d <uid> 'rate(http_requests_total{code="500"}[5m])' --from now-1h --to now --step 1m -o json
   ```

5. Use the Prometheus labels command to confirm label names and valid values before building complex queries:

   ```bash
   gcx metrics labels -d <uid> -o json
   gcx metrics labels -d <uid> -l code -o json
   ```

---

## Failure Mode 6: "Accepts between 0 and 1 arg(s), received 2"

### Error Message Pattern

```
Error: Accepts between 0 and 1 arg(s), received 2
```

### Likely Cause

The datasource UID was passed as a positional argument instead of using the
`-d` flag. Query commands accept at most one positional argument (the
expression). The datasource must be specified with `-d <uid>`.

### Corrective Action

Move the datasource UID from a positional argument to the `-d` flag:

```bash
# Wrong — two positional args (UID + expression):
gcx metrics query prometheus 'rate(http_requests_total[5m])' --from now-1h --to now

# Correct — UID via -d flag:
gcx metrics query -d prometheus 'rate(http_requests_total[5m])' --from now-1h --to now

# Also correct — omit -d if a default datasource is configured:
gcx metrics query 'rate(http_requests_total[5m])' --from now-1h --to now
```

The same pattern applies to `gcx logs query` and `gcx traces query`.

---

## Quick Reference: Recovery Command Cheatsheet

| Failure | First Diagnostic Command |
|---------|--------------------------|
| 401/403 auth error | `gcx config view` |
| Wrong context | `gcx config use-context <name>` |
| Datasource UID unknown | `gcx datasources list -o json` |
| Empty results | `gcx metrics metadata -d <uid> -m <metric>` |
| Query timeout | Increase `--step`, reduce time range |
| PromQL parse error | Check braces, quotes, and range windows |
| Loki parse error | Check stream selector syntax and double-quoted labels |
| "Accepts between 0 and 1 arg(s)" | Move datasource UID to `-d <uid>` flag |


<!-- ===== from gcx plugin skill: diagnose-entity-graph/SKILL.md ===== -->
# Diagnose Entity (Knowledge) Graph


# Diagnose Entity Graph

Systematic diagnosis of Entity Graph problems using gcx commands. Follow the
steps in order — each step narrows the cause. Be direct and report findings
concisely.

## Reading Diagnose Output

Treat `gcx kg diagnose`'s verdicts as authoritative for the queries it
ran. Two non-obvious classifications:

- **`WARN — metric exists … but no series match the requested
  env/namespace scope`** means the metric is flowing on the stack but
  doesn't carry the scoped label value. This is a label-mapping issue
  (asserts_env vs. deployment_environment, etc.), not a missing-data
  issue. Investigate the label pipeline (Step 6) before suggesting the
  user enable new telemetry.
- **`FAIL — no data` (without the WARN above)** means the metric was
  not found, even unscoped — the integration / recording rule is
  genuinely absent.

For ad-hoc PromQL outside `kg diagnose`, apply the same discipline:
re-run the query without the env / namespace filter before concluding
the data is missing.

If a user reports an entity by name, see Step 7's entity-existence
workflow before assuming it exists on this stack.

## Prerequisites

gcx must be installed (v0.2.14+) and configured with a valid context. If
`gcx kg diagnose` is available (fork or future release), use it as a shortcut
where noted. Otherwise, the individual commands below produce equivalent results.

```bash
gcx config view
gcx kg status
```

If `kg status` returns an error, use the `setup-gcx` skill first.

## Step 1: Stack Health

```bash
gcx kg status
```

**Check:** `status` must be `"complete"` and `enabled` must be `true`. If not,
the Knowledge Graph hasn't been onboarded — stop here and direct the user to
the Asserts app onboarding flow.

**Shortcut:** `gcx kg diagnose` runs this plus all subsequent checks in parallel.

## Step 2: Entity Counts and Scopes

```bash
gcx kg health --since 1h
gcx kg meta scopes
```

**Check:** `totalEntities` should be > 0. The `meta scopes` output shows
available `env`, `site`, and `namespace` values.

If scoping to a specific environment, note the exact `env` value — you'll
use it in all subsequent queries.

## Step 3: Source Metrics in Mimir

Check whether the raw telemetry that feeds Entity Graph exists. Raw Tempo
metrics use `deployment_environment`, not `asserts_env`.

Note the label shape difference between the two metrics: `traces_target_info`
describes a single service so it has one `deployment_environment` label;
`traces_service_graph_request_total` describes an edge between two services
and exposes the env on both sides as `client_deployment_environment` and
`server_deployment_environment` — there is no unified `deployment_environment`
label.

```bash
# Service identity (OTel traces)
gcx metrics query 'count(traces_target_info)' --since 1h
gcx metrics query 'count(traces_target_info{deployment_environment="ENV"})' --since 1h

# Call data (inter-service HTTP/gRPC)
gcx metrics query 'count(traces_service_graph_request_total)' --since 1h
# Filter on server side (use client_deployment_environment for outbound view):
gcx metrics query 'count(traces_service_graph_request_total{server_deployment_environment="ENV"})' --since 1h
```

**Interpret:**
- Both have data → traces are flowing. Continue to Step 4.
- Both empty → no OTel traces for this environment. Entities may still exist
  via Prometheus scraping. Continue to Step 4.

For more specific verdicts on this metric pair (Tempo metrics generation
disabled, broken trace context propagation, service-name collision via
self-loop edges), run `gcx kg diagnose --env ENV` and read the check
results — the command encodes the detection logic and emits a targeted
recommendation per case.

## Step 4: Recording Rules

Recording rules convert raw metrics into the `asserts:*` metrics that Entity
Graph consumes. These use `asserts_env`, not `deployment_environment`.

```bash
# Entity discovery (central to how services appear)
gcx metrics query 'count(asserts:mixin_workload_job{asserts_env="ENV"})' --since 1h

# CALLS edges
gcx metrics query 'count(asserts:relation:calls{asserts_env="ENV"})' --since 1h

# Request rate KPI
gcx metrics query 'count(asserts:request:rate5m{asserts_env="ENV"})' --since 1h
```

**Interpret:**
- `asserts:mixin_workload_job` has data but `asserts:relation:calls` doesn't →
  entities are discovered but no edges exist. Continue to Step 5.
- All empty → recording rules aren't producing output. Check Step 6 (labels).
- All have data → pipeline is healthy. For a specific missing service, go to Step 7.

## Step 5: Edge Source Analysis

CALLS edges can come from 11 sources, not just OTel traces:

| Source | Input Metric | Requires Traces? |
|--------|-------------|-----------------|
| `app_o11y_servicegraph` | `traces_service_graph_request_total` | Yes |
| `springboot` | `http_server_requests_seconds_count` | No |
| `nginx_ingress` | `nginx_ingress_controller_requests` | No |
| `istio` | `istio_requests_total` | No |
| `aws_rds` | CloudWatch RDS metrics | No |
| `aws_dynamodb` | CloudWatch DynamoDB metrics | No |
| `aws_s3` | CloudWatch S3 metrics | No |
| `aws_applicationelb` | CloudWatch ALB metrics | No |
| `azure_flexible_server` | Azure DB metrics | No |
| `kafka_exporter` | Kafka exporter metrics | No |
| `dbo11y_*` | Database observability metrics | No |

```bash
# What edge sources are active on this stack?
gcx metrics labels --label asserts_source

# Check common Prometheus-based sources for a namespace:
gcx metrics query 'count(http_server_requests_seconds_count{namespace="NS"})' --since 1h
gcx metrics query 'count(nginx_ingress_controller_requests{namespace="NS"})' --since 1h
gcx metrics query 'count(istio_requests_total{namespace="NS"})' --since 1h
```

**Critical: Check for the asserts_env gap.** If a source metric exists but has
no `asserts_env` label, the recording rules silently drop it. This is the most
common reason for "metrics present but no edges":

```bash
# For each source that returned data above, check if it has asserts_env:
gcx metrics query 'count(istio_requests_total{asserts_env!=""})' --since 1h
gcx metrics query 'count(http_server_requests_seconds_count{asserts_env!=""})' --since 1h
gcx metrics query 'count(nginx_ingress_controller_requests{asserts_env!=""})' --since 1h
```

If the metric exists but the `asserts_env!=""` query returns "No data", the
Mimir relabeling rules don't cover this source. The fix is to add a relabeling
rule that maps `namespace` or another label to `asserts_env` for this metric.

**Interpret:**
- No edge sources for this environment → edges are expected to be missing.
  Services need tracing or one of the Prometheus-based sources above.
- Edge source exists but missing `asserts_env` → relabeling gap. Recording
  rules require `asserts_env!=""` and will silently ignore this data.
- If services are discovered via JMX (`job` contains `jmx`) → JMX alone
  cannot produce edges. Spring Boot Actuator or OTel tracing is needed.

**Shortcut:** `gcx kg diagnose` now detects this gap automatically and warns
when edge source metrics exist but lack `asserts_env`.

**Most common fix:** If metrics have `deployment_environment` but not
`asserts_env`, the Asserts environment mapping is misconfigured. Go to
**Asserts app → Configuration → Connect Environment → Prometheus** and set
the environment label to `deployment_environment`. This tells the Mimir
relabeling pipeline to derive `asserts_env` from `deployment_environment`
on **all** incoming metrics — not just `target_info`.

**If metrics lack both `deployment_environment` AND `asserts_env`:** The
scrape pipeline needs to add `deployment_environment` first. In Alloy, use
`prometheus.relabel` to copy `namespace` (or another label) to
`deployment_environment` before `remote_write`. Then configure the Connect
Environment page as above.

**Alternative path:** Enable OTel tracing to get edges via
`traces_service_graph_request_total` instead. Tempo generates this metric
server-side with `asserts_env` already populated, bypassing the Mimir
relabeling pipeline entirely.

## Step 6: Label Pipeline

The most common issue: `deployment_environment` isn't mapped to `asserts_env`.

```bash
gcx metrics labels --label deployment_environment
gcx metrics labels --label asserts_env
```

**Check:** Every `deployment_environment` value should have a corresponding
`asserts_env` value. If one is missing, the Mimir relabeling rules aren't
configured for that environment.

Extra `asserts_env` values (like AWS account IDs) that don't match any
`deployment_environment` are normal — they come from non-OTel sources.

**Shortcut:** `gcx kg diagnose labels` automates this cross-reference.

## Step 7: Per-Service Investigation

For a specific missing or edge-less service:

```bash
# Find in graph
gcx kg cypher "MATCH (s:Service {name: \"SERVICE\"}) RETURN s" --since 1h

# Check relationships
gcx kg cypher "MATCH (s:Service {name: \"SERVICE\"})-[r]-(other) RETURN s, r, other" --since 1h

# Source metrics
gcx metrics query 'count(traces_service_graph_request_total{client="SERVICE"})' --since 1h
gcx metrics query 'count(traces_service_graph_request_total{server="SERVICE"})' --since 1h

# Recording rule output
gcx metrics query 'count(asserts:relation:calls{service="SERVICE"})' --since 1h
gcx metrics query 'count(asserts:mixin_workload_job{service="SERVICE"})' --since 1h
```

**Interpret:**
- Found via Cypher but no relationships → check source metrics above.
- `server` series exist but `asserts:relation:calls` doesn't → recording rule
  label mismatch (check `asserts_env` and `namespace`).
- Not found via Cypher → check `traces_target_info{service_name="SERVICE"}`.
- Leaf services (queue consumers, processors) correctly have no outgoing edges.

**Shortcut:** `gcx kg diagnose service SERVICE --env ENV` runs all checks and
produces an interpreted diagnosis with suggested next steps. It also
detects two common patterns that present as "missing entities":

- **Service-name collision** (multiple workloads share one `service.name`,
  collapsing into one entity).
- **Env-scope split** (workloads in the same namespace disagree on
  `deployment.environment`, so cross-env calls don't render as edges).

Read the diagnose check's `Recommendation` for the specific fix.

## Producing a Report

Summarize findings as:

1. **Stack health** — KG enabled and complete?
2. **Entity count** — how many for the scoped environment?
3. **Discovery path** — OTel traces, Prometheus scrape, or cloud integration?
4. **Trace data** — do `traces_target_info` and `traces_service_graph_request_total` exist?
5. **Edge data** — does `asserts:relation:calls` exist? Which `asserts_source` values?
6. **Alternative edge sources** — Spring Boot, nginx, Istio, cloud integrations available?
7. **Label mapping** — `deployment_environment` correctly mapped to `asserts_env`?
8. **Conclusion** — expected state or configuration issue?
9. **Recommendations** — what would fix it?

When recommending a fix, set expectations on convergence time. The metrics
the Knowledge Graph reads from (`asserts:*` recording rules, and the
`traces_*` series Tempo generates) are time-series with a query lookback
window — old data with the broken state will keep appearing in queries
for at least 5–15 minutes after the fix is applied. The Entity Graph UI
should fully stabilize on the corrected state within that window.
