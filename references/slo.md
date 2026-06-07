> **Reference doc — read on demand.** Vendored and consolidated from the
> [grafana/gcx](https://github.com/grafana/gcx) Claude plugin. This file is NOT a
> skill; it loads only when the `grafana-cli` skill points you here.
>
> Check, investigate, manage, and optimize SLO definitions and reports.

# Service Level Objectives (SLO)


<!-- ===== from gcx plugin skill: slo-check-status/SKILL.md ===== -->
# SLO — Check Status


# SLO Status Checker

Check SLO health, budget consumption, and trends. Route to investigation or optimization as needed.

## Core Principles

1. Use `gcx` commands — do not call Grafana APIs directly
2. Trust the user's expertise — no hand-holding or excessive explanation
3. Use `-o json` for agent processing, default format for user display
4. Show graphs for time-series data (timeline commands default to graph output)

## Workflow

### Step 1: Overview or Specific SLO

**If the user asks about all SLOs (no specific UUID):**

```bash
gcx slo definitions list
```

This shows UUID, name, target objective, window, and status for all SLOs.

Then get the health summary:

```bash
gcx slo definitions status
```

This shows SLI, error budget, and health status for all SLOs in a table.

**If the user asks about a specific SLO (UUID or name provided):**

```bash
gcx slo definitions status <UUID> -o wide
```

The `-o wide` output includes additional columns: BURN_RATE, SLI_1H, and SLI_1D, which give a richer picture of recent performance.

### Step 2: Interpret Status Values

| Status | Meaning |
|--------|---------|
| OK | SLI >= objective. SLO is healthy. |
| BREACHING | SLI < objective. Error budget is being consumed. |
| NODATA | No Prometheus metrics from recording rules. |
| Creating | SLO provisioning in progress. |
| Updating | SLO update in progress. |
| Deleting | SLO deletion in progress. |
| Error | SLO in error state — check the SLO configuration. |

**NODATA handling:** Recording rule metrics may not be available if the destination datasource is misconfigured or recording rules are not evaluating. Note this to the user and suggest checking the destination datasource configuration.

### Step 3: Timeline (Conditional)

Show the timeline when:
- The user asks about trends or historical data
- Any SLO shows BREACHING status

**All SLOs timeline:**
```bash
gcx slo definitions timeline --from now-7d --to now
```

**Specific SLO timeline:**
```bash
gcx slo definitions timeline <UUID> --from now-7d --to now
```

Use `--since` as a shorthand when a single duration is more natural:
```bash
gcx slo definitions timeline <UUID> --since 7d
```

The timeline command renders a graph by default — this is the preferred output for users.

Adjust the time range based on the SLO window:
- 7d window SLO → use `--from now-7d --to now`
- 28d or 30d window SLO → use `--from now-28d --to now`

### Step 4: SLO Reports Status (Conditional)

When the user asks about SLO reports or wants combined SLO health from the reports subsystem:

```bash
gcx slo reports status
```

Or for a specific SLO:
```bash
gcx slo reports status <UUID>
```

### Step 5: Route to Investigation or Optimization

**BREACHING SLOs:** After showing the timeline, suggest slo-investigate:

> SLO `<name>` is BREACHING (SLI: <value>, objective: <value>). For a deep-dive investigation — raw metrics, dimensional breakdown, alert rules — use the **slo-investigate** skill.

**User asks about improvements:** Route to slo-optimize:

> For trend analysis, objective tuning recommendations, and alerting sensitivity review, use the **slo-optimize** skill.

## Output Format

**All-SLOs overview:**
```
SLOs: <total> total, <n> OK, <n> BREACHING, <n> NODATA

[Table from gcx slo definitions status]

[If any BREACHING: show timeline graph]
[If BREACHING: suggest slo-investigate for each BREACHING SLO]
```

**Specific SLO status:**
```
SLO: <name>
Status: <OK|BREACHING|NODATA>
SLI: <value> (objective: <value>, window: <value>)
Error budget remaining: <value>
Burn rate: <value>
SLI_1H: <value> | SLI_1D: <value>

[If trend requested or BREACHING: show timeline graph]
[Routing suggestions as applicable]
```

Use minimal formatting. Lead with the status and key metrics. No excessive bold text.

## Error Handling

Collect all errors and report at the end of the workflow — do not interrupt the workflow for non-fatal errors.

| Error | Action |
|-------|--------|
| `gcx slo definitions list` returns empty | Report "No SLOs found in this context." Check context with `gcx config view`. |
| `gcx slo definitions status` returns NODATA for all SLOs | Note that recording rule metrics are unavailable. Suggest checking the destination datasource configured on each SLO definition. |
| `gcx slo definitions status <UUID>` — UUID not found | List all SLOs to help the user identify the correct UUID. |
| `gcx slo definitions timeline` fails | Note the failure and continue. Timeline is supplementary. |
| `gcx slo reports status` fails | Note the failure. Reports status is optional context. |
| Auth errors | Check context configuration: `gcx config view`. Ensure the server URL and credentials are set. |


<!-- ===== from gcx plugin skill: slo-investigate/SKILL.md ===== -->
# SLO — Investigate


# SLO Investigator

Deep-dive investigation of breaching SLOs: dimensional breakdown, alert correlation, runbook access. For experienced operators — no hand-holding.

## Core Principles

1. Use gcx commands — do not call Grafana APIs directly (no curl, no HTTP libraries)
2. Trust the user's expertise — skip obvious context, get to the root cause
3. Use `-o json` for agent processing, default format for user display; show graphs for time-series data
4. Errors collected at the end — do not interleave error handling in workflow steps
5. Use `--from`/`--to` for all time-range commands (never `--start`/`--end`)

## Investigation Workflow

### Step 1: Retrieve SLO Definition

```bash
gcx slo definitions get <UUID> -o json
```

Extract from the JSON response:
- `.metadata.name` — SLO name
- `.spec.query.type` — query type: `ratio`, `freeform`, or `threshold`
- For ratio: `.spec.query.ratio.successMetric`, `.spec.query.ratio.totalMetric`, `.spec.query.ratio.groupByLabels[]`
- For freeform: `.spec.query.freeform.query`
- `.spec.objectives[0].value` — objective (0–1), `.spec.objectives[0].window` — window
- `.spec.destinationDatasource.uid` — Prometheus datasource UID
- `.spec.alerting.fastBurn.annotations`, `.spec.alerting.slowBurn.annotations` — runbook/dashboard URLs
- `.metadata.annotations` — additional runbook/dashboard references

If no UUID is given, list SLOs and ask which to investigate:
```bash
gcx slo definitions list
```

### Step 2: Check Status with Wide Output

```bash
gcx slo definitions status <UUID> -o wide
```

This shows SLI, ERROR_BUDGET, BURN_RATE, SLI_1H, SLI_1D, and STATUS.

**Early exit — OK status:** If STATUS is OK, report health metrics and stop:
```
SLO: <name> — Status: OK
SLI: <value>  |  Error budget remaining: <budget>%  |  Burn rate: <rate>x
1h SLI: <sli_1h>  |  1d SLI: <sli_1d>
No action needed.
```

**Early exit — NODATA status:** If STATUS is NODATA, branch to NODATA diagnosis:
```
SLO: <name> — Status: NODATA
Recording rule metrics unavailable. Likely causes:
- Destination datasource misconfigured (check .spec.destinationDatasource.uid)
- Grafana recording rules not yet evaluated (can take 1–2 minutes after creation)
- Prometheus federation/remote write issue

Check: gcx datasources list --type prometheus
Then verify the destination datasource UID matches what the SLO expects.
```

**Lifecycle states:** If status is Creating/Updating/Deleting/Error, report that the SLO is in a transient state and investigate the Grafana backend.

### Step 3: Render Timeline

```bash
gcx slo definitions timeline <UUID> --from now-1h --to now
```

For wider trends:
```bash
gcx slo definitions timeline <UUID> --from now-24h --to now
```

Show the graph output (default). Use it to identify when breaching started and how severe it is.

### Step 4: Dimensional Breakdown

Resolve the datasource UID. If `.spec.destinationDatasource.uid` is set, use it. Otherwise auto-discover:
```bash
gcx datasources list --type prometheus
```

**For ratio queries** — extract success/total metric selectors and groupByLabels, then query dimensional breakdown:

```bash
# Success rate by dimension (e.g., cluster, status_code, endpoint)
gcx metrics query <datasource-uid> \
  'sum by (<groupByLabel>) (rate(<successMetric>[5m])) / sum by (<groupByLabel>) (rate(<totalMetric>[5m]))' \
  --from now-1h --to now --step 1m

# Error rate by dimension to spot the bad actor
gcx metrics query <datasource-uid> \
  'sum by (<groupByLabel>) (rate(<totalMetric>[5m])) - sum by (<groupByLabel>) (rate(<successMetric>[5m]))' \
  --from now-1h --to now --step 1m
```

If `groupByLabels` is empty, try common dimensions: `cluster`, `namespace`, `service`, `status_code`, `endpoint`.

**For freeform queries** — use the raw PromQL expression and add `by (<label>)` grouping:

```bash
gcx metrics query <datasource-uid> \
  '<freeform_expression> by (cluster)' \
  --from now-1h --to now --step 1m

# Also try other likely breakdown dimensions
gcx metrics query <datasource-uid> \
  '<freeform_expression> by (namespace)' \
  --from now-1h --to now --step 1m
```

Use graph output to display dimensional trends visually. Use `-o json` to extract exact values for the report.

### Step 5: Search for Related Alert Rules

```bash
gcx alert rules list -o json | jq '[.[] | .rules[]? | select(.name | test("<slo-name>"; "i"))]'
```

Also try searching by UUID fragment if the name-based search returns no results:
```bash
gcx alert rules list -o json | jq '[.[] | .rules[]? | select(.labels.slo_uuid == "<UUID>" or (.name | test("<slo-name>"; "i")))]'
```

Extract for each matching rule: name, state (firing/pending/inactive), labels, and annotations.

### Step 6: Extract Runbook and Dashboard URLs

Collect URLs from:
- `.spec.alerting.fastBurn.annotations.runbook_url`
- `.spec.alerting.fastBurn.annotations.dashboard_url`
- `.spec.alerting.slowBurn.annotations.runbook_url`
- `.spec.alerting.slowBurn.annotations.dashboard_url`
- `.metadata.annotations.*`

If a GitHub URL is found in runbook annotations and `gh` is available:
```bash
# Convert GitHub web URL to API path and fetch content
gh api /repos/<owner>/<repo>/contents/<path> --jq '.content' | base64 --decode
```

For raw GitHub URLs (`raw.githubusercontent.com`), extract the content URL pattern and use `gh api` with the equivalent API endpoint.

## Output Format

After completing the investigation, present results in this structure:

```
SLO: <name>
Target: <objective>% over <window>  |  Status: BREACHING
SLI: <current>%  |  Error budget remaining: <budget>%  |  Burn rate: <rate>x
1h SLI: <sli_1h>%  |  1d SLI: <sli_1d>%

[Timeline graph — show default output]

Dimensional Breakdown:
  Worst dimension: <label>=<value> at <error_rate>% error rate
  [Additional dimensions ranked by error rate]

Related Alert Rules:
  - <rule_name>: <state> [labels: <key>=<value>]

Runbook: <url>
Dashboard: <url>

[If runbook fetched]: Key runbook steps:
  <relevant excerpt>

Next actions:
1. <most specific actionable step based on findings>
2. <follow-up investigation or escalation path>
3. <if budget near zero: suggest slo-optimize for objective review>
```

## Error Handling

- **gcx slo definitions get fails with 404**: SLO UUID not found. Run `gcx slo definitions list` and confirm the UUID.
- **gcx slo definitions status returns empty**: No status available — SLO may be newly created. Check if recording rules are running (STATUS may show NODATA).
- **gcx datasources {kind} query fails with datasource error**: Datasource UID may be wrong. Run `gcx datasources list --type prometheus` to find the correct UID.
- **gcx datasources {kind} query returns no data**: The SLO metrics may write to a separate datasource (check `.spec.destinationDatasource.uid`). Try both the destination datasource and the default Prometheus datasource.
- **alert rules list returns empty**: Alert rules may be in a different folder. Try without filters: `gcx alert rules list -o json | jq length` to confirm total count.
- **gh api fails**: If `gh` is not authenticated or unavailable, report the runbook URL directly and skip content fetching.
- **SLO has no groupByLabels (ratio query)**: Try common breakdown dimensions: `cluster`, `namespace`, `service`, `endpoint`, `status_code`. Report which ones return data.
- **Multiple SLOs with similar names**: When searching alert rules by name pattern, report all matches and their states — don't silently drop duplicates.


<!-- ===== from gcx plugin skill: slo-investigate/references/slo-promql-patterns.md ===== -->
# SLO PromQL Patterns

# SLO PromQL Patterns

Reference for querying Grafana-generated SLO recording rule metrics.

## Metric Inventory

| Metric | Description | Labels |
|--------|-------------|--------|
| `grafana_slo_sli_window` | SLI over the full objective window (e.g., 28d) | `slo_uuid`, `slo_name` |
| `grafana_slo_sli_1h` | SLI snapshot over the past 1 hour | `slo_uuid`, `slo_name` |
| `grafana_slo_sli_1d` | SLI snapshot over the past 1 day | `slo_uuid`, `slo_name` |
| `grafana_slo_success_rate_5m` | 5-minute success rate (ratio queries only) | `slo_uuid`, `slo_name` |
| `grafana_slo_total_rate_5m` | 5-minute total request rate (ratio queries only) | `slo_uuid`, `slo_name` |
| `grafana_slo_objective` | Configured objective value (0–1) | `slo_uuid`, `slo_name` |

These metrics are written by Grafana recording rules to the destination datasource configured on the SLO. They may not be available on the default Prometheus datasource — always use `.spec.destinationDatasource.uid`.

## Patterns by Use Case

### Current SLI (Full Window)

```promql
# Current SLI value for a specific SLO
grafana_slo_sli_window{slo_uuid="<uuid>"}

# All SLOs — compare SLI to objective
grafana_slo_sli_window / on(slo_uuid) grafana_slo_objective
```

### Short-Window SLI Snapshots

```promql
# 1-hour SLI (fast feedback on recent changes)
grafana_slo_sli_1h{slo_uuid="<uuid>"}

# 1-day SLI (catch gradual degradation)
grafana_slo_sli_1d{slo_uuid="<uuid>"}

# Both together for trend comparison
grafana_slo_sli_1h{slo_uuid="<uuid>"}
grafana_slo_sli_1d{slo_uuid="<uuid>"}
grafana_slo_sli_window{slo_uuid="<uuid>"}
```

### Error Budget

```promql
# Error budget remaining (as fraction, 0–1)
(grafana_slo_sli_window{slo_uuid="<uuid>"} - grafana_slo_objective{slo_uuid="<uuid>"}) /
(1 - grafana_slo_objective{slo_uuid="<uuid>"})

# Error budget consumed (percentage)
(1 - (grafana_slo_sli_window{slo_uuid="<uuid>"} - grafana_slo_objective{slo_uuid="<uuid>"}) /
(1 - grafana_slo_objective{slo_uuid="<uuid>"})) * 100
```

### Burn Rate

Burn rate measures how fast the error budget is being consumed relative to the budget allocation rate.

```promql
# Burn rate = (1 - current_SLI) / (1 - objective)
# A burn rate of 1.0 = consuming budget exactly as fast as it accrues
# A burn rate of 2.0 = consuming budget 2x faster than it accrues
(1 - grafana_slo_sli_1h{slo_uuid="<uuid>"}) /
(1 - grafana_slo_objective{slo_uuid="<uuid>"})

# Short-window burn rate (1h) — used for fast-burn alerting
(1 - grafana_slo_sli_1h{slo_uuid="<uuid>"}) /
(1 - grafana_slo_objective{slo_uuid="<uuid>"})

# Long-window burn rate (24h) — used for slow-burn alerting
(1 - grafana_slo_sli_1d{slo_uuid="<uuid>"}) /
(1 - grafana_slo_objective{slo_uuid="<uuid>"})
```

**Burn rate interpretation:**
- `< 1.0` — budget accruing faster than consumed; on track
- `1.0` — exactly on track to exhaust budget at end of window
- `> 1.0` — breaching; budget will exhaust before window ends
- `> 14.4` — fast-burn threshold for 1h window (burns 30-day budget in 2h)

### Success/Total Rate (Ratio Queries)

```promql
# Real-time success rate (5-minute window)
grafana_slo_success_rate_5m{slo_uuid="<uuid>"}
grafana_slo_total_rate_5m{slo_uuid="<uuid>"}

# Derived error rate (requests/sec failing)
grafana_slo_total_rate_5m{slo_uuid="<uuid>"} - grafana_slo_success_rate_5m{slo_uuid="<uuid>"}

# Success ratio from the 5-minute rates
grafana_slo_success_rate_5m{slo_uuid="<uuid>"} / grafana_slo_total_rate_5m{slo_uuid="<uuid>"}
```

### Objective Value

```promql
# Configured objective for comparison in expressions
grafana_slo_objective{slo_uuid="<uuid>"}

# All SLOs sorted by how far they are from their objective (worst first)
sort_desc(grafana_slo_sli_window - on(slo_uuid) grafana_slo_objective)
```

## Querying with gcx

```bash
# Current window SLI
gcx metrics query <datasource-uid> \
  'grafana_slo_sli_window{slo_uuid="<uuid>"}' \
  --from now-1h --to now --step 1m

# Burn rate over last hour
gcx metrics query <datasource-uid> \
  '(1 - grafana_slo_sli_1h{slo_uuid="<uuid>"}) / (1 - grafana_slo_objective{slo_uuid="<uuid>"})' \
  --from now-1h --to now --step 1m

# Error budget trend (28-day window)
gcx metrics query <datasource-uid> \
  '(grafana_slo_sli_window{slo_uuid="<uuid>"} - grafana_slo_objective{slo_uuid="<uuid>"}) / (1 - grafana_slo_objective{slo_uuid="<uuid>"})' \
  --from now-28d --to now --step 1h
```

## Notes

- `slo_uuid` label matches `.metadata.name` in the SLO definition (UUID format)
- Metrics are only available after recording rules complete their first evaluation (typically 1–2 minutes after SLO creation)
- If metrics return NODATA, verify the destination datasource UID and that Grafana recording rules are active
- For dimensional breakdown during investigation, query the raw success/total metrics directly (not the recording rule aggregates) using selectors from `.spec.query.ratio.successMetric` / `.spec.query.ratio.totalMetric`


<!-- ===== from gcx plugin skill: slo-manage/SKILL.md ===== -->
# SLO — Manage


# SLO Management

Create, update, sync, and delete SLO definitions using gcx.

## Core Principles

1. Use gcx commands exclusively — do not call Grafana APIs directly
2. Always run `--dry-run` before any push operation; proceed only if dry-run succeeds
3. Trust the user's expertise — skip explanations of SLO concepts
4. Use `-o json` for agent processing; default table/yaml for user display
5. Auto-resolve datasource UIDs; only ask if auto-discovery fails

## Query Type Decision Table

Select query type based on what the user describes:

| User describes | Query type |
|----------------|------------|
| "percentage of successful requests", "success rate", "error rate" | `ratio` |
| "raw PromQL expression", "custom metric formula" | `freeform` |
| "metric above/below threshold", "latency under X ms", "availability percentage" | `threshold` |

## Metric-Pattern Decision Table

Use the metric name suffix to pick the query type when the user provides a metric name:

| Metric suffix / type | Query type | Rationale |
|----------------------|------------|-----------|
| `_total` counter | `ratio` | success_total / all_total |
| `_bucket` histogram | `threshold` | use le-bound threshold on quantile |
| `_gauge` or `up` metric | `threshold` | compare to fixed threshold |
| None of the above | `freeform` | last resort only |

**Guardrail:** Freeform is a last resort. Before choosing freeform, verify the SLI cannot be expressed as ratio or threshold.

**Hard requirement:** Freeform queries MUST use `$__rate_interval` in all `rate()`/`increase()` calls. Literal ranges like `[5m]` are rejected by the SLO API.

## Workflow 1: Create New SLO

### Step 1: Determine query type using the decision table above

### Step 2: Resolve destination datasource UID

```bash
gcx datasources list --type prometheus
```

Use the UID from the output. If multiple Prometheus datasources exist, ask the user which to use.

### Step 3: Build YAML from the appropriate template

See `references/slo-templates.md` for complete templates. Key structure:

```yaml
apiVersion: slo.ext.grafana.app/v1alpha1
kind: SLO
metadata:
  name: ""        # leave empty for new SLO (server assigns UUID on create)
spec:
  name: "my-api-availability"
  description: "API availability over 28 days"
  query:
    type: ratio   # freeform | ratio | threshold
    ratio:        # field matches type
      successMetric:
        prometheusMetric: http_requests_total{status!~"5.."}
      totalMetric:
        prometheusMetric: http_requests_total
      groupByLabels: [cluster, service]
  objectives:
    - value: 0.999   # 0.9 to 0.9999 typical range
      window: 28d    # 7d | 14d | 28d | 30d
  destinationDatasource:
    uid: <prometheus-uid>
```

### Step 4: Validate with dry-run, then push

```bash
gcx slo definitions push slo.yaml --dry-run
gcx slo definitions push slo.yaml
```

**Push semantics:**
- `metadata.name` empty → always creates (server assigns UUID)
- `metadata.name` set to UUID → upsert (updates if exists, creates if not)

After creation, server assigns UUID. Run `gcx slo definitions list` to confirm.

## Workflow 2: Update Existing SLO

### Step 1: Get current definition

```bash
gcx slo definitions get <UUID> -o yaml > slo.yaml
```

### Step 2: Modify the YAML file

Edit the relevant fields (objective value, query, alerting, etc.).
Do not modify `metadata.name` (UUID) or `readOnly` fields.

### Step 3: Dry-run, then push

```bash
gcx slo definitions push slo.yaml --dry-run
gcx slo definitions push slo.yaml
```

## Workflow 3: GitOps Sync (Pull/Push)

### Pull all SLOs to disk

```bash
gcx slo definitions pull -d ./slos
# Writes to ./slos/SLO/<uuid>.yaml
```

### Push directory of SLOs

```bash
gcx slo definitions push ./slos/SLO/*.yaml --dry-run
gcx slo definitions push ./slos/SLO/*.yaml
```

## Workflow 4: Delete SLO

### Step 1: Confirm SLO identity

```bash
gcx slo definitions list
gcx slo definitions get <UUID>
```

Confirm the UUID and name with the user before deletion.

### Step 2: Delete

```bash
gcx slo definitions delete <UUID> -f
```

Use `-f` to skip confirmation prompt when running in agent mode.

## Configuration Guidance

**Objective values** (stored as 0–1, displayed as percentage):
- Typical range: 0.9 (90%) to 0.9999 (99.99%)
- Common starting points: 0.99 (99%), 0.999 (99.9%), 0.9999 (99.99%)

**Window options:** `7d`, `14d`, `28d`, `30d`
- 28d is most common; matches many SLO frameworks
- Shorter windows (7d) react faster but have higher variance

**Alerting best practices:**
- `fastBurn`: Pages on-call (high burn rate, short window — catches rapid budget consumption)
- `slowBurn`: Creates tickets (low burn rate, long window — catches gradual degradation)

**Labels:** Use consistent label keys (team, service, environment, tier) for filtering and grouping.

**GroupByLabels** (ratio/threshold queries): Add labels like `cluster`, `service`, `endpoint` for dimensional breakdown in status and investigation.

## Output Format

After create/update:
```
SLO: <name>
UUID: <uuid>
Status: Created | Updated
Objective: <value>% over <window>
Datasource: <uid>
```

After pull:
```
Pulled <N> SLO definitions to <dir>/SLO/
```

After delete:
```
Deleted: <uuid> (<name>)
```

## Error Handling

- **Push fails with 400**: Check YAML structure matches template; verify `destinationDatasource.uid` is valid
- **Push fails with 404 on update**: UUID in `metadata.name` not found; check with `gcx slo definitions list`
- **Pull creates empty directory**: No SLOs in this context; check `gcx config view` for active context
- **Datasource list returns empty**: No Prometheus datasources configured; ask user for UID manually
- **Dry-run shows unexpected diff**: Show diff to user and ask for confirmation before proceeding
- **Delete fails with 404**: UUID already deleted or wrong UUID; verify with `gcx slo definitions list`


<!-- ===== from gcx plugin skill: slo-manage/references/slo-templates.md ===== -->
# SLO Templates

# SLO YAML Templates

Use `apiVersion: slo.ext.grafana.app/v1alpha1` and `kind: SLO` for all SLO definitions.

---

## Ratio Query Template

Use when measuring a success/total ratio (e.g., HTTP success rate, request availability).

```yaml
apiVersion: slo.ext.grafana.app/v1alpha1
kind: SLO
metadata:
  name: ""                          # empty = create new; UUID = upsert existing
spec:
  name: "api-availability"          # human-readable name shown in UI
  description: "HTTP API availability measured by 2xx/total request ratio"
  query:
    type: ratio
    ratio:
      successMetric:
        prometheusMetric: http_requests_total{status!~"5.."}  # requests that succeeded
      totalMetric:
        prometheusMetric: http_requests_total                 # all requests
      groupByLabels:                # optional: enables dimensional breakdown
        - cluster
        - service
  objectives:
    - value: 0.999                  # 99.9% target (range: 0.9–0.9999 typical)
      window: 28d                   # rolling window: 7d | 14d | 28d | 30d
  labels:                           # optional: for filtering and grouping
    - key: team
      value: platform
    - key: tier
      value: critical
  alerting:
    fastBurn:                       # pages on-call: high burn rate
      annotations:
        - key: runbook_url
          value: https://github.com/myorg/runbooks/blob/main/api-slo.md
        - key: summary
          value: "SLO fast burn: API availability burning error budget rapidly"
    slowBurn:                       # creates ticket: gradual degradation
      annotations:
        - key: runbook_url
          value: https://github.com/myorg/runbooks/blob/main/api-slo.md
        - key: summary
          value: "SLO slow burn: API availability degrading over time"
  destinationDatasource:
    uid: <prometheus-datasource-uid> # resolve with: gcx datasources list --type prometheus
  folder:
    uid: <folder-uid>               # optional: omit to use root folder
```

---

## Freeform Query Template

Use when you have a raw PromQL expression that directly expresses the SLI (must return 0–1).

```yaml
apiVersion: slo.ext.grafana.app/v1alpha1
kind: SLO
metadata:
  name: ""
spec:
  name: "checkout-latency-slo"
  description: "Checkout requests completing under 500ms (freeform PromQL)"
  query:
    type: freeform
    freeform:
      # PromQL expression that returns 0.0–1.0 representing the SLI
      # Must be a ratio of good events / total events
      # REQUIRED: use $__rate_interval in all rate()/increase() calls — literal ranges (e.g. [5m]) are rejected by the SLO API
      query: >
        sum(rate(http_request_duration_seconds_bucket{job="checkout",le="0.5"}[$__rate_interval]))
        /
        sum(rate(http_request_duration_seconds_count{job="checkout"}[$__rate_interval]))
  objectives:
    - value: 0.95                   # 95% of requests complete under 500ms
      window: 28d
  labels:
    - key: team
      value: checkout
  alerting:
    fastBurn:
      annotations:
        - key: runbook_url
          value: https://github.com/myorg/runbooks/blob/main/checkout-latency.md
        - key: summary
          value: "SLO fast burn: checkout latency SLO burning error budget"
    slowBurn:
      annotations:
        - key: runbook_url
          value: https://github.com/myorg/runbooks/blob/main/checkout-latency.md
        - key: summary
          value: "SLO slow burn: checkout latency degrading"
  destinationDatasource:
    uid: <prometheus-datasource-uid>
```

---

## Threshold Query Template

Use when measuring whether a metric stays above or below a fixed threshold.

```yaml
apiVersion: slo.ext.grafana.app/v1alpha1
kind: SLO
metadata:
  name: ""
spec:
  name: "database-availability"
  description: "Database instances reporting up (threshold: up >= 1)"
  query:
    type: threshold
    threshold:
      thresholdExpression: "up{job='postgres'}"  # metric to evaluate
      threshold:
        value: 1.0                  # threshold value
        operator: gte               # operator: gte | lte | gt | lt
      groupByLabels:
        - instance
        - cluster
  objectives:
    - value: 0.9999                 # 99.99% of time threshold is met
      window: 28d
  labels:
    - key: team
      value: data
    - key: tier
      value: critical
  alerting:
    fastBurn:
      annotations:
        - key: runbook_url
          value: https://github.com/myorg/runbooks/blob/main/db-availability.md
        - key: summary
          value: "SLO fast burn: database availability threshold breached"
    slowBurn:
      annotations:
        - key: runbook_url
          value: https://github.com/myorg/runbooks/blob/main/db-availability.md
        - key: summary
          value: "SLO slow burn: database availability degrading"
  destinationDatasource:
    uid: <prometheus-datasource-uid>
  folder:
    uid: <folder-uid>
```


<!-- ===== from gcx plugin skill: slo-optimize/SKILL.md ===== -->
# SLO — Optimize


# SLO Optimizer

Analyze SLO timeline trends, compute statistics over the past 28 days, and generate advisory
recommendations backed by real metric values. Never modify SLO definitions directly — route to
slo-manage when the user wants to apply a recommendation.

## Core Principles

1. Use gcx commands exclusively — do not call Grafana APIs directly.
2. Trust the user's expertise — skip explanations of what SLOs or burn rates are.
3. Use `-o json` for agent processing of structured output; default format for user display.
4. Show graph output for timeline data so the user can see the trend visually.
5. Every recommendation MUST include supporting data (current values, projected values, or
   historical comparisons). No generic advice without numbers.
6. This skill is advisory only. Route to slo-manage for any changes the user wants to apply.

## Prerequisites

gcx configured with a context pointing to the target Grafana instance.

If the user does not supply a UUID, list available SLOs first:

```bash
gcx slo definitions list
```

Ask the user which SLO to analyze if the target is ambiguous.

## Optimization Workflow

### Step 1: Retrieve SLO Definition

```bash
gcx slo definitions get <UUID> -o json
```

Extract and note:
- `spec.name` — display name
- `spec.objectives[0].value` — current objective (e.g., 0.999)
- `spec.objectives[0].window` — compliance window (e.g., 28d)
- `spec.query.type` — ratio | freeform | threshold
- `spec.query.ratio.groupByLabels` — dimensional labels (may be empty)
- `spec.alerting` — fastBurn / slowBurn configuration (may be absent)
- `spec.destinationDatasource.uid` — datasource UID for metric queries

### Step 2: Fetch 28-Day Timeline

```bash
# Default graph output for user display
gcx slo definitions timeline <UUID> --from now-28d --to now

# JSON output for statistical analysis
gcx slo definitions timeline <UUID> --from now-28d --to now -o json
```

Parse the JSON output to extract SLI values across the time series. Compute:
- `mean_sli` — average SLI over the 28-day window
- `min_sli` — lowest observed SLI point
- `max_sli` — highest observed SLI point
- `std_dev` — variability indicator

If timeline returns no data (NODATA), note it and skip to Step 3 for current status.

### Step 3: Get Current Status (Wide Format)

```bash
gcx slo definitions status <UUID> -o wide
```

Extract from the wide output:
- Current SLI value
- Error budget remaining (%)
- Burn rate (current)
- SLI_1H and SLI_1D snapshots
- Status: OK | BREACHING | NODATA

### Step 4: Query Raw SLI Metrics (When Timeline Is Insufficient)

When timeline data is sparse (< 7 days of points) or all NODATA, query raw metrics directly
using the datasource UID from Step 1:

```bash
# SLI window metric (primary trend signal)
gcx metrics query <datasource-uid> \
  'grafana_slo_sli_window{slo_uuid="<UUID>"}' \
  --from now-28d --to now --step 6h

# Success and total rate for ratio SLOs
gcx metrics query <datasource-uid> \
  'grafana_slo_success_rate_5m{slo_uuid="<UUID>"}' \
  --from now-28d --to now --step 6h

gcx metrics query <datasource-uid> \
  'grafana_slo_total_rate_5m{slo_uuid="<UUID>"}' \
  --from now-28d --to now --step 6h
```

If the datasource UID is not in the definition, resolve it:

```bash
gcx datasources list --type prometheus
```

### Step 5: Analyze Trends

Classify the pattern using the timeline data from Steps 2 and 4:

**Sustained decline** — SLI trending downward for 7 or more consecutive days. Compute the
slope over the last 7 days vs. the preceding 7 days to confirm direction.
- Recommendation trigger: investigate underlying service degradation; a window adjustment will
  not fix a declining service.

**Periodic dips** — SLI drops recur at regular intervals (e.g., every weekend, every night).
Look for temporal correlation in the min points.
- Recommendation trigger: window adjustment (e.g., 7d → 28d smooths weekend traffic spikes)
  or objective reduction if the dips are expected.

**Sudden drops** — Step-change in SLI at a specific timestamp (deployment, config change).
Identify the onset timestamp and estimate error budget consumed by the event.
- Recommendation trigger: check alerting is configured; if budget consumed > 20% by a single
  event, consider tighter fastBurn thresholds.

**Budget exhaustion rate** — Project when the error budget will reach 0 based on the current
burn rate from Step 3. Formula:
  `days_until_exhausted = budget_remaining_pct / (burn_rate * 100 / window_days)`
- Recommendation trigger: if < 7 days remain, flag as urgent; route to slo-investigate.

### Step 6: Generate Advisory Recommendations

Produce numbered recommendations. Each recommendation requires:
1. A specific change (what to do)
2. Supporting data (why — current value vs. proposed value)
3. Expected outcome

**Objective tuning**

If `mean_sli < objective - 0.005` (more than 0.5 pp below the objective):
- Suggest lowering the objective to `floor(mean_sli * 1000) / 1000` (rounded down to 3 dp).
- Include: current objective, observed mean SLI, proposed objective.
- Rationale: the SLO is chronically breaching due to an unrealistic target.

If `mean_sli > objective + 0.010` (more than 1 pp above the objective):
- Suggest tightening the objective toward `mean_sli - 0.005`.
- Include: current objective, observed mean SLI, proposed objective.
- Rationale: the SLO is trivially satisfied; tighten to reflect achievable performance.

**groupByLabels addition (ratio query type only)**

If `spec.query.ratio.groupByLabels` is empty or absent:
- Recommend adding dimensional labels such as `cluster`, `service`, `endpoint`, or
  `status_code` depending on what labels exist in the underlying metric series.
- Rationale: without groupByLabels, all dimensions are collapsed — the SLO cannot identify
  which dimension is causing a breach.

**Alerting configuration**

If `spec.alerting` is absent or empty:
- Recommend configuring fastBurn (page) and slowBurn (ticket) alerts.
- Example thresholds: fastBurn `burnRateThreshold: 14.4` over 1h (consumes 2% budget/hour),
  slowBurn `burnRateThreshold: 1` over 6h.

If alerting is configured and current burn rate (from Step 3) has been above 2x for the past
7 days (compare burn rate from status with recent timeline values):
- Recommend reviewing alerting thresholds — existing alerts may not be firing despite sustained
  budget drain.
- Include: current burn rate, alert threshold from definition, observed duration above 2x.

**Window adjustment**

If the SLO window is 7d and periodic dips are detected (weekend pattern):
- Recommend switching to 28d to smooth the variability.
- Include: current window, dip frequency, estimated improvement in budget consumption.

If the SLO window is 28d or 30d and `mean_sli` is very stable (std_dev < 0.001):
- Note the window is appropriate; no change needed.

### Step 7: Present Recommendations and Route to slo-manage

Present all recommendations as advisory text. Do not apply any changes.

After presenting recommendations, ask:
> "Would you like me to apply any of these recommendations? If so, I'll switch to slo-manage
> to pull the current definition and implement the changes with a dry-run first."

If the user confirms, invoke the slo-manage skill to handle the update workflow.

## Output Format

```
SLO: <name>
UUID: <uuid>
Objective: <value> over <window>
Analysis period: now-28d to now

SLI Statistics (28d):
  Mean: <value>   Min: <value>   Max: <value>
  Std dev: <value>

Current Status:
  SLI: <value>   Budget remaining: <pct>%   Burn rate: <value>x
  SLI (1h): <value>   SLI (1d): <value>

[28-day timeline graph]

Trend classification: <Sustained decline | Periodic dips | Sudden drops | Stable>
<One sentence describing the dominant pattern with supporting data>

Advisory Recommendations:

1. <Recommendation title>
   Current: <value>
   Proposed: <value>
   Why: <rationale with numbers>

2. <Recommendation title>
   ...

[If no recommendations apply:]
No objective or alerting changes recommended. The SLO configuration appears well-calibrated
for the observed performance over the past 28 days.

---
To apply a recommendation: slo-manage will pull the definition and apply the change with
a dry-run. Confirm which recommendation(s) you want to apply.
```

## Error Handling

Collect errors; report them at the end of the analysis, not interleaved with findings.

- **`gcx slo definitions get` fails (not found)**: Confirm the UUID and context.
  Run `gcx slo definitions list` to show available SLOs.

- **Timeline returns NODATA**: Recording rule metrics may not be populating. Check the
  destination datasource configuration. Proceed with raw metric queries in Step 4. If raw
  metrics also return NODATA, report the data gap and recommend verifying that the SLO
  recording rules are evaluating correctly.

- **Datasource UID not in definition**: Run `gcx datasources list --type prometheus`
  and present the list to the user. Do not block the analysis — use the remaining timeline
  data from Step 2.

- **Timeline data < 7 days of points**: The SLO may be newly created. Note the limited
  analysis window, proceed with available data, and suppress trend classifications that
  require 7+ days of data.

- **Status returns BREACHING**: Note the breach in the output. Include budget exhaustion
  rate in the recommendations. Route to slo-investigate for deeper root cause analysis if
  the user wants to understand why the SLO is breaching (not just optimize it).

- **gcx command not found or auth error**: Check `gcx config view` to verify
  the active context and credentials.
