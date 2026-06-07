> **Reference doc — read on demand.** Vendored and consolidated from the
> [grafana/gcx](https://github.com/grafana/gcx) Claude plugin. This file is NOT a
> skill; it loads only when the `grafana-cli` skill points you here.
>
> Discover datasources/metrics/labels and write PromQL, LogQL, and TraceQL queries.

# Datasources & Query Patterns


<!-- ===== from gcx plugin skill: explore-datasources/SKILL.md ===== -->
# Explore Datasources


# Datasource Discovery

> If gcx is not configured, see the setup-gcx skill first.

## Instructions

### Step 1: List Available Datasources

Start by identifying all datasources in the Grafana instance.

```bash
# List all datasources
gcx datasources list

# Filter by type if you know what you need
gcx datasources list --type prometheus
gcx datasources list --type loki
```

**Expected output:** Table showing UID, NAME, TYPE, URL, and DEFAULT columns.

**Important:** Always use the UID (not the name) in subsequent commands.

### Step 2: Explore Datasource Contents

Choose the appropriate exploration path based on datasource type.

#### For Prometheus Datasources

```bash
# List all available labels
gcx metrics labels -d <datasource-uid>

# Get values for a specific label to understand what's being monitored
gcx metrics labels -d <datasource-uid> --label job

# List all available metrics with descriptions
gcx metrics metadata -d <datasource-uid>

# Check what systems are being scraped
gcx metrics query -d <datasource-uid> 'up'
```

**Expected output:** Tables showing labels, metrics, or query results depending on command.

#### For Loki Datasources

```bash
# List all available labels
gcx logs labels -d <datasource-uid>

# Get values for a specific label
gcx logs labels -d <datasource-uid> --label job

# List log streams matching a selector (required)
gcx logs series -d <datasource-uid> -M '{job="varlogs"}'
```

**Expected output:** Tables showing labels or log stream series.

**Note:** The `series` command requires at least one `-M` (match) selector using LogQL syntax.

### Step 3: Test Queries (Optional)

Once you've identified available data, verify with a test query.

```bash
# For Prometheus - instant query (current value)
gcx metrics query -d <datasource-uid> 'up'

# For Prometheus - instant query at a specific point in time
gcx metrics query -d <datasource-uid> 'rate(http_requests_total[5m])' --time 2026-05-14T12:00:00Z

# For Prometheus - range query (time series over a window)
gcx metrics query -d <datasource-uid> 'rate(http_requests_total[5m])' --from now-1h --to now
```

**Choosing instant vs range:** Use `--time` for a value *at* a moment ("what is the current rate?", "what was the rate an hour ago?"). Use `--from`/`--to` for anything *across* a window — peak detection, totals, trends, or ranking over time. For point-in-time comparisons, run two `--time` queries rather than a range. If the PromQL uses `increase()`, `max_over_time()`, or similar over a long window (hours/days), always use `--from`/`--to` — the range lets you verify the full series and aggregate with `sum by (label)`, not `count ... > 0` which loses the magnitude.

**Expected output:** Table showing metric values with labels and timestamps.

### Step 4: Set Default Datasource (Optional)

To avoid passing `-d <uid>` repeatedly, configure defaults:

```bash
# Set default Prometheus datasource
gcx config set contexts.<context-name>.default-prometheus-datasource <uid>

# Set default Loki datasource
gcx config set contexts.<context-name>.default-loki-datasource <uid>
```

After setting defaults, you can omit the `-d` flag in datasource commands.

## Examples

### Example 1: Finding HTTP metrics

**User says:** "What HTTP metrics are available?"

**Actions:**
1. List Prometheus datasources: `gcx datasources list --type prometheus`
2. Get datasource UID from output
3. Search for HTTP metrics: `gcx metrics metadata -d <uid> -o json 2>/dev/null | python3 -c "import json,sys; d=json.load(sys.stdin)['data']; [print(k,d[k][0]['type'],d[k][0]['help']) for k in sorted(d) if 'http' in k]"`
4. Get details on specific metric: `gcx metrics metadata -d <uid> --metric http_requests_total`

**Result:** Metric name, type (counter/gauge), and help text showing what the metric measures.

### Example 2: Discovering which services are logging to Loki

**User says:** "What applications are sending logs to Loki?"

**Actions:**
1. List Loki datasources: `gcx datasources list --type loki`
2. Get datasource UID from output
3. List label names: `gcx logs labels -d <uid>`
4. Get job values: `gcx logs labels -d <uid> --label job`
5. List streams for a specific job: `gcx logs series -d <uid> -M '{job="varlogs"}'`

**Result:** List of job names and their associated log streams.

### Example 3: Troubleshooting missing dashboard data

**User says:** "My dashboard shows no data for service X"

**Actions:**
1. Verify datasource exists: `gcx datasources get <uid>`
2. Check if service is being monitored:
   - Prometheus: `gcx metrics query -d <uid> 'up{job="service-x"}'`
   - Look for service in scrape results
3. Verify labels exist: `gcx metrics labels -d <uid> --label job`
4. Test simple query: `gcx metrics query -d <uid> 'up{job="service-x"}'`

**Result:** Identifies whether datasource is misconfigured, service isn't being scraped, or label selectors are wrong.

### Example 4: Finding logs for a specific namespace

**User says:** "Show me all log streams from the production namespace"

**Actions:**
1. Get Loki datasource UID: `gcx datasources list --type loki`
2. Verify namespace label exists: `gcx logs labels -d <uid> --label namespace`
3. List all streams in namespace: `gcx logs series -d <uid> -M '{namespace="production"}'`

**Result:** Table showing all label combinations for log streams in the production namespace.

## Troubleshooting

### Error: "datasource UID is required"

**Cause:** The `-d` flag was omitted and no default datasource is configured.

**Solution:**
```bash
# Option 1: Pass the UID explicitly
gcx metrics labels -d <datasource-uid>

# Option 2: Set a default datasource
gcx config set contexts.<context-name>.default-prometheus-datasource <uid>
```

### Error: "at least one --match selector is required"

**Cause:** The `loki series` command was called without a `-M` flag.

**Solution:** Loki series requires at least one LogQL selector:
```bash
# Correct
gcx logs series -d <uid> -M '{job="varlogs"}'

# Wrong - will fail
gcx logs series -d <uid>
```

### Error: "parse error on line 1, column X: bare \" in non-quoted-field"

**Cause:** Shell is interpreting quotes in the LogQL selector incorrectly.

**Solution:** Use single quotes around the entire selector:
```bash
# Correct - single quotes outside
gcx logs series -d <uid> -M '{name="value", cluster="prod"}'

# Wrong - shell interprets quotes incorrectly
gcx logs series -d <uid> -M {name="value"}
```

### Error: "datasource.prometheus.datasource.grafana.app \"<uid>\" not found"

**Cause:** The datasource UID doesn't exist or you don't have access to it.

**Solution:**
1. List datasources to verify UID: `gcx datasources list`
2. Check you're using the correct context: `gcx config current-context`
3. Verify datasource exists: `gcx datasources get <uid>`

### No output from labels/series commands

**Cause:** Datasource has no data or hasn't scraped/ingested anything yet.

**Solution:**
1. For Prometheus: Check targets are active: `gcx metrics query -d <uid> 'up'`
2. For Loki: Verify labels exist: `gcx logs labels -d <uid>`
3. Check datasource URL is reachable: `gcx datasources get <uid>`

## Advanced Usage

For detailed patterns, LogQL syntax guide, and advanced discovery workflows, see:
- [`references/discovery-patterns.md`](references/discovery-patterns.md) - Common discovery patterns and workflows
- [`references/logql-syntax.md`](references/logql-syntax.md) - LogQL selector syntax guide

## Output Formats

All commands support `-o json` or `-o yaml` for programmatic use:

```bash
# Get JSON output for piping to jq
gcx metrics labels -d <uid> -o json

# Example: Count total metrics
gcx metrics metadata -d <uid> -o json 2>/dev/null | python3 -c "import json,sys; print(len(json.load(sys.stdin)['data']))"
```

Default output is `table` format for human readability.


<!-- ===== from gcx plugin skill: explore-datasources/references/discovery-patterns.md ===== -->
# Discovery Patterns

# Datasource Discovery Patterns

This document contains common patterns and workflows for discovering datasource contents.

## Pattern 1: Finding HTTP Metrics

```bash
# 1. List datasources
gcx datasources list

# 2. Get all metrics (as JSON)
gcx metrics metadata -d <uid> -o json > metrics.json

# 3. Search for HTTP-related metrics
grep -i http metrics.json

# 4. Get metadata for specific HTTP metric
gcx metrics metadata -d <uid> --metric prometheus_http_requests_total

# 5. Test query
gcx metrics query <uid> 'rate(prometheus_http_requests_total[5m])'
```

## Pattern 2: Understanding Service Labels

```bash
# 1. List all labels
gcx metrics labels -d <uid>

# 2. Get all job names
gcx metrics labels -d <uid> --label job

# 3. Get all instances for a specific job
gcx metrics query <uid> 'up{job="my-service"}'

# 4. List available status codes
gcx metrics labels -d <uid> --label code
```

## Pattern 3: Discovering Available Services

```bash
# 1. Check active scrape targets
gcx metrics query -d <uid> 'up'

# 2. Get unique jobs
gcx metrics labels -d <uid> --label job

# 3. Check which services are up
gcx metrics query <uid> 'up'

# 4. Get detailed labels for a service
gcx metrics labels -d <uid> --label app
```

## Pattern 4: Discovering Loki Log Streams

```bash
# 1. List Loki datasources
gcx datasources list --type loki

# 2. List all labels
gcx logs labels -d <loki-uid>

# 3. Get all job values
gcx logs labels -d <loki-uid> --label job

# 4. Find log streams for a specific job
gcx logs series -d <loki-uid> -M '{job="varlogs"}'

# 5. Find log streams for a namespace with regex
gcx logs series -d <loki-uid> -M '{namespace=~"kube.*"}'

# 6. Multiple label filters
gcx logs series -d <loki-uid> -M '{job="varlogs", namespace="default"}'
```

## Saving Datasource UIDs

After listing datasources, save UIDs to environment variables for convenience:

```bash
# Save Prometheus UID to variable
PROM_UID=$(gcx datasources list -o json | jq -r '.datasources[] | select(.type=="prometheus") | .uid' | head -1)

# Save Loki UID to variable
LOKI_UID=$(gcx datasources list -o json | jq -r '.datasources[] | select(.type=="loki") | .uid' | head -1)

# Use in subsequent commands
gcx metrics labels -d $PROM_UID
gcx logs labels -d $LOKI_UID
```

## Searching Metrics with jq

Use jq to filter and search through large metric sets:

```bash
# Get all counter metrics
gcx metrics metadata -d <uid> -o json | jq '.data | to_entries[] | select(.value[0].type=="counter")'

# Search for metrics containing "http"
gcx metrics metadata -d <uid> -o json | jq '.data | to_entries[] | select(.key | contains("http"))'

# Count total metrics
gcx metrics metadata -d <uid> -o json | jq '.data | length'

# List all metric names
gcx metrics metadata -d <uid> -o json | jq '.data | keys[]'
```

## Filtering by Label

Combine label discovery with queries:

```bash
# Get all jobs
JOBS=$(gcx metrics labels -d <uid> --label job -o json)

# Query each job
for job in $(echo $JOBS | jq -r '.data[]'); do
  echo "Job: $job"
  gcx metrics query <uid> "up{job=\"$job\"}"
done
```

## Checking Target Health

Monitor scrape target health:

```bash
# Check active targets via up metric
gcx metrics query -d <uid> 'up'

# Query for down targets
gcx metrics query <uid> 'up == 0'

# List available metrics metadata
gcx metrics metadata -d <uid>
```

## Use Case Workflows

### "What data is available for my dashboard?"

1. List datasources to find relevant ones
2. For Prometheus: list labels and metadata
3. For Loki: list labels and log streams
4. Search for metrics/logs related to your domain (http, database, etc.)
5. Test queries to verify data exists

### "Which datasource has data for system X?"

**For Prometheus:**
1. List all datasources
2. For each Prometheus datasource:
   - Get label values for `job`, `instance`, or `app`
   - Search for system name in labels
3. Test query to confirm: `gcx metrics query <uid> 'up{job="system-x"}'`

**For Loki:**
1. List all Loki datasources
2. For each Loki datasource:
   - Get label values for `job`, `namespace`, or `container_name`
   - List series matching the system: `gcx logs series -d <uid> -M '{job="system-x"}'`

### "What metrics are available for HTTP requests?"

1. Get datasource UID
2. List all metrics as JSON
3. Search for "http" in metric names using grep or jq
4. Get metadata for specific HTTP metrics
5. Test queries with discovered metrics

### "Find all log streams for a specific application"

1. Get Loki datasource UID
2. List all available labels to understand structure
3. Get values for relevant labels (job, namespace, app, etc.)
4. Query series with LogQL selectors:
   ```bash
   # Find all streams for app
   gcx logs series -d <uid> -M '{app="myapp"}'

   # Find streams in specific namespace
   gcx logs series -d <uid> -M '{namespace="production"}'

   # Combine multiple criteria
   gcx logs series -d <uid> -M '{app="myapp", namespace="production"}'
   ```

## Limitations

- **Prometheus-specific operations**: metadata and targets commands only work with Prometheus datasources
- **Loki-specific operations**: series command requires at least one `--match` selector
- **Other datasource types**: Postgres, MySQL, etc. require different exploration methods (not covered by these commands)
- **Large datasources**: May have thousands of metrics/streams (use `-o json | jq` to filter)
- **Target information**: Only available if Prometheus is configured to expose it
- **LogQL complexity**: Series command supports label selectors only, not full LogQL queries with filters

## Visualizing Query Results

For Prometheus range queries, use the `-o graph` output codec to render results as a terminal graph:

```bash
# Query and render as terminal graph
gcx metrics query <uid> 'rate(http_requests_total[5m])' --from now-1h --to now --step 1m -o graph
```

Note: The graph output codec only works with range queries (requires `--from`, `--to`, and `--step`).


<!-- ===== from gcx plugin skill: explore-datasources/references/logql-syntax.md ===== -->
# LogQL Syntax

# LogQL Selector Syntax Guide

This guide covers LogQL stream selector syntax used with the `gcx logs series` command.

## Overview

The `series` command requires at least one `--match` (`-M`) selector using LogQL stream selector syntax. This is different from full LogQL queries - it only supports label matching, not log filtering or parsing.

## Basic Syntax

LogQL selectors use curly braces with label matchers:

```
{label="value"}
```

Multiple labels use comma separation (AND logic):

```
{label1="value1", label2="value2"}
```

## Operators

### Exact Match: `=`

Match label with exact value:

```bash
# Exact match
gcx logs series -d <uid> -M '{job="varlogs"}'

# Multiple exact matches (AND)
gcx logs series -d <uid> -M '{job="varlogs", namespace="default"}'
```

### Not Equal: `!=`

Exclude label with specific value:

```bash
# Exclude specific job
gcx logs series -d <uid> -M '{job!="system"}'

# Combine with exact match
gcx logs series -d <uid> -M '{namespace="production", job!="debug"}'
```

### Regex Match: `=~`

Match label with regular expression:

```bash
# Match jobs starting with "app"
gcx logs series -d <uid> -M '{job=~"app.*"}'

# Match multiple patterns
gcx logs series -d <uid> -M '{container_name=~"prometheus.*|grafana.*"}'

# Match namespace pattern
gcx logs series -d <uid> -M '{namespace=~"kube-.*"}'
```

### Regex Not Match: `!~`

Exclude labels matching a regular expression:

```bash
# Exclude test namespaces
gcx logs series -d <uid> -M '{namespace!~".*-test"}'

# Exclude debug and temp jobs
gcx logs series -d <uid> -M '{job!~"debug|temp"}'
```

## Common Patterns

### Match Single Label

```bash
# Find all streams with specific job
gcx logs series -d <uid> -M '{job="varlogs"}'

# Find all streams in namespace
gcx logs series -d <uid> -M '{namespace="production"}'
```

### Match Multiple Labels (AND)

All labels must match:

```bash
# Job AND namespace
gcx logs series -d <uid> -M '{job="varlogs", namespace="default"}'

# Three labels
gcx logs series -d <uid> -M '{job="api", namespace="production", environment="prod"}'
```

### Match Multiple Selectors (OR)

Use multiple `-M` flags for OR logic:

```bash
# Job A OR Job B
gcx logs series -d <uid> -M '{job="varlogs"}' -M '{job="systemlogs"}'

# Different namespaces
gcx logs series -d <uid> -M '{namespace="prod"}' -M '{namespace="staging"}'
```

### Regex for Multiple Values

```bash
# Match multiple jobs with regex
gcx logs series -d <uid> -M '{job=~"app-.*"}'

# Match containers with prefix
gcx logs series -d <uid> -M '{container_name=~"prometheus.*", component="server"}'
```

### Exclude Patterns

```bash
# Exclude test environments
gcx logs series -d <uid> -M '{namespace!~".*-test"}'

# Production only, exclude debug
gcx logs series -d <uid> -M '{environment="production", job!="debug"}'
```

## Real-World Examples

### Find Application Logs

```bash
# All logs for myapp
gcx logs series -d <uid> -M '{app="myapp"}'

# Myapp in production
gcx logs series -d <uid> -M '{app="myapp", environment="production"}'

# Myapp, exclude debug logs
gcx logs series -d <uid> -M '{app="myapp", level!="debug"}'
```

### Find Container Logs

```bash
# Specific container
gcx logs series -d <uid> -M '{container_name="nginx"}'

# All containers in pod
gcx logs series -d <uid> -M '{pod_name="web-server-abc123"}'

# Containers matching pattern
gcx logs series -d <uid> -M '{container_name=~"nginx.*"}'
```

### Find Kubernetes Logs

```bash
# All logs in namespace
gcx logs series -d <uid> -M '{namespace="kube-system"}'

# Specific deployment
gcx logs series -d <uid> -M '{namespace="default", deployment="api-server"}'

# All namespaces except system
gcx logs series -d <uid> -M '{namespace!~"kube-.*"}'
```

### Find Service Logs

```bash
# Logs from specific service
gcx logs series -d <uid> -M '{service="api"}'

# Service in specific cluster
gcx logs series -d <uid> -M '{service="api", cluster="us-west-1"}'

# Multiple services (OR logic)
gcx logs series -d <uid> -M '{service="api"}' -M '{service="worker"}'
```

## Shell Quoting

Always use single quotes around the selector to prevent shell interpretation:

```bash
# ✅ Correct - single quotes outside
gcx logs series -d <uid> -M '{name="value", cluster="prod"}'

# ❌ Wrong - shell interprets quotes
gcx logs series -d <uid> -M {name="value"}

# ❌ Wrong - double quotes outside cause parsing errors
gcx logs series -d <uid> -M "{name='value'}"
```

## Limitations

The `series` command supports **label selectors only**, not full LogQL features:

### ✅ Supported (Label Selectors)

- Exact match: `{job="varlogs"}`
- Regex match: `{job=~"app.*"}`
- Not equal: `{job!="debug"}`
- Regex not match: `{job!~"test.*"}`
- Multiple labels: `{job="api", namespace="prod"}`

### ❌ Not Supported (Query Features)

- Log filters: `{job="varlogs"} |= "error"` (not supported)
- Parser stages: `{job="varlogs"} | json` (not supported)
- Line filters: `{job="varlogs"} |~ "error.*"` (not supported)
- Metrics: `rate({job="varlogs"}[5m])` (not supported)

For these advanced features, use `gcx logs query <uid> '<logql>'` to run full LogQL queries against a Loki datasource.

## Regex Syntax

Loki uses [RE2 regex syntax](https://github.com/google/re2/wiki/Syntax). Common patterns:

```bash
# Start with
{job=~"app.*"}

# End with
{job=~".*-prod"}

# Contains
{job=~".*production.*"}

# Multiple options (OR)
{job=~"api|worker|scheduler"}

# Case insensitive (use (?i) flag)
{job=~"(?i)error.*"}

# Character class
{namespace=~"prod-[0-9]+"}
```

## Tips

1. **Start broad, then narrow**: Begin with a single label, then add more filters
   ```bash
   # Start
   gcx logs series -d <uid> -M '{job="varlogs"}'

   # Then narrow
   gcx logs series -d <uid> -M '{job="varlogs", namespace="prod"}'
   ```

2. **Use regex for exploration**: When you don't know exact values
   ```bash
   # Find all app-* jobs
   gcx logs series -d <uid> -M '{job=~"app-.*"}'
   ```

3. **Check label values first**: Use `labels` command to see available values
   ```bash
   # See what jobs exist
   gcx logs labels -d <uid> --label job

   # Then query specific job
   gcx logs series -d <uid> -M '{job="<value-from-above>"}'
   ```

4. **Use JSON output for large results**: Pipe to jq for filtering
   ```bash
   gcx logs series -d <uid> -M '{namespace="prod"}' -o json | jq '.data[] | select(.job=="api")'
   ```

## See Also

- [Discovery Patterns](discovery-patterns.md) - Common workflows and use cases
- [Loki LogQL Documentation](https://grafana.com/docs/loki/latest/logql/) - Official LogQL documentation (for full query syntax)


<!-- ===== from gcx plugin skill: debug-with-grafana/references/query-patterns.md ===== -->
# Query Patterns (PromQL/LogQL)

# Query Patterns

Advanced patterns for querying Prometheus and Loki datasources with gcx.

## Datasource UID Resolution

**CRITICAL**: Always use datasource UID, never the name.

### Finding Datasource UIDs

```bash
# List all datasources
gcx datasources list

# Filter by type
gcx datasources list --type prometheus
gcx datasources list --type loki

# Get JSON for scripting
DS_UID=$(gcx datasources list --type prometheus -o json 2>/dev/null | \
  python3 -c "import json,sys; print(json.load(sys.stdin)['datasources'][0]['uid'])")
```

### Setting Default Datasource

Avoid repeating the datasource UID argument:

```bash
# Set default Prometheus datasource
gcx config set contexts.mystack.default-prometheus-datasource <uid>

# Set default Loki datasource
gcx config set contexts.mystack.default-loki-datasource <uid>

# Now queries work without specifying a UID
gcx metrics query 'up'
gcx logs query '{job="varlogs"}'
```

## Prometheus Query Patterns

### Instant Queries

Query current values, or at a specific point in time with `--time`:

```bash
# Current uptime for all targets
gcx metrics query -d <uid> 'up'

# CPU usage by job
gcx metrics query -d <uid> 'avg by(job) (rate(cpu_usage_seconds[5m]))'

# Memory usage with threshold
gcx metrics query -d <uid> 'node_memory_MemAvailable_bytes < 1000000000'

# Instant query at a specific timestamp (mutually exclusive with --from/--to/--since)
gcx metrics query -d <uid> 'rate(http_requests_total[5m])' --time 2026-05-14T12:00:00Z
gcx metrics query -d <uid> 'up' --time now-1h
```

**Do not use `--time` with over-time aggregations** (`increase()`, `max_over_time()`, `avg_over_time()`, etc.) where the window defines the answer. Use `--from`/`--to` instead so you can see the full series and aggregate with `sum by (label)` — using `count ... > 0` on an instant result loses the magnitude.

### Range Queries

Query over time periods:

```bash
# HTTP request rate over last hour
gcx metrics query -d <uid> 'rate(http_requests_total[5m])' \
  --from now-1h --to now --step 1m

# CPU usage for specific time period
gcx metrics query -d <uid> 'avg(cpu_usage)' \
  --from 2026-03-01T00:00:00Z --to 2026-03-01T12:00:00Z --step 5m

# Disk usage over last 24 hours
gcx metrics query -d <uid> 'disk_used_percent' \
  --from now-24h --to now --step 15m
```

### Time Range Formats

gcx supports multiple time formats:

```bash
# Relative time (recommended for most cases)
--from now-1h --to now
--from now-24h --to now-1h
--from now-7d --to now

# RFC3339 timestamps
--from 2026-03-01T00:00:00Z --to 2026-03-01T12:00:00Z

# Unix timestamps
--from 1709280000 --to 1709366400

# Instant query at a specific moment (omits --from/--to/--since)
--time 2026-03-01T12:00:00Z
--time now-1h
```

### Valid vs Invalid Time Expressions

```bash
# Valid relative expressions
--from now-6h --to now
--from now-1h --to now-30m
--step 5m
--step 300s

# Valid absolute timestamp
--from 2026-03-01T00:00:00Z

# INVALID — cannot chain subtractions
--from now-6h-1m     # Use now-361m instead

# INVALID — step needs a unit suffix
--step 300           # Use --step 300s or --step 5m
```

### Step Interval

Choose step based on time range:

```bash
# Short ranges: 1-5 second steps
gcx metrics query -d <uid> 'rate(requests[1m])' \
  --from now-5m --to now --step 1s

# Medium ranges: 1-5 minute steps
gcx metrics query -d <uid> 'rate(requests[5m])' \
  --from now-6h --to now --step 1m

# Long ranges: 15-60 minute steps
gcx metrics query -d <uid> 'rate(requests[1h])' \
  --from now-7d --to now --step 1h
```

**Rule of thumb**: Step should be ~1/100th of total range for smooth charts.

### Aggregation Patterns

```bash
# Sum across all instances
gcx metrics query -d <uid> 'sum(http_requests_total)'

# Average by label
gcx metrics query -d <uid> 'avg by(job) (cpu_usage)'

# Top 5 by value
gcx metrics query -d <uid> 'topk(5, http_requests_total)'

# 95th percentile
gcx metrics query -d <uid> 'histogram_quantile(0.95, rate(http_request_duration_seconds_bucket[5m]))'
```

### Combining with Graph

```bash
# Line chart (default) — pass -o graph directly to the query command
gcx metrics query -d <uid> 'rate(http_requests_total[5m])' \
  --from now-1h --to now --step 1m -o graph

# Instant query as graph
gcx metrics query -d <uid> 'up' -o graph

# Range query as graph
gcx metrics query -d <uid> 'cpu_usage' --from now-6h --to now --step 5m -o graph
```

## Loki Query Patterns

### Log Stream Selectors

Basic log filtering:

```bash
# All logs from a job
gcx logs query -d <loki-uid> '{job="varlogs"}'

# Multiple labels (AND)
gcx logs query -d <loki-uid> '{job="varlogs",level="error"}'

# Regex matching
gcx logs query -d <loki-uid> '{job=~"mysql.*",level!="debug"}'

# Exclude specific values
gcx logs query -d <loki-uid> '{namespace="production",pod!~"test.*"}'
```

### Log Stream Operators

```bash
# Contains text
gcx logs query -d <loki-uid> '{job="varlogs"} |= "error"'

# Doesn't contain text
gcx logs query -d <loki-uid> '{job="varlogs"} != "debug"'

# Regex match in log line
gcx logs query -d <loki-uid> '{job="varlogs"} |~ "error|exception"'

# JSON parsing
gcx logs query -d <loki-uid> '{job="varlogs"} | json | level="error"'
```

### Log Range Queries

Query logs over time:

```bash
# Last hour of logs
gcx logs query -d <loki-uid> '{job="varlogs"}' \
  --from now-1h --to now

# Specific time range
gcx logs query -d <loki-uid> '{namespace="prod"}' \
  --from 2026-03-01T00:00:00Z --to 2026-03-01T12:00:00Z
```

### Log Metrics (Rate Queries)

Calculate metrics from logs:

```bash
# Log rate per second
gcx logs query -d <loki-uid> \
  'rate({job="varlogs"}[5m])' \
  --from now-1h --to now --step 1m

# Sum of log rates
gcx logs query -d <loki-uid> \
  'sum(rate({namespace="production"}[5m]))' \
  --from now-6h --to now --step 5m

# Count by level
gcx logs query -d <loki-uid> \
  'sum by(level) (rate({job="varlogs"} | json [5m]))' \
  --from now-1h --to now --step 1m
```

### Combining Loki with Graph

```bash
# Visualize log volume
gcx logs query -d <loki-uid> \
  'sum(rate({job="varlogs"}[5m]))' \
  --from now-6h --to now --step 5m -o graph

# Error rate over time
gcx logs query -d <loki-uid> \
  'sum(rate({job="app"} |= "error" [5m]))' \
  --from now-24h --to now --step 15m -o graph
```

## Prometheus Datasource Operations

### Exploring Metrics

```bash
# List all available labels
gcx metrics labels -d <uid>

# Get values for specific label
gcx metrics labels -d <uid> --label job
gcx metrics labels -d <uid> --label instance

# Get metric metadata
gcx metrics metadata -d <uid>
gcx metrics metadata -d <uid> --metric http_requests_total

# Check scrape targets via up metric
gcx metrics query -d <uid> 'up'
```

### Discovery Workflow

1. Find interesting labels:
```bash
gcx metrics labels -d <uid>
```

2. Get values for label:
```bash
gcx metrics labels -d <uid> --label job
```

3. Query specific job:
```bash
gcx metrics query -d <uid> 'up{job="prometheus"}'
```

4. Explore available metrics for that job:
```bash
gcx metrics metadata -d <uid> | grep -i <keyword>
```

## Loki Datasource Operations

### Exploring Log Streams

```bash
# List all available labels
gcx logs labels -d <loki-uid>

# Get values for specific label
gcx logs labels -d <loki-uid> --label job
gcx logs labels -d <loki-uid> --label namespace

# Find series matching selectors
gcx logs series -d <loki-uid> -M '{job="varlogs"}'
gcx logs series -d <loki-uid> -M '{namespace="production"}' -M '{level="error"}'
```

### Discovery Workflow

1. Find available labels:
```bash
gcx logs labels -d <loki-uid>
```

2. Get values for interesting labels:
```bash
gcx logs labels -d <loki-uid> --label job
gcx logs labels -d <loki-uid> --label namespace
```

3. Find series combinations:
```bash
gcx logs series -d <loki-uid> -M '{job="varlogs"}'
```

4. Query specific stream:
```bash
gcx logs query -d <loki-uid> '{job="varlogs",namespace="prod"}'
```

## Output Formats

### Table Format (Default)

For Prometheus queries, shows metric values in a table:

```bash
gcx metrics query -d <uid> 'up'
# Output:
# METRIC    VALUE  TIMESTAMP
# up{...}   1      2026-03-03T12:00:00Z
```

For Loki queries, shows raw log lines:

```bash
gcx logs query -d <loki-uid> '{job="varlogs"}' --from now-5m --to now
# Output:
# ts=2026-03-06T10:30:00Z level=info msg="request completed" status=200
# ts=2026-03-06T10:30:01Z level=error msg="connection refused"
```

### Wide Format (Loki only)

Shows all labels plus the log line:

```bash
gcx logs query -d <loki-uid> '{job="varlogs"}' --from now-5m --to now -o wide
# Output:
# CLUSTER        DETECTED_LEVEL  JOB       NAMESPACE  POD          LINE
# dev-eu-west-2  info            varlogs   prod       app-abc123   ts=2026-03-06T10:30:00Z...
# dev-eu-west-2  error           varlogs   prod       app-abc123   ts=2026-03-06T10:30:01Z...
```

### JSON Format

Machine-readable for scripting:

```bash
gcx metrics query -d <uid> 'up' -o json
```

JSON structure:
```json
{
  "status": "success",
  "data": {
    "resultType": "vector",
    "result": [
      {
        "metric": {"__name__": "up", "job": "prometheus"},
        "value": [1709467200, "1"]
      }
    ]
  }
}
```

### YAML Format

```bash
gcx metrics query -d <uid> 'up' -o yaml
```

### Field Selection

Use `--json` to select fields without external tools:

```bash
# Discover available fields
gcx metrics query -d <uid> 'up' --json list

# Select specific fields
gcx metrics query -d <uid> 'up' --json metric,value

# For complex filtering, pipe to python3 (jq may not be installed)
gcx metrics query -d <uid> 'up' -o json 2>/dev/null | \
  python3 -c "import json,sys; data=json.load(sys.stdin); print(len(data['data']['result']))"
```

> **Piping caution**: Never use `2>&1` when piping gcx JSON output — gcx writes
> hints to stderr that break JSON parsers. Use `2>/dev/null` instead.

## Scripting Patterns

### Automated Monitoring

```bash
#!/bin/bash
DS_UID=$(gcx datasources list --type prometheus -o json 2>/dev/null | \
  python3 -c "import json,sys; print(json.load(sys.stdin)['datasources'][0]['uid'])")

# Check if service is up
UP=$(gcx metrics query -d $DS_UID 'up{job="critical-service"}' -o json 2>/dev/null | \
     python3 -c "import json,sys; print(json.load(sys.stdin)['data']['result'][0]['value'][1])")

if [ "$UP" != "1" ]; then
  echo "ALERT: critical-service is down!"
  exit 1
fi
```

### Batch Queries

```bash
#!/bin/bash
DS_UID="<your-datasource-uid>"

QUERIES=(
  "up"
  "rate(http_requests_total[5m])"
  "node_memory_MemAvailable_bytes"
)

for query in "${QUERIES[@]}"; do
  echo "Query: $query"
  gcx metrics query -d $DS_UID "$query" --from now-5m --to now -o graph
  echo "---"
done
```

### Exporting Data

```bash
# Export query results to file
gcx metrics query -d <uid> 'cpu_usage' --from now-24h --to now --step 1m -o json > cpu-data.json

# Convert to CSV
gcx metrics query -d <uid> 'up' -o json 2>/dev/null | \
  python3 -c "import json,sys,csv; w=csv.writer(sys.stdout); data=json.load(sys.stdin); [w.writerow([r['metric'].get('job',''),r['value'][0],r['value'][1]]) for r in data['data']['result']]" > results.csv
```

## Performance Tips

### Query Optimization

1. **Use specific label filters**: More specific = faster queries
```bash
# Slow
gcx metrics query -d <uid> 'http_requests_total'

# Fast
gcx metrics query -d <uid> 'http_requests_total{job="api",status="200"}'
```

2. **Choose appropriate range selectors**:
```bash
# For rate queries, match range to step
gcx metrics query -d <uid> 'rate(requests[5m])' --step 5m

# Don't use huge ranges for instant queries
gcx metrics query -d <uid> 'rate(requests[5m])'  # Good
gcx metrics query -d <uid> 'rate(requests[1h])'  # Usually unnecessary
```

3. **Limit time ranges**:
```bash
# Query only what you need
gcx metrics query -d <uid> 'up' --from now-1h --to now  # Good
gcx metrics query -d <uid> 'up' --from now-30d --to now  # Slow
```

### Loki Performance

1. **Use indexed labels for filtering**:
```bash
# Fast (uses indexed labels)
gcx logs query -d <loki-uid> '{job="varlogs",namespace="prod"}'

# Slow (line filter, not indexed)
gcx logs query -d <loki-uid> '{job="varlogs"} |= "namespace:prod"'
```

2. **Limit log queries**:
```bash
# The default limit is 1000 lines
# For production, consider increasing or narrowing time range
gcx logs query -d <loki-uid> '{job="varlogs"}' --from now-5m --to now
```

### Querying at Scale

Loki metric queries (`rate()`, `count_over_time()`, etc.) produce one series per unique label combination. At scale this hits series limits (default 20K). Always aggregate:

```bash
# BAD — one series per pod/namespace/level/... combination
gcx logs query -d <loki-uid> 'count_over_time({job="app"} [5m])'

# GOOD — aggregate down to what you need
gcx logs query -d <loki-uid> 'sum(count_over_time({job="app"} [5m]))'
gcx logs query -d <loki-uid> 'sum by(level) (count_over_time({job="app"} | json [5m]))'
gcx logs query -d <loki-uid> 'topk(10, sum by(pod) (rate({job="app"} [5m])))'
```

Rule of thumb: if your query uses `rate()`, `count_over_time()`, or `bytes_over_time()`, wrap it with `sum()`, `sum by(label)`, or `topk()`.

### Counting requests across distributed services

A single HTTP request typically produces one log line at *every* service it
traverses (gateway, upstream, backend). Using a label selector that matches
all of them double- or triple-counts the same request.

**Symptom**: counts look ~2-3x what the rest of the evidence (dashboards,
metrics, traces) suggests.

**Wrong** (counts every hop):
```bash
gcx logs query -d <loki-uid> \
  'sum(count_over_time({job=~".+"} | json | path="/api/<endpoint>" | status >= 500 [6h]))'
```

**Right** — scope the label selector to the *backend services that own the
request*, not the gateway / proxy / load balancer:
```bash
gcx logs query -d <loki-uid> \
  'sum(count_over_time({job=~"<backend-svc-a>|<backend-svc-b>"} | json | __error__="" | path="/api/<endpoint>" | status >= 500 [6h]))'
```

How to identify the backend services for a path:
- Look at a representative trace with `gcx traces get <id> --llm -o json` and pick
  the service where the actual error (`status: error`) originates, plus its
  immediate caller.
- Or use `gcx logs labels -d <uid> -l job` to enumerate jobs, then exclude
  obvious gateway/proxy names (anything that just forwards — e.g. `webapp`,
  `api-gateway`, `envoy`, `nginx`).

Alternative: deduplicate by `trace_id` if the logs contain it:
```bash
gcx logs query -d <loki-uid> \
  'count(count by (trace_id) (rate({job=~".+"} | json | path="/api/<endpoint>" | status >= 500 [6h])))'
```

Always include `| __error__=""` after `| json` to drop lines that failed to
parse, otherwise the parser stage silently keeps them and they pollute the
count.

### Stream Labels vs Extracted Labels

Loki has two kinds of labels — confusing them causes silent failures:

| | Stream labels | Extracted labels |
|---|---|---|
| Set by | Log ingestion config | Parser stages (`| json`, `| logfmt`) |
| Used in | Stream selector `{job="app"}` | Filter expressions after `|` |
| Indexed | Yes (fast) | No (line-by-line scan) |
| Available | Always | Only after parser stage |

Common mistakes:
- Filtering extracted labels in `{}` — fails silently: `{namespace="prod", pod="app-123"}` won't work if `pod` is extracted, not a stream label
- Using `label_format` to rename extracted fields before they're parsed — add the parser stage first
- Assuming a field visible in Grafana Explore is a stream label — check with `gcx logs labels -d <uid>` (only shows stream labels)

## Common Patterns

### Health Check

```bash
# Check if services are up
gcx metrics query -d <uid> 'up{job="critical-service"}' | grep "1"
```

### Error Rate

```bash
# HTTP error rate
gcx metrics query -d <uid> 'rate(http_requests_total{status=~"5.."}[5m])' \
  --from now-1h --to now --step 1m -o graph
```

### Resource Usage

```bash
# Memory usage by pod
gcx metrics query -d <uid> 'container_memory_usage_bytes{namespace="production"}' -o graph
```

### Log Analysis

```bash
# Count errors in last hour
gcx logs query -d <loki-uid> \
  'count_over_time({job="app"} |= "error" [1h])'
```

### Comparison Queries

```bash
# Compare current vs 24h ago — use --time for instant snapshots, not range queries
gcx metrics query -d <uid> 'rate(requests[5m])' --time now -o json > now.json
gcx metrics query -d <uid> 'rate(requests[5m])' --time now-24h -o json > yesterday.json
```

## Tempo / TraceQL Patterns

For TraceQL query syntax, `traces query` vs `traces get`, attribute scoping
rules, and common trace search patterns, see
[`traceql-patterns.md`](traceql-patterns.md).


<!-- ===== from gcx plugin skill: debug-with-grafana/references/traceql-patterns.md ===== -->
# TraceQL Patterns

# TraceQL Patterns

Workflow and query patterns for Tempo trace search using gcx.

## Commands

| Command | Purpose | Positional arg |
|---------|---------|----------------|
| `gcx traces query [TRACEQL]` | Search traces by TraceQL expression | TraceQL expression |
| `gcx traces get TRACE_ID --llm -o json` | Fetch a single trace by ID in LLM-friendly format | Trace ID (required) |
| `gcx traces labels` | List label names | None |
| `gcx traces tags -l TAG --llm -o json` | List tag values in compact LLM-friendly format | None |

All commands accept `-d <uid>` for the Tempo datasource UID. `search` is an
alias for `query`. There are no `--tag` or `--service` flags — use TraceQL
expressions instead.

## Workflow: discover → search → get

### 1. Discover available tags

Start by listing tags, then inspect values for the ones that scope the problem.

```bash
gcx traces labels -d <tempo-uid>
# For agent workflows, prefer compact LLM-friendly tag-value output.
gcx traces tags -d <tempo-uid> -l resource.service.name --llm -o json
gcx traces tags -d <tempo-uid> -l span.http.status_code --llm -o json
```

> **Common mistake**: `-l service.name` will fail — Tempo parses the dot as an
> identifier boundary. Always fully qualify: `-l resource.service.name`.
> Use `--scope resource` to filter labels by scope.

### 2. Search for traces

Build a scoped TraceQL query using the tag values you discovered. Scope as
tightly as possible — start with `resource.service.name` and add filters.

```bash
# Find error traces for a service
gcx traces query -d <tempo-uid> \
  '{ resource.service.name = "<service>" && status = error }' \
  --from now-1h --to now

# Find slow traces
gcx traces query -d <tempo-uid> \
  '{ resource.service.name = "<service>" && duration > 1s }' \
  --from now-1h --to now

# Filter by span name
gcx traces query -d <tempo-uid> \
  '{ resource.service.name = "<service>" && name = "GET /api/users" }' \
  --from now-1h --to now

# Filter by HTTP status
gcx traces query -d <tempo-uid> \
  '{ resource.service.name = "<service>" && span.http.status_code >= 500 }' \
  --from now-1h --to now

# Filter by root span service name
gcx traces query -d <tempo-uid> \
  '{ trace:rootService = "<service>" }' \
  --from now-1h --to now
```

If a query fails, go back to `traces labels` and check `--help` instead of
guessing further.

### 3. Get a specific trace

Once you have a trace ID from search results or from a log `trace_id` field,
use Tempo's LLM-friendly trace encoding for any agent analysis:

```bash
gcx traces get -d <tempo-uid> <trace-id> --llm -o json
```

Do not fetch the default OTLP-shaped trace and manually compact it for LLM
consumption. Omit `--llm` only if the user explicitly needs raw OTLP/Tempo trace JSON for
schema debugging, export, or byte-for-byte comparison.

The trace ID is a positional argument — do not use `--trace-id` (it doesn't
exist).

## Attribute scoping rules

Tempo requires scoped attribute names. Unscoped dotted names cause parse errors.

**Custom attributes** use dot syntax:
- `resource.service.name`, `resource.k8s.namespace.name`
- `span.http.status_code`, `span.http.route`, `span.db.system`

**Intrinsics** use unscoped shorthand or colon syntax:

| Intrinsic | Type | Notes |
|-----------|------|-------|
| `name` / `span:name` | string | span operation name |
| `duration` / `span:duration` | duration | span duration |
| `status` / `span:status` | enum | `error`, `ok`, or `unset` |
| `kind` / `span:kind` | enum | `server`, `client`, `producer`, `consumer`, `internal` |
| `trace:rootName` | string | name of the root span |
| `trace:rootService` | string | service name of the root span |
| `trace:duration` | duration | end-to-end trace duration |

```bash
# WRONG — unscoped custom attribute
gcx traces query -d <tempo-uid> '{ service.name = "api" }'

# CORRECT — resource-scoped
gcx traces query -d <tempo-uid> '{ resource.service.name = "api" }'

# WRONG — these identifiers don't exist
gcx traces query -d <tempo-uid> '{ rootServiceName = "api" }'

# CORRECT — trace-scoped intrinsic
gcx traces query -d <tempo-uid> '{ trace:rootService = "api" }'
```
