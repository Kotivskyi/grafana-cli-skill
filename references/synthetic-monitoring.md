> **Reference doc — read on demand.** Vendored and consolidated from the
> [grafana/gcx](https://github.com/grafana/gcx) Claude plugin. This file is NOT a
> skill; it loads only when the `grafana-cli` skill points you here.
>
> Check status, investigate failing checks, and manage Synthetic Monitoring checks.

# Synthetic Monitoring


<!-- ===== from gcx plugin skill: synth-check-status/SKILL.md ===== -->
# Synthetic Monitoring — Check Status


# Synthetic Monitoring Check Status

View check health, status, and timelines. Concise and direct — experienced operators need actionable status, not hand-holding.

## Core Principles

1. Use gcx commands exclusively — do not call APIs directly
2. Trust the user's expertise — no excessive explanation
3. Use `-o json` for agent processing, default format for user display
4. Show graph visualizations for time-series data

## Workflow

### Step 1: List All Checks

Always start with the full check inventory:

```bash
gcx synthetic-monitoring checks list
```

Output columns: ID, JOB, TARGET, TYPE. Identify the check(s) the user is asking about.

If the user specifies a check name or target, filter after listing:
```bash
gcx synthetic-monitoring checks list -o json | jq '.[] | select(.spec.job == "my-check")'
```

### Step 2: Show Status

For all checks (overview):
```bash
gcx synthetic-monitoring checks status
```

For a specific check:
```bash
gcx synthetic-monitoring checks status <ID>
```

Output columns: ID, JOB, SUCCESS%, STATUS, PROBES_UP.

**Status interpretation:**
- `OK` — success rate >= 50%; check is healthy
- `FAILING` — success rate < 50%; more than half of probes failing; route to synth-investigate-check for deeper analysis
- `NODATA` — no Prometheus data; check may be disabled or datasource misconfigured

### Step 3: Conditional Timeline

Show timeline when:
- User asks about trends or history
- Any check shows `FAILING` status

With a duration shorthand:
```bash
gcx synthetic-monitoring checks timeline <ID> --since <duration>
```

With an explicit time range:
```bash
gcx synthetic-monitoring checks timeline <ID> --from <start> --to <end>
```

Examples:
```bash
gcx synthetic-monitoring checks timeline 42 --since 1h
gcx synthetic-monitoring checks timeline 42 --since 6h
gcx synthetic-monitoring checks timeline 42 --from now-24h --to now
gcx synthetic-monitoring checks timeline 42 --from 2026-01-01T00:00:00Z --to 2026-01-02T00:00:00Z
```

Note: `--since` and `--from`/`--to` are mutually exclusive. Use one or the other.

**Timeline pattern interpretation:**
- Flat line at 1.0 — healthy; all probes succeeding consistently
- Drops to 0.0 — probe-level failures; investigate with synth-investigate-check
- Intermittent spikes to 0 — flapping; transient failures or timeout issues
- Gradual decline — degrading target or increasing probe timeouts

### Step 4: Routing and Next Actions

After presenting status:

- If any check is `FAILING`: suggest `synth-investigate-check` for per-probe breakdown, failure mode classification, and PromQL deep-dive
- If any check is `NODATA`: note that no Prometheus data is available; suggest checking if the check is enabled and verifying datasource configuration
- If user wants to create, update, or delete checks: route to `synth-manage-checks`

## Output Format

For status overview (all checks healthy):
```
Checks: <N> total, <N> OK, <N> FAILING, <N> NODATA

[Table from gcx synthetic-monitoring checks status]

All checks healthy.
```

For status with FAILING checks:
```
Checks: <N> total, <N> OK, <N> FAILING, <N> NODATA

[Table from gcx synthetic-monitoring checks status]

FAILING checks:
- <ID> <JOB> (<TARGET>) — <SUCCESS%> success, <PROBES_UP> probes up

[Timeline graph if shown]

For per-probe breakdown and failure diagnosis, use synth-investigate-check.
```

For a specific check with timeline:
```
Check: <ID> <JOB> (<TARGET>) [<TYPE>]
Status: <OK|FAILING|NODATA>
Success: <SUCCESS%>
Probes up: <PROBES_UP>

[Timeline graph]

Timeline pattern: <flat/drops/intermittent/declining>
```

For NODATA checks:
```
Check: <ID> <JOB> (<TARGET>)
Status: NODATA — no Prometheus metrics available.

Possible causes:
- Check is disabled (spec.enabled: false)
- Synthetic Monitoring datasource not configured
- Metrics not yet available (newly created check)

Verify: gcx synthetic-monitoring checks status <ID> -o json | jq '.spec.enabled'
```

## Error Handling

- **`gcx synthetic-monitoring checks list` returns empty**: No checks configured in this context. Verify the gcx context with `gcx config view`.
- **`gcx synthetic-monitoring checks status <ID>` fails with "not found"**: Confirm the ID from `gcx synthetic-monitoring checks list`. IDs are numeric.
- **`gcx synthetic-monitoring checks timeline <ID>` fails**: Verify the ID exists and that the check has been running long enough to have data. New checks may show no timeline data.
- **`--since` and `--from`/`--to` both provided**: These flags are mutually exclusive. Use one or the other.
- **Timeline shows no data for the selected range**: Try a longer duration (e.g., `--since 24h` instead of `--since 1h`). The check may have been created recently.
- **Context not set**: Run `gcx config view` to verify the active context. If multiple contexts exist and none specified, ask the user which to use.


<!-- ===== from gcx plugin skill: synth-investigate-check/SKILL.md ===== -->
# Synthetic Monitoring — Investigate Check


# Synthetic Check Investigator

Investigate Synthetic Monitoring check failures by triaging probe data, classifying failure scope, and identifying root cause. Experienced operators need actionable diagnosis, not hand-holding.

## Core Principles

1. Use gcx commands — do not call Grafana APIs directly
2. Trust the user's expertise — skip background explanations
3. Use `-o json` for agent processing, default format for user display
4. Show timeline graphs for time-series data — they communicate trends faster than text
5. Collect errors; report them at the end, not interleaved in workflow steps

## Prerequisites

gcx configured with an active context and appropriate permissions.

## Investigation Workflow

### Step 1: Get Check Status (with early exit)

```bash
gcx synthetic-monitoring checks status <ID>
```

If the user provided a name instead of ID, list first:
```bash
gcx synthetic-monitoring checks list -o json | jq -r '.[] | select(.job | test("<name>"; "i")) | [.id, .job, .target, .type] | @tsv'
```

**Early exit — OK:** Check success rate >= 50% across all probes.
Report: "Check `<job>` is healthy. Success rate: <rate>%. <probe_count> probes up."
Stop unless the user asks for more.

**Early exit — NODATA:** No Prometheus metrics available.
1. Get check config to verify `enabled: true` (`gcx synthetic-monitoring checks get <ID> -o json | jq .spec.enabled`)
2. If disabled: report "Check is disabled — no metrics will appear until it is re-enabled."
3. If enabled: report "No metrics found. Check datasource config or whether the SM stack is healthy."
Stop after reporting.

### Step 2: Get Check Configuration

```bash
gcx synthetic-monitoring checks get <ID> -o json
```

Extract: job name, target, check type (http/ping/dns/tcp/traceroute), probe list, frequency, timeout, alertSensitivity, enabled flag.

For HTTP checks also note: any assertion settings, TLS config, expected status codes.

### Step 3: Timeline Triage

```bash
gcx synthetic-monitoring checks timeline <ID> --from now-1h --to now
```

Show the graph output to the user. Then analyze the pattern:

| Pattern | Classification |
|---------|---------------|
| All probes at 0 (or near 0) | Target down |
| Subset of probes at 0, others healthy | Regional / network |
| Intermittent drops across multiple probes | Flapping / timeout |
| All probes drop at a specific point in time | Sudden onset — possible deployment or config change |
| Gradual decline | Degradation — timeout drift or resource exhaustion |

Use a longer window if the failure started more than 1h ago:
```bash
gcx synthetic-monitoring checks timeline <ID> --from now-6h --to now
```

### Step 4: Classify Failure Scope and Map Probes

Get the probe list for geographic mapping:
```bash
gcx synthetic-monitoring probes list -o json
```

Cross-reference probe IDs from the check config against probe regions. Map failing probes to their regions.

**All probes failing:** Target/service issue — likely target down, SSL error, or DNS failure.

**Subset of probes failing:** Regional or network issue. Note which regions are affected:
- Single region → ISP/CDN routing issue or regional outage
- Multiple contiguous regions → CDN edge or routing policy issue
- Probe-specific → private probe infra issue (if using private probes)

**Intermittent failures:** Flapping. Consider: rate limiting, timeout too tight, flaky connectivity.

### Step 5: Per-Probe Breakdown via PromQL (when datasource is available)

Resolve datasource UID if not already known:
```bash
gcx datasources list --type prometheus
```

Run per-probe success rate to pinpoint failing probes:
```bash
gcx metrics query <datasource-uid> \
  'avg by (probe) (probe_success{job="<job>",instance="<target>"})' \
  --from now-1h --to now --step 1m -o json
```

Show as graph for the user:
```bash
gcx metrics query <datasource-uid> \
  'avg by (probe) (probe_success{job="<job>",instance="<target>"})' \
  --from now-1h --to now --step 1m -o graph
```

For HTTP checks, also run HTTP phase latency to locate where time is spent:
```bash
gcx metrics query <datasource-uid> \
  'avg by (phase) (probe_http_duration_seconds{job="<job>",instance="<target>"})' \
  --from now-1h --to now --step 1m -o graph
```

For SSL/TLS failures or near-expiry concerns:
```bash
gcx metrics query <datasource-uid> \
  '(probe_ssl_earliest_cert_expiry{job="<job>",instance="<target>"} - time()) / 86400' \
  --from now-1h --to now --step 5m -o json
```

See `references/sm-promql-patterns.md` for full PromQL pattern library.

### Step 6: Classify Failure Mode

Cross-reference signals against `references/failure-modes.md` to select the most likely failure mode:

1. All probes failing + HTTP non-2xx or connection refused → **Target down**
2. Subset of probes failing → **Regional/CDN**
3. TLS handshake error or cert expiry < 14 days → **SSL/TLS**
4. DNS resolution errors across probes → **DNS resolution**
5. All probes timing out, phase latency high in `connect` or `tls` → **Timeout**
6. Probes reaching target but assertion fails (status code, body match) → **Content/assertion**
7. Single private probe failing, public probes healthy → **Private probe infra**
8. HTTP 429 responses, intermittent failures with backoff pattern → **Rate limiting**

### Step 7: Diagnosis and Next Actions

Synthesize findings into an actionable report (see Output Format below).

Next actions depend on failure mode:
- **Target down**: Check service health, recent deployments, upstream dependencies
- **Regional/CDN**: Check CDN config, BGP routes, regional incidents for affected regions
- **SSL/TLS**: Renew cert if expiring; check intermediate chain; verify TLS config
- **DNS resolution**: Check DNS provider status, record TTLs, CNAME chains
- **Timeout**: Increase check timeout (must stay < frequency); investigate latency spikes
- **Content/assertion**: Check if response body/status code changed due to a deployment
- **Private probe infra**: Check private probe agent health and connectivity
- **Rate limiting**: Reduce check frequency or add allowlist for SM probe IPs

If deeper investigation is needed (e.g., logs, infra repos), ask the user if they want to proceed.

If check config needs changes (probe selection, frequency, assertions), route to **synth-manage-checks**.

## Output Format

**Early exit (OK):**
```
Check: <job> (<target>)
Status: OK
Success rate: <rate>%
Probes up: <count>/<total>
```

**Early exit (NODATA):**
```
Check: <job> (<target>)
Status: NODATA
Enabled: <yes/no>
Next: <datasource check / re-enable instruction>
```

**Full investigation:**
```
Check: <job> (<target>)
Type: <http|ping|dns|tcp|traceroute>
Status: FAILING
Success rate: <rate>% (window: <from> – <to>)

[Timeline graph]

Failure classification: <Target down | Regional/CDN | SSL/TLS | DNS | Timeout | Content/assertion | Private probe infra | Rate limiting>

Affected probes: <count>/<total>
  - <probe-name> (<region>): failing since <time>
  - <probe-name> (<region>): intermittent

Onset: <time/duration or "unknown">

Diagnosis:
<2-4 sentences describing what the data shows and the most likely cause>

Next actions:
1. <action>
2. <action>
3. <action>
```

Use minimal formatting. Avoid excessive bold text. Trust the user to prioritize.

## Error Handling

- `gcx synthetic-monitoring checks status` returns no rows: check ID may be wrong — list all checks and confirm
- `gcx synthetic-monitoring probes list` fails: skip geographic mapping; classify probes by name where possible
- `gcx datasources {kind} query` fails with datasource error: note it, skip PromQL steps, classify using timeline data only
- Multiple checks match the search name: list all with IDs and targets, ask which to investigate
- Timeline returns no data for the window: widen to `--from now-6h --to now` before concluding NODATA


<!-- ===== from gcx plugin skill: synth-investigate-check/references/failure-modes.md ===== -->
# Failure Modes

# SM Check Failure Modes

Reference for classifying Synthetic Monitoring check failures. Cross-reference signals from probe timeline and PromQL metrics against the table below.

## Failure Mode Reference

| Failure Mode | Signals | Likely Cause | Next Action |
|---|---|---|---|
| **Target down** | All probes failing; HTTP connection refused or 5xx; `probe_success=0` across all probes | Service crash, deployment rollback needed, upstream dependency failure, firewall rule blocking SM probe IPs | Check service health endpoints; review recent deployments; verify SM probe IP allowlist |
| **Regional / CDN** | Subset of geographically clustered probes failing; other regions healthy; `probe_success=0` for affected regions only | CDN edge node outage; BGP routing issue; regional network partition; geo-based firewall rules | Check CDN status page for affected regions; review BGP routing tables; check geo-based ACLs |
| **SSL / TLS** | TLS handshake errors; `probe_ssl_earliest_cert_expiry` shows < 14 days; `probe_http_duration_seconds{phase="tls"}` elevated or absent | Expired or expiring certificate; missing intermediate CA in chain; TLS version/cipher mismatch; wrong SNI | Renew certificate; verify full chain including intermediates; check TLS min version config |
| **DNS resolution** | DNS error in probe response; `probe_success=0` with DNS timeout signal; all probes affected equally | DNS provider outage; record deleted or misconfigured; NXDOMAIN for target hostname; TTL expired during change | Check DNS provider status; verify A/CNAME records exist; check NS delegation; reduce TTL before changes |
| **Timeout** | Probes timing out before completing; `probe_http_duration_seconds{phase="connect"}` or `{phase="tls"}` near or exceeding timeout value; intermittent across probes | Check timeout too tight for endpoint latency; target responding slowly; network congestion; resource exhaustion on target | Increase check timeout (must be < frequency); investigate target latency; check resource metrics on target |
| **Content / assertion** | Probes reach target and get response; HTTP status code unexpected (e.g., 302, 403, 404); body assertion mismatch; `probe_success=0` despite connection succeeding | Application logic change; A/B test or feature flag changed response; authentication required; redirect loop | Compare current response to expected; check recent deployments; update assertion if intentional change |
| **Private probe infra** | Only private probes failing; public probes healthy; no pattern across regions | Private probe agent down or network-isolated; agent version mismatch; proxy/firewall between agent and target | Check private probe agent status (`gcx synthetic-monitoring probes list`); verify agent connectivity; check agent logs |
| **Rate limiting** | HTTP 429 responses; intermittent failures with apparent recovery; failures correlate with check frequency | Target rate-limiting SM probe IPs; check frequency too high for allowed request rate | Allowlist SM probe IPs on target; reduce check frequency; implement backoff or use `basicMetricsOnly: true` |

## Classification Decision Tree

```
All probes failing?
├─ YES → Check HTTP response code / connection error
│        ├─ Connection refused / timeout → Target down
│        ├─ TLS error / cert expiry <14d → SSL/TLS
│        ├─ DNS NXDOMAIN / timeout → DNS resolution
│        └─ HTTP 429 → Rate limiting
└─ NO → Subset failing?
         ├─ Geographic cluster → Regional/CDN
         ├─ Only private probes → Private probe infra
         └─ Intermittent all probes → Timeout or Flapping
              └─ Check phase latency → Timeout if connect/tls high

Probes reach target but probe_success=0?
└─ Content/assertion failure (status code or body mismatch)
```

## Key Metrics for Classification

- `probe_success` — binary pass/fail per probe
- `probe_http_status_code` — HTTP response code (4xx/5xx indicate assertion or target error)
- `probe_http_duration_seconds{phase}` — time per HTTP phase (dns, connect, tls, processing, transfer)
- `probe_ssl_earliest_cert_expiry` — Unix timestamp of earliest cert expiry; subtract `time()` and divide by 86400 for days remaining
- `probe_dns_lookup_time_seconds` — DNS resolution latency; high values suggest DNS issues


<!-- ===== from gcx plugin skill: synth-investigate-check/references/sm-promql-patterns.md ===== -->
# SM PromQL Patterns

# SM PromQL Patterns

PromQL query patterns for Synthetic Monitoring metrics. Run via:
```bash
gcx metrics query <datasource-uid> '<query>' --from <start> --to <end> --step <step>
```

Replace `<job>` with the check job name and `<instance>` with the check target (URL or hostname).

---

## probe_success Rate Over Time

Overall success rate across all probes (1 = pass, 0 = fail):
```promql
avg(probe_success{job="<job>",instance="<target>"})
```

Per-probe success rate (use to identify which probes are failing):
```promql
avg by (probe) (probe_success{job="<job>",instance="<target>"})
```

Success rate as a percentage over a 5-minute window:
```promql
100 * avg_over_time(probe_success{job="<job>",instance="<target>"}[5m])
```

Recommended step: `1m` for short windows (< 3h), `5m` for longer windows.

---

## HTTP Phase Latency

Time spent in each HTTP phase (dns, connect, tls, processing, transfer):
```promql
avg by (phase) (probe_http_duration_seconds{job="<job>",instance="<target>"})
```

Total HTTP request duration:
```promql
avg(probe_http_duration_seconds{job="<job>",instance="<target>",phase="transfer"})
+ avg(probe_http_duration_seconds{job="<job>",instance="<target>",phase="processing"})
+ avg(probe_http_duration_seconds{job="<job>",instance="<target>",phase="tls"})
+ avg(probe_http_duration_seconds{job="<job>",instance="<target>",phase="connect"})
+ avg(probe_http_duration_seconds{job="<job>",instance="<target>",phase="dns"})
```

Phase latency per probe (use to identify regional latency differences):
```promql
avg by (probe, phase) (probe_http_duration_seconds{job="<job>",instance="<target>"})
```

DNS resolution latency (use to identify DNS issues):
```promql
avg by (probe) (probe_http_duration_seconds{job="<job>",instance="<target>",phase="dns"})
```

TLS handshake latency (high values suggest cert chain or cipher negotiation issues):
```promql
avg by (probe) (probe_http_duration_seconds{job="<job>",instance="<target>",phase="tls"})
```

---

## SSL Certificate Expiry

Days until earliest certificate expiry (negative means already expired):
```promql
(probe_ssl_earliest_cert_expiry{job="<job>",instance="<target>"} - time()) / 86400
```

Alert threshold check — certs expiring within 14 days:
```promql
(probe_ssl_earliest_cert_expiry{job="<job>",instance="<target>"} - time()) / 86400 < 14
```

Per-probe cert expiry (use to detect inconsistent cert deployment across regions):
```promql
min by (probe) ((probe_ssl_earliest_cert_expiry{job="<job>",instance="<target>"} - time()) / 86400)
```

---

## Per-Probe Error Rates

Failure rate by probe (1 = always failing, 0 = always passing):
```promql
1 - avg by (probe) (probe_success{job="<job>",instance="<target>"})
```

Count of failed probe executions over 10-minute window:
```promql
count by (probe) (probe_success{job="<job>",instance="<target>"} == 0)
```

HTTP status codes by probe (identify 4xx/5xx patterns):
```promql
avg by (probe) (probe_http_status_code{job="<job>",instance="<target>"})
```

---

## Useful Filters

Filter by specific probe (use probe name from `gcx synthetic-monitoring probes list`):
```promql
probe_success{job="<job>",instance="<target>",probe="<probe-name>"}
```

Filter by multiple probes (regex):
```promql
probe_success{job="<job>",instance="<target>",probe=~"<probe1>|<probe2>"}
```

---

## Recommended Gcx Commands

Quick per-probe check (JSON for agent processing):
```bash
gcx metrics query <datasource-uid> \
  'avg by (probe) (probe_success{job="<job>",instance="<target>"})' \
  --from now-1h --to now --step 1m -o json
```

Graph for user display:
```bash
gcx metrics query <datasource-uid> \
  'avg by (probe) (probe_success{job="<job>",instance="<target>"})' \
  --from now-1h --to now --step 1m -o graph
```

Cert expiry check:
```bash
gcx metrics query <datasource-uid> \
  '(probe_ssl_earliest_cert_expiry{job="<job>",instance="<target>"} - time()) / 86400' \
  --from now-5m --to now --step 1m -o json
```


<!-- ===== from gcx plugin skill: synth-manage-checks/SKILL.md ===== -->
# Synthetic Monitoring — Manage Checks


# Synthetic Monitoring Check Manager

Manage SM checks using gcx. Experienced operators — no hand-holding.

## Core Principles

1. Use gcx commands; never call Grafana APIs directly (no curl, no HTTP calls)
2. Trust the user's expertise — no explanations of what SM or gcx is
3. Use `-o json` for agent processing; default table format for user display
4. Always dry-run before pushing: `--dry-run` first, actual push only on success
5. Probe names are case-sensitive — always copy-paste from `gcx synthetic-monitoring probes list`

## Workflow 1: Create New Check

### Step 1: Determine Check Type

Use the decision table in `references/check-types.md`:

| Target | Check Type |
|--------|------------|
| URL (`https://...`, `http://...`) | HTTP |
| Hostname or IP (no port) | Ping |
| Domain name (DNS lookup) | DNS |
| `host:port` | TCP |
| URL with routing path analysis | Traceroute |

If unsure, ask the user what they want to test (availability, DNS, port connectivity, routing).

### Step 2: List and Select Probes

```bash
gcx synthetic-monitoring probes list
```

Recommend at least 3 geographically distributed probes. Copy names exactly as shown — case-sensitive. Suggest probes across different continents or regions to provide meaningful coverage (e.g., one each from North America, Europe, Asia-Pacific).

### Step 3: Build YAML Definition

Use the template from `references/check-types.md` for the chosen type. Scaffold the file locally:

```yaml
apiVersion: syntheticmonitoring.ext.grafana.app/v1alpha1
kind: Check
metadata:
  name: <job-name>   # Non-numeric = create; numeric = update
spec:
  job: <job-name>
  target: <target>
  frequency: 60000    # milliseconds; 10000-120000 typical
  timeout: 10000      # milliseconds; must be < frequency
  enabled: true
  labels:
    environment: production
    team: platform
  probes:
    - Atlanta
    - Frankfurt
    - Singapore
  alertSensitivity: medium  # none, low, medium, high
  basicMetricsOnly: false   # true = fewer metrics, lower cardinality
  settings:
    http: {}   # Replace with type-specific settings
```

Configuration guidance:
- **frequency**: critical checks 10,000–60,000ms; standard checks 60,000–300,000ms
- **timeout**: must be strictly less than `frequency`; typically 5,000–30,000ms
- **alertSensitivity**: `high` = alert if >5% failing; `medium` = >10%; `low` = >25%; `none` = no alerts
- **basicMetricsOnly**: `true` reduces metric cardinality (fewer label dimensions); `false` emits full metrics

### Step 4: Create the Check

```bash
# Create from file
gcx synthetic-monitoring checks create -f <file.yaml>
```

After creation, verify with:
```bash
gcx synthetic-monitoring checks list
gcx synthetic-monitoring checks status <ID>
```

## Workflow 2: Update Existing Check

### Step 1: Pull Current Definition

Fetch the specific check:
```bash
# Get single check as YAML (use ID from list output)
gcx synthetic-monitoring checks get <ID> -o yaml > check-<ID>.yaml
```

### Step 2: Edit and Update

Edit the YAML file (the `metadata.name` will be the numeric ID). Modify only the fields that need changing.

```bash
# Update the check from file
gcx synthetic-monitoring checks update <ID> -f check-<ID>.yaml
```

## Workflow 3: GitOps Sync (Pull/Push)

List all checks, export to files, edit in source control, then update to apply:

```bash
# List all checks and export each to YAML
gcx synthetic-monitoring checks list -o yaml

# Get a specific check as YAML
gcx synthetic-monitoring checks get <ID> -o yaml > ./sm-checks/check-<ID>.yaml

# Edit files as needed, then update each changed file
gcx synthetic-monitoring checks update <ID> -f ./sm-checks/check-<ID>.yaml
```

For bulk updates, update files individually to control which checks are changed.

## Workflow 4: Delete Checks

```bash
# List checks to confirm IDs
gcx synthetic-monitoring checks list

# Delete one or more checks (by numeric ID)
gcx synthetic-monitoring checks delete <ID>

# Skip confirmation prompt
gcx synthetic-monitoring checks delete <ID> -f

# Delete multiple checks
gcx synthetic-monitoring checks delete <ID1> <ID2> <ID3>
```

Confirm the check identity (job name and target) before deleting — use `gcx synthetic-monitoring checks get <ID>` to review.

## Output Format

After creating or updating:
```
Check: <job-name>
Target: <target>
Type: <HTTP|Ping|DNS|TCP|Traceroute>
Probes: <count> selected (<list>)
Push: SUCCESS — ID: <assigned-id>

Verify status:
  gcx synthetic-monitoring checks status <ID>
```

After pull:
```
Pulled <N> checks to <dir>/
Files: <list of filenames>
```

After delete:
```
Deleted check <ID> (<job-name> -> <target>)
```

## Error Handling

- **"probe not found"**: Probe names are case-sensitive. Run `gcx synthetic-monitoring probes list` and copy names exactly.
- **"timeout must be less than frequency"**: Reduce `timeout` value or increase `frequency`.
- **"invalid frequency"**: `frequency` must be between 10,000ms and 120,000ms (10s–2min).
- **Dry-run fails with validation error**: Fix the YAML field indicated in the error before pushing.
- **Push fails with "check already exists"**: The check job+target combination may already exist. Use `gcx synthetic-monitoring checks list` to find it and update instead of create.
- **No probes available**: Run `gcx synthetic-monitoring probes list`; if empty, verify gcx context and SM API access.
- **Complex check types (MultiHTTP, Browser, Scripted)**: Settings map is not fully documented. Pull an existing check of that type as a template: `gcx synthetic-monitoring checks get <ID> -o yaml`.


<!-- ===== from gcx plugin skill: synth-manage-checks/references/check-types.md ===== -->
# Check Types

# Check Type Reference

## Decision Tree

```
What is the target?
├── URL (https:// or http://)
│   ├── Need to trace routing/hops? → Traceroute
│   └── Standard availability/response? → HTTP
├── Hostname or IP address (no port)
│   └── → Ping
├── Domain name (DNS resolution check)
│   └── → DNS
└── host:port (TCP connectivity)
    └── → TCP
```

## HTTP Check

Tests URL availability, response codes, response time, and optional content matching.

```yaml
apiVersion: syntheticmonitoring.ext.grafana.app/v1alpha1
kind: Check
metadata:
  name: my-api-http         # non-numeric = create
spec:
  job: my-api-http
  target: https://api.example.com/health
  frequency: 60000          # 60s
  timeout: 10000            # 10s, must be < frequency
  enabled: true
  labels:
    - name: environment
      value: production
  probes:
    - Atlanta
    - Frankfurt
    - Singapore
  alertSensitivity: medium
  basicMetricsOnly: false
  settings:
    http:
      validStatusCodes: [200]    # empty = accept 2xx/3xx
      validHTTPVersions: ["HTTP/1.1", "HTTP/2.0"]
      method: GET
      noFollowRedirects: false
      tlsConfig:
        insecureSkipVerify: false
      headers: {}
      body: ""
      failIfNotSSL: false
      failIfSSL: false
```

Key HTTP fields:
- `validStatusCodes`: acceptable HTTP status codes; empty = default (2xx/3xx)
- `failIfNotSSL`: fail if response is not HTTPS
- `noFollowRedirects`: `true` to test redirect behavior
- `body`: POST body; set `method: POST` for non-GET

## Ping Check

Tests ICMP reachability and round-trip time to a hostname or IP.

```yaml
apiVersion: syntheticmonitoring.ext.grafana.app/v1alpha1
kind: Check
metadata:
  name: my-server-ping
spec:
  job: my-server-ping
  target: 10.0.1.50          # hostname or IP, no port
  frequency: 60000
  timeout: 10000
  enabled: true
  labels:
    - name: environment
      value: production
  probes:
    - Atlanta
    - Frankfurt
    - Singapore
  alertSensitivity: medium
  basicMetricsOnly: false
  settings:
    ping:
      packetCount: 3
      payloadSize: 0         # 0 = default (56 bytes)
      dontFragment: false
```

Key Ping fields:
- `packetCount`: ICMP packets per check run (1–20)
- `dontFragment`: `true` to test MTU path

## DNS Check

Tests DNS resolution for a domain and validates the response.

```yaml
apiVersion: syntheticmonitoring.ext.grafana.app/v1alpha1
kind: Check
metadata:
  name: my-domain-dns
spec:
  job: my-domain-dns
  target: example.com        # domain to resolve
  frequency: 120000          # 2min typical for DNS
  timeout: 10000
  enabled: true
  labels:
    - name: environment
      value: production
  probes:
    - Atlanta
    - Frankfurt
    - Tokyo
  alertSensitivity: medium
  basicMetricsOnly: false
  settings:
    dns:
      recordType: A           # A, AAAA, CNAME, MX, NS, SOA, TXT
      server: ""              # empty = use probe default resolver
      port: 53
      protocol: UDP           # UDP or TCP
      validRCodes: ["NOERROR"]
      validateAnswerRRS:
        failIfMatchesRegexp: []
        failIfNotMatchesRegexp: []
```

Key DNS fields:
- `recordType`: DNS record type to query
- `server`: custom resolver; empty = probe default
- `validRCodes`: acceptable return codes; `NOERROR` = success

## TCP Check

Tests TCP connectivity to a host:port endpoint.

```yaml
apiVersion: syntheticmonitoring.ext.grafana.app/v1alpha1
kind: Check
metadata:
  name: my-db-tcp
spec:
  job: my-db-tcp
  target: db.example.com:5432   # must be host:port format
  frequency: 60000
  timeout: 10000
  enabled: true
  labels:
    - name: environment
      value: production
  probes:
    - Atlanta
    - Frankfurt
    - Singapore
  alertSensitivity: high         # database connectivity is critical
  basicMetricsOnly: false
  settings:
    tcp:
      tls: false
      tlsConfig:
        insecureSkipVerify: false
      queryResponse: []          # protocol-level send/expect pairs
```

Key TCP fields:
- `tls`: `true` to initiate TLS handshake after TCP connect
- `queryResponse`: send/expect pairs for protocol validation

## Traceroute Check

Traces the network path to a URL or hostname, measuring per-hop latency.

```yaml
apiVersion: syntheticmonitoring.ext.grafana.app/v1alpha1
kind: Check
metadata:
  name: my-api-traceroute
spec:
  job: my-api-traceroute
  target: https://api.example.com   # URL or hostname
  frequency: 300000                 # 5min; traceroute is slower
  timeout: 30000                    # higher timeout for traceroute
  enabled: true
  labels:
    - name: environment
      value: production
  probes:
    - Atlanta
    - Frankfurt
    - Singapore
  alertSensitivity: low
  basicMetricsOnly: false
  settings:
    traceroute:
      maxHops: 64          # maximum hops to trace
      ptrLookup: false     # true = resolve hop IPs via PTR records
      hopTimeout: 500      # ms per hop
```
