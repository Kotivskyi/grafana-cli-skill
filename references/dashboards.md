> **Reference doc — read on demand.** Vendored and consolidated from the
> [grafana/gcx](https://github.com/grafana/gcx) Claude plugin. This file is NOT a
> skill; it loads only when the `grafana-cli` skill points you here.
>
> Create dashboards with a snapshot feedback loop, and operate existing dashboards (list/pull/push/promote/restore/delete).

# Dashboards


<!-- ===== from gcx plugin skill: create-dashboard/SKILL.md ===== -->
# Create Dashboard


# Create Dashboard

Create dashboards as an iterative product workflow, not as a one-shot manifest
write. The loop is:

```text
understand goal → discover data → author dashboard → validate/push → snapshot → inspect → revise
```

A dashboard creation task is not complete after `push` succeeds. It is complete
only after the dashboard has been visually checked, or after you report exactly
why the snapshot step is blocked.

For pure operations on existing dashboards — list, search, pull, push, promote,
restore, delete, or one-off snapshot — use `manage-dashboards` instead.

## Hard Rules

- Do not create dashboards in an arbitrary/default folder. If the target
  context or folder is ambiguous and the operation will write to Grafana, ask
  one concise question.
- If the user gives a context, folder, datasource, or dashboard title, proceed
  with stated assumptions instead of running a long clarification round.
- Verify the active gcx context before writes.
- Verify datasources, metrics, labels, and log fields before adding panels. Do
  not invent PromQL, LogQL, datasource UIDs, label names, or folder UIDs.
- Prefer existing project conventions. If the repo already has
  grafana-foundation-sdk builders, generated manifests, or a dashboards
  registry, follow that pattern.
- Use `gcx dashboards snapshot` for visual feedback. After rendering a PNG,
  inspect the image with the available image/read tool; do not only report the
  file path.
- Iterate at least once after the first snapshot when there are obvious visual
  or data problems: login page, wrong variables, empty prime panels, title
  truncation, broken layout, unreadable legends, or poor top-screen triage.
- Prefer dedicated gcx commands over `gcx api`. Use raw API only when a needed
  operation has no dedicated command.

## Inputs to Establish

Collect only the missing inputs needed to start:

| Input | Needed for | Default if user is vague |
|-------|------------|--------------------------|
| Grafana context | Any read/write | Active gcx context after `gcx config current-context` |
| Folder | Dashboard creation | Ask; do not default to General silently |
| Audience | Dashboard shape | On-call/SRE triage audience |
| Entity scope | Queries/variables | Service/team/namespace from the user request |
| Datasource(s) | Panel queries | Infer from similar dashboards, then verify |
| Time range | Snapshot and query tests | `--since 6h` for operational dashboards |
| Storage path | Local files | Existing repo convention, else `./resources/dashboards/<name>.yaml` |

## Workflow

### 1. Verify context and permissions

```bash
gcx config current-context
gcx config check
gcx config list-contexts
```

Use `--context <name>` on subsequent commands when the user named a context and
you do not want to mutate global state.

Classify failures before continuing:

- config/connectivity failure → use `setup-gcx` first
- read 401/403 → missing dashboard/datasource read permissions
- write 403 → token lacks dashboard write permissions
- folder-specific write failure → wrong folder UID or folder permissions

### 2. Resolve folder and find local/live conventions

Find the target folder and similar dashboards before authoring.

```bash
# Folder/resource inventory. Use JSON for exact UIDs.
gcx resources get folders -o json

# Similar live dashboards are better than generic examples for variables,
# datasource UIDs, tags, units, and team conventions.
gcx dashboards search "<service-or-team-keyword>" -o json
gcx dashboards get <similar-dashboard-uid> -o json > /tmp/similar-dashboard.json
```

Extract useful patterns:

```bash
jq -r '.. | objects | select(.expr?) | .expr' /tmp/similar-dashboard.json | sort -u
jq '.spec.templating.list[]? | {name,type,query,current}' /tmp/similar-dashboard.json
jq '.spec.panels[]? | {id,title,type,gridPos}' /tmp/similar-dashboard.json
```

If local repository scans are appropriate under project rules, look for existing
dashboard builders/manifests and follow their style instead of creating a new
parallel convention.

### 3. Discover data before panels

Use the `explore-datasources` skill when datasource choice or metric inventory is
unclear. Minimum discovery for Prometheus/Loki dashboards:

```bash
gcx datasources list -o json
```

| Type | List names | Values for a specific name |
|------|-----------|---------------------------|
| Prometheus | `gcx datasources prometheus labels -d <uid> --label __name__` | `gcx datasources prometheus labels -d <uid> --label <label>` |
| Loki | `gcx datasources loki labels -d <uid>` | `gcx datasources loki labels -d <uid> --label <label>` |
| Tempo | `gcx datasources tempo labels -d <uid>` | `gcx datasources tempo labels -d <uid> -l <attr> --llm -o json [--scope span\|resource] [-q '<traceql>']` |
| Pyroscope | `gcx datasources pyroscope profile-types -d <uid>` then `labels -d <uid>` | `gcx datasources pyroscope labels -d <uid> --label <label>` |

Prometheus also has `gcx datasources prometheus metadata -d <uid>` for metric type and help text.
For Prometheus scoped label lookups, fall back to `gcx api "/api/datasources/proxy/<id>/api/v1/label/<label>/values?match[]=<selector>"`.
Other datasource types may have their own discovery subcommands — check `gcx datasources <type> --help` before using `gcx api`.

Check units, histogram buckets, status labels, route/operation labels, cluster
or namespace labels, and cardinality. Prefer `topk()` or aggregations for high
cardinality dimensions.

### 4. Design the dashboard story

Dashboards should answer a diagnostic question. Prefer a top-to-bottom story:

```text
Context and health → user impact → traffic/errors/latency → dependency path → resources → logs/traces links
```

Panel rules:

- Put the most actionable row in the first screen.
- Use variables for the entity scope users will actually change: cluster,
  namespace, service, route, tenant, datasource.
- Give every panel a clear title, unit, legend, and short description.
- Use thresholds only where they encode an operational decision.
- Collapse deep-dive/noisy rows by default.
- Avoid panels that are empty by design in the normal case unless the panel
  title/description says that empty is healthy.
- Add drilldown links when a panel naturally leads to logs, traces, or another
  dashboard.

Dashboard quality checklist, distilled from Grafana dashboard best practices:

- Define the dashboard's job before adding panels. If a panel does not support
  that job, remove it or move it to a collapsed deep-dive row.
- Prefer fewer, decision-oriented panels over metric inventory. The top row
  should answer "is there a problem and where should I look next?"
- Use consistent units, decimals, color semantics, thresholds, and legend names
  across panels.
- Keep variables useful but limited. Too many variables make snapshots and
  debugging ambiguous.
- Avoid unbounded/high-cardinality queries in default panels. Use aggregation,
  `topk()`, scoped variables, and sensible time ranges.
- Tune refresh and time ranges for the use case. Do not make expensive panels
  auto-refresh faster than the data or the user decision requires.
- Make empty states intentional: either empty means healthy and the description
  says so, or the panel should be fixed/removed.
- Validate readability at the expected viewport, not only the JSON structure.

### 5. Author the dashboard

Choose one authoring mode.

#### Mode A: Existing resources-as-code project

Follow the repo's established pattern. If a typed stub is needed, use the
`generate-resource-stubs` skill or:

```bash
gcx dev generate dashboards/<dashboard_file>.go
```

Then edit the generated builder and any registry/all-files required by the
project. Run the project's normal generation/build command before pushing.

#### Mode B: Standalone resource manifest

Start from the live schema instead of guessing fields:

```bash
gcx resources schemas dashboards -o json > /tmp/dashboard-schema.json
```

`gcx resources examples` is useful for resource types that ship examples, but
current dashboard authoring should not depend on an example being available.

Create a manifest such as `./resources/dashboards/<dashboard-name>.yaml`.
Use a stable slug-like `metadata.name` for the dashboard resource name/UID and a
human-readable `spec.title` for the displayed title.

```yaml
apiVersion: dashboard.grafana.app/v1beta1
kind: Dashboard
metadata:
  name: <stable-dashboard-slug>
spec:
  title: "<Human readable dashboard title>"
  tags: [gcx]
  timezone: browser
  schemaVersion: 36
  # folderUID: <folder-uid>
  templating:
    list: []
  panels: []
```

Fill in panels, variables, links, and layout using patterns discovered above.

### 6. Validate, dry-run, push, and verify

```bash
gcx resources validate -p <dashboard-path-or-dir> -o json
gcx resources push -p <dashboard-path-or-dir> --dry-run
gcx resources push -p <dashboard-path-or-dir>

# Verify the stored object. <name> is metadata.name.
gcx resources get dashboards/<name> -o json
```

If pushing into a directory that also contains folders, gcx orders folders before
dashboards automatically. If an existing dashboard is protected by a different
manager annotation, stop and explain; only use `--include-managed` when the user
explicitly wants gcx to take ownership.

### 7. Snapshot, inspect, and iterate

Render a full-dashboard snapshot with the same variables and time range a user
would use. Replace or omit the `--var` examples below so they match variables
actually defined in the dashboard.

```bash
mkdir -p ./snapshots
GCX_AGENT_MODE=true gcx dashboards snapshot <dashboard-name> \
  --output-dir ./snapshots \
  --since 6h \
  --var cluster=<cluster> \
  --var namespace=<namespace> \
  --width 1920 \
  --theme dark
```

Then read/open the PNG returned in `file_path`. Inspect for:

- login/error page instead of the dashboard
- wrong dashboard, wrong folder, wrong time range, or wrong variables
- empty top-row panels caused by bad queries or labels
- title truncation or legends consuming the panel
- overlapping panels, gaps, or poor row order
- unreadable high-cardinality series
- missing units/thresholds/descriptions
- too much chrome; consider a larger width or kiosk-style settings if available

Render individual panels when a panel is suspect:

```bash
GCX_AGENT_MODE=true gcx dashboards snapshot <dashboard-name> --panel <panel-id> \
  --output-dir ./snapshots --since 6h --width 1200 --height 700
```

If the snapshot reveals issues, edit the source, validate, push, and snapshot
again. Keep the loop short but real; one good visual correction is better than a
successful push with an unusable dashboard.

### 8. Final response

Report only the useful operational facts:

- assumptions made
- Grafana context and folder
- dashboard title and resource name/UID
- local source path
- validation/push result
- snapshot path(s) and what you observed
- iterations performed
- remaining issues or blockers

If snapshot failed, include the exact failure class: missing image renderer,
auth/RBAC, bad variables, rendering timeout, or command error. Do not claim the
dashboard was visually reviewed when it was not.


<!-- ===== from gcx plugin skill: manage-dashboards/SKILL.md ===== -->
# Manage Dashboards


# Manage Dashboards

Use `gcx` dedicated commands first. Only use `gcx api` when a dedicated command
cannot perform the requested operation.

## Routing

| User intent | Use |
|-------------|-----|
| Build a new dashboard from an idea, service, SLO, incident, or set of metrics | `create-dashboard` |
| Redesign layout, choose panels/queries, or visually iterate dashboard quality | `create-dashboard` |
| Generate a Go builder skeleton only | `generate-resource-stubs` |
| Convert an existing live dashboard to Go code | `import-dashboards` |
| List, search, inspect, delete, restore, pull, push, validate, promote, or snapshot existing dashboards | this skill |
| Configure gcx/auth first | `setup-gcx` |

## Preflight for Mutations

Before any create/update/delete/push/restore operation:

```bash
gcx config current-context
gcx config check
```

Use `--context <name>` when the user named a target environment. Do not switch
the global context unless the user asked for it.

For writes, read current state first and preserve folder/manager intent:

```bash
gcx dashboards get <dashboard-name> -o json
gcx resources get folders -o json
```

Manager boundary: gcx protects resources managed by another tool. If a push
fails because of `grafana.app/managed-by`, stop and ask/confirm before using
`--include-managed`.

## Typical Update Workflow

1. Preflight — `gcx config check`, then fetch current state with `gcx dashboards get <name> -o json`
2. Edit — write the modified YAML locally
3. Validate and push — `gcx resources validate -p <path> -o json`, `gcx resources push -p <path> --dry-run`, `gcx resources push -p <path>`
4. Verify — `gcx dashboards get <name> -o json`

## Operation Reference

Use JSON/YAML for programmatic work and table/wide output for human summaries.

| Operation | Command pattern |
|-----------|-----------------|
| List datasources | `gcx datasources list -o json` |
| Prometheus metric names | `gcx datasources prometheus labels -d <uid> --label __name__` |
| Prometheus label values | `gcx datasources prometheus labels -d <uid> --label <label>` |
| Prometheus metric metadata | `gcx datasources prometheus metadata -d <uid>` |
| Loki label names | `gcx datasources loki labels -d <uid>` |
| Loki label values | `gcx datasources loki labels -d <uid> --label <label>` |
| Tempo attribute names | `gcx datasources tempo labels -d <uid>` |
| Tempo attribute values | `gcx datasources tempo labels -d <uid> -l resource.service.name --llm -o json` |
| Pyroscope profile types | `gcx datasources pyroscope profile-types -d <uid>` |
| Pyroscope label values | `gcx datasources pyroscope labels -d <uid> --label service_name` |
| Other datasource types | Check `gcx datasources <type> --help` for dedicated subcommands before using `gcx api` |
| List dashboards | `gcx dashboards list -o wide` |
| Search by text/tag/folder | `gcx dashboards search "<query>" --tag <tag> --folder <folder-name> -o json` |
| Get one dashboard | `gcx dashboards get <dashboard-name> -o json` |
| Create from finished file | `gcx dashboards create -f <dashboard.yaml>` |
| Update from finished file | `gcx dashboards update <dashboard-name> -f <dashboard.yaml>` |
| Delete with confirmation | `gcx dashboards delete <dashboard-name>` |
| Delete non-interactively | `gcx dashboards delete <dashboard-name> --yes` |
| Version history | `gcx dashboards versions list <dashboard-name>` |
| Restore version | `gcx dashboards versions restore <dashboard-name> <version> --message "<why>"` |
| Pull dashboards/folders | `gcx resources pull dashboards folders -p <dir> -o yaml` |
| Pull one dashboard | `gcx resources pull dashboards/<dashboard-name> -p <dir> -o yaml` |
| Validate local files | `gcx resources validate -p <path> -o json` |
| Preview push | `gcx resources push -p <path> --dry-run` |
| Push local files | `gcx resources push -p <path>` |
| Delete by selector | `gcx resources delete dashboards/<dashboard-name>` |
| Edit in `$EDITOR` | `gcx resources edit dashboards/<dashboard-name> -o yaml` |
| List resource kinds | `gcx resources schemas` |

`<dashboard-name>` is the dashboard resource name (`metadata.name`), which is
also the value accepted by `gcx dashboards snapshot`.

## Pull/Push Notes

- Pull output directories may include API version/group in their path. Use the
  paths printed by gcx; do not assume a fixed `dashboards/` directory shape.
- When a directory contains folders and dashboards, gcx pushes folders first.
- Use `--on-error abort` when later resources depend on earlier ones and partial
  progress would be confusing.
- Dry-run before writing to production unless the user explicitly opts out.

## Snapshots

```bash
GCX_AGENT_MODE=true gcx dashboards snapshot <dashboard-name> --output-dir ./snapshots --since 6h
# With variables:
GCX_AGENT_MODE=true gcx dashboards snapshot <dashboard-name> --output-dir ./snapshots --since 6h --var cluster=prod
```

Read the returned `file_path` PNG and summarize what you see; do not just report the path.

Troubleshooting: `plugin not found`/renderer 500 = image renderer unavailable; wrong data = inspect
template variables and rerun with `--var`; auth errors = check `gcx config check`.

## Version Restore Safety

Restore performs a read of historical content and writes a new current revision.
Always include a message and verify afterwards:

```bash
gcx dashboards versions list <dashboard-name> --limit 10
gcx dashboards versions restore <dashboard-name> <version> \
  --message "Restore known-good dashboard after <reason>"
gcx dashboards get <dashboard-name> -o json
```

A conflict or 409 means someone changed the dashboard concurrently. Re-fetch,
review the newest version, and retry only if the restore is still correct.

## Common Failure Handling

| Symptom | Action |
|---------|--------|
| `gcx config check` fails | Use `setup-gcx` before dashboard operations |
| `gcx resources get datasources` selector error | Use `gcx datasources list` instead — `datasource.grafana.app` is not registered on all instances |
| Dashboard not found | Search first; confirm `metadata.name`, not just title |
| Folder filter does not work with list | Use `gcx dashboards search --folder <folder-name>` |
| Push blocked by manager metadata | Ask before `--include-managed` |
| Validation fails | Fix local file; do not push invalid resources |
| Snapshot returns wrong variables | Inspect templating and pass `--var name=value` |
| Snapshot unavailable | Report renderer/auth blocker; do not claim visual review |

## References

- [`references/resource-operations.md`](references/resource-operations.md) —
  selector syntax, pull/push/validate flags, and `gcx dev serve` details.
- [`references/resource-model.md`](references/resource-model.md) — resource
  structure, manager metadata, folder ordering, and lifecycle behavior.


<!-- ===== from gcx plugin skill: manage-dashboards/references/resource-model.md ===== -->
# Resource Model

# Grafana Resource Model

This document describes how Grafana resources are structured and how they relate to each other.

## Resource Structure

All Grafana resources follow Kubernetes-style conventions:

```yaml
apiVersion: dashboard.grafana.app/v1alpha1
kind: Dashboard
metadata:
  name: my-dashboard
  namespace: default  # org-id (on-prem) or stack-id (cloud)
  uid: abc123
  annotations:
    grafana.app/managed-by: gcx
    grafana.app/source-file: /path/to/dashboard.yaml
    grafana.app/source-format: yaml
spec:
  # Dashboard specification
  title: "My Dashboard"
  panels: [...]
```

### Key Fields

- **apiVersion**: Format is `{resource}.{group}/{version}` (e.g., `dashboard.grafana.app/v1alpha1`)
- **kind**: Resource type (Dashboard, Folder, Datasource, etc.)
- **metadata.name**: Human-readable name
- **metadata.uid**: Unique identifier (required for updates, auto-generated for creates)
- **metadata.namespace**: Organization ID (on-prem) or Stack ID (Grafana Cloud)
- **metadata.annotations**: Metadata about management and source
- **spec**: Resource-specific configuration

## Resource Relationships

### Hierarchical Dependencies

```
Grafana Instance
├── Organizations (on-prem) / Stacks (cloud)
    ├── Folders
    │   └── Dashboards (must reference parent folder)
    ├── Datasources
    ├── Alert Rules
    ├── Contact Points
    └── Notification Policies
```

### Dependency Rules

1. **Folders → Dashboards**: Dashboards can optionally belong to a folder
   - Dashboard `spec.folderUID` must reference an existing folder UID
   - gcx pushes folders before dashboards to ensure dependencies exist
   - Dashboards without folderUID go to the "General" folder

2. **Datasources → Dashboards**: Dashboard panels reference datasources by UID
   - Panel `datasource.uid` must match an existing datasource UID
   - Datasources should exist before pushing dashboards that reference them

3. **Alert Rules → Datasources**: Alert rules query datasources
   - Alert rule queries reference datasource UIDs
   - Datasources must exist before creating alerts

4. **Alert Rules → Folders**: Alert rules can be organized in folders
   - Similar to dashboards, optional folder relationship

## Resource Groups

Grafana organizes resources into API groups:

### Core Resources
- **dashboard.grafana.app**: Dashboards, folders
- **datasource.grafana.app**: Datasources (generic)
- **prometheus.datasource.grafana.app**: Prometheus-specific operations
- **loki.datasource.grafana.app**: Loki-specific operations

### Alerting Resources
- **alerting.grafana.app**: Alert rules, contact points, notification policies
- **notifications.grafana.app**: Notification templates

### Access Control
- **iam.grafana.app**: Service accounts, API keys (read-only in gcx)
- **team.grafana.app**: Teams and permissions

### Excluded Groups
gcx excludes certain groups from normal operations:
- **featuretoggle.grafana.app**: Internal feature flags
- **iam.grafana.app**: Sensitive access control (requires special handling)

## Manager Metadata

Resources track which tool manages them:

```yaml
metadata:
  annotations:
    grafana.app/managed-by: gcx
    grafana.app/source-file: ./resources/dashboards/my-dashboard.yaml
    grafana.app/source-format: yaml
```

### Manager Behavior

- **Resources created by gcx**: Can be freely modified by gcx
- **Resources created by UI/Terraform/other**: Protected by default
  - Use `--include-managed` to modify (use with caution)
  - Prevents accidental overwrites from different tools

### Three-Way Merge (Future)

Currently gcx uses simple upsert logic. Future versions will implement proper three-way merge:
- Track field ownership by manager
- Allow multiple managers to coexist
- Detect and resolve conflicts
- Similar to `kubectl apply` behavior

## Resource Versioning

### API Versions

Resources can have multiple API versions:
- **v1alpha1**: Alpha version, subject to breaking changes
- **v1beta1**: Beta version, more stable
- **v1**: Stable version (when available)

gcx uses **preferred version** by default (typically latest stable version).

### Resource Versions (Future)

Currently gcx does not track `resourceVersion` for optimistic locking. Future versions will:
- Include `resourceVersion` in metadata
- Detect concurrent modifications
- Retry on conflict with exponential backoff

## Discovery System

gcx dynamically discovers available resources using Grafana's API:

```bash
# Discover what's available
gcx resources schemas
```

Discovery process:
1. Calls Grafana's `ServerGroupsAndResources` API
2. Builds index of available resource types by GVK (Group, Version, Kind)
3. Determines preferred version for each resource type
4. Filters out excluded groups (featuretoggle, iam, etc.)
5. Caches results for subsequent operations

## Push Order

When pushing multiple resources, gcx ensures correct order:

1. **Phase 1 - Folders**: Create folders first
2. **Phase 2 - Other Resources**: Create dashboards, datasources, etc.
3. **Concurrent Operations**: Resources within same phase pushed concurrently (default 10 concurrent)

Example:
```bash
# This automatically handles ordering
gcx resources push dashboards folders

# Internally:
# 1. Pushes all folders first
# 2. Then pushes dashboards (which may reference folders)
```

## Source Tracking

gcx tracks where resources came from:

```yaml
metadata:
  annotations:
    grafana.app/source-file: ./resources/dashboards/my-dashboard.yaml
    grafana.app/source-format: yaml
```

Benefits:
- Round-trip preservation: Pull/push maintains original format
- Error context: Error messages include file path
- Debugging: Know which file caused an issue

## Resource Filtering

gcx supports flexible resource selection:

### By Kind
```bash
gcx resources pull dashboards
gcx resources pull dashboards folders
```

### By UID
```bash
gcx resources pull dashboards/my-dashboard-uid
gcx resources pull dashboards/uid1,uid2,uid3
```

### By Version
```bash
# Preferred version (default)
gcx resources pull dashboards

# All versions
gcx resources pull dashboards --all-versions

# Specific version
gcx resources pull dashboards.v1alpha1.dashboard.grafana.app
```

## Memory Considerations

gcx loads all resources into memory during operations:
- **Typical usage**: ~1MB per 100 dashboards
- **Practical limit**: ~10,000 resources before memory pressure
- **Mitigation**: Use selective pulling (specific resource types or UIDs)

Future versions may add streaming support for very large deployments.

## Resource Lifecycle

### Create
```bash
# Create new resource from file
gcx resources push -p ./my-dashboard.yaml
```
- UID auto-generated if not specified
- Manager metadata added automatically
- Folders created before dashboards

### Read
```bash
# Get resource from Grafana
gcx resources pull dashboards/my-dashboard-uid
```
- Fetches current state from Grafana
- Includes all metadata
- Format preserved if previously pulled

### Update
```bash
# Modify and push back
gcx resources edit dashboards/my-dashboard-uid
gcx resources push
```
- Requires existing UID in metadata
- Only gcx-managed resources (unless `--include-managed`)
- Server-managed fields stripped before update

### Delete
```bash
# Remove from Grafana
gcx resources delete dashboards/my-dashboard-uid
```
- Permanent deletion from Grafana
- Does not delete local files
- No dependency checking (dashboards not deleted when folder deleted)

## Best Practices

1. **Use UIDs consistently**: Always reference resources by UID, not name
2. **Respect manager boundaries**: Don't mix gcx with UI/Terraform for same resources
3. **Folders before dashboards**: Always push folders before dashboards that reference them
4. **Selective pulling**: Pull only what you need to reduce memory usage
5. **Version control**: Commit resources to git for history and collaboration
6. **Dry-run first**: Use `--dry-run` before production pushes
7. **Context per environment**: Create separate context for dev/staging/prod
8. **Source format**: Choose JSON or YAML and stick with it for consistency


<!-- ===== from gcx plugin skill: manage-dashboards/references/resource-operations.md ===== -->
# Resource Operations

# Resource Operations Reference

<!-- Flag names and defaults verified against gcx source as of T1 audit (2026-03-07).
     Source files: cmd/gcx/resources/get.go, push.go, pull.go, delete.go, edit.go,
     validate.go, serve.go. Do not update examples without re-auditing the CLI. -->

This file documents the full flag set and usage patterns for each `gcx resources`
subcommand, the selector syntax, and the `serve` live development workflow.

---

## Selector Syntax

Selectors are positional arguments passed to commands that accept `[RESOURCE_SELECTOR]...`.
They control which resources the command operates on.

### Kind Selector

Targets all resources of a given kind. The kind name is the plural resource name as
reported by `gcx resources schemas`.

```bash
gcx resources get dashboards
gcx resources pull dashboards
gcx resources delete dashboards --force
```

### UID Selector

Targets a single resource by its UID. Format: `<kind>/<uid>`.

```bash
gcx resources get dashboards/my-dashboard-uid
gcx resources edit dashboards/my-dashboard-uid
gcx resources delete dashboards/my-dashboard-uid
```

### Glob Pattern

Targets resources whose UID matches a glob pattern. Use `*` for any substring within a
UID segment.

```bash
gcx resources get dashboards/my-*
gcx resources pull dashboards/prod-*
gcx resources delete dashboards/temp-* --dry-run
```

### Multi-Selector

Pass multiple selectors as separate positional arguments to target more than one kind or
UID set in a single command. Selectors are evaluated independently and their results are
merged.

```bash
# All dashboards and all folders
gcx resources get dashboards folders

# Two specific dashboards plus all folders
gcx resources get dashboards/uid-a dashboards/uid-b folders
```

---

## `gcx resources get`

Fetch and display resources from Grafana.

### Flags

| Flag | Short | Default | Values | Description |
|------|-------|---------|--------|-------------|
| `--output` | `-o` | `text` | `text`, `wide`, `json`, `yaml` | Output format |
| `--on-error` | | `fail` | `ignore`, `fail`, `abort` | Error handling policy (see below) |

### Usage

```bash
# List all dashboards as a table
gcx resources get dashboards

# Get a specific dashboard in YAML
gcx resources get dashboards/my-uid -o yaml

# Get all folders in JSON (useful for scripting)
gcx resources get folders -o json

# Get dashboards and folders together, wide output
gcx resources get dashboards folders -o wide

# Get dashboards matching a glob, ignore per-resource errors
gcx resources get dashboards/prod-* --on-error ignore
```

---

## `gcx resources push`

Write local resource files to Grafana. Handles folder/dashboard topological ordering
automatically: folders are pushed level-by-level before dashboards when both are present.

### Flags

| Flag | Short | Default | Values | Description |
|------|-------|---------|--------|-------------|
| `--path` | `-p` | `./resources` | path (repeatable) | Directories or files to read from |
| `--max-concurrent` | | `10` | integer | Maximum parallel push operations |
| `--on-error` | | `fail` | `ignore`, `fail`, `abort` | Error handling policy |
| `--dry-run` | | `false` | bool | Validate and plan without writing |
| `--omit-manager-fields` | | `false` | bool | Strip `grafana.app/managed-by` annotation before push |
| `--include-managed` | | `false` | bool | Push resources managed by other tools (overrides protection) |

### Usage

```bash
# Push everything under ./resources (default path)
gcx resources push

# Push from a specific directory
gcx resources push -p ./dashboards

# Push from multiple directories
gcx resources push -p ./dashboards -p ./folders

# Dry run: show what would change without writing
gcx resources push --dry-run

# Push and override resources managed by other tools
gcx resources push --include-managed

# Push with abort-on-first-error and limited concurrency
gcx resources push --on-error abort --max-concurrent 5
```

### Manager Metadata Behavior

When gcx pushes a resource it sets the annotation:

```yaml
annotations:
  grafana.app/managed-by: gcx
```

Resources that carry a different `grafana.app/managed-by` value (set by Terraform, the
Grafana UI, or another tool) are **protected by default**. gcx will refuse to push
over them unless `--include-managed` is passed. This prevents accidental overwrites of
resources managed by other systems.

---

## `gcx resources pull`

Download resources from Grafana and write them to local files.

### Flags

| Flag | Short | Default | Values | Description |
|------|-------|---------|--------|-------------|
| `--output` | `-o` | `json` | `json`, `yaml` | On-disk file format for written resources |
| `--on-error` | | `fail` | `ignore`, `fail`, `abort` | Error handling policy |
| `--path` | `-p` | `./resources` | path | Directory to write resource files into |
| `--include-managed` | | `false` | bool | Also pull resources managed by other tools |

### Usage

```bash
# Pull all dashboards into ./resources (JSON format)
gcx resources pull dashboards

# Pull to a custom directory in YAML format
gcx resources pull dashboards -p ./my-dashboards -o yaml

# Pull dashboards and folders together
gcx resources pull dashboards folders

# Pull a specific dashboard
gcx resources pull dashboards/my-uid

# Pull resources regardless of who manages them
gcx resources pull dashboards --include-managed
```

---

## `gcx resources delete`

Delete resources from Grafana.

### Flags

| Flag | Short | Default | Values | Description |
|------|-------|---------|--------|-------------|
| `--on-error` | | `fail` | `ignore`, `fail`, `abort` | Error handling policy |
| `--max-concurrent` | | `10` | integer | Maximum parallel delete operations |
| `--force` | | `false` | bool | Required when using kind-only selectors (deletes all of that kind) |
| `--dry-run` | | `false` | bool | Show what would be deleted without deleting |
| `--path` | `-p` | none | path (repeatable) | Delete resources listed in files at this path |
| `--yes` | `-y` | `false` | bool | Skip confirmation prompt for destructive operations |

### Usage

```bash
# Delete a specific dashboard (no --force needed for UID selectors)
gcx resources delete dashboards/my-uid

# Delete all dashboards matching a glob — dry run first
gcx resources delete dashboards/temp-* --dry-run
gcx resources delete dashboards/temp-* -y

# Delete all dashboards of a kind (requires --force as a safety gate)
gcx resources delete dashboards --force --dry-run
gcx resources delete dashboards --force -y

# Delete resources from local files
gcx resources delete -p ./old-dashboards -y
```

> **Safety**: Kind-only selectors require `--force` to prevent accidental mass-deletion.
> Always use `--dry-run` first when deleting by glob or kind.

---

## `gcx resources edit`

Open a single resource in `$EDITOR` for in-place editing, then push the updated resource
back to Grafana.

### Flags

| Flag | Short | Default | Values | Description |
|------|-------|---------|--------|-------------|
| `--output` | `-o` | `json` | `json`, `yaml` | Format used in the editor buffer |

### Usage

```bash
# Edit a dashboard in the default format (JSON)
gcx resources edit dashboards/my-uid

# Edit using YAML in the editor
gcx resources edit dashboards/my-uid -o yaml
```

Edit accepts exactly one positional selector. The resource is fetched, opened in
`$EDITOR`, and pushed back on save. Exiting without changes is a no-op.

---

## `gcx resources validate`

Validate local resource files against the Grafana API schema without writing anything.

### Flags

| Flag | Short | Default | Values | Description |
|------|-------|---------|--------|-------------|
| `--output` | `-o` | `text` | `text`, `json`, `yaml` | Output format for validation results |
| `--path` | `-p` | `./resources` | path (repeatable) | Directories or files to validate |
| `--max-concurrent` | | `10` | integer | Maximum parallel validation operations |
| `--on-error` | | `fail` | `ignore`, `fail`, `abort` | Error handling policy |

### Usage

```bash
# Validate everything under ./resources
gcx resources validate

# Validate a specific directory
gcx resources validate -p ./dashboards

# Validate and output results as JSON (useful in CI)
gcx resources validate -o json

# Validate from multiple directories
gcx resources validate -p ./dashboards -p ./folders
```

---

## `gcx dev serve`

Start a live development server that watches local resource files and hot-reloads them
into Grafana as they change. The browser refreshes automatically when a resource is
updated.

### Flags

| Flag | Short | Default | Values | Description |
|------|-------|---------|--------|-------------|
| `--address` | | `0.0.0.0` | host | Address to bind the dev server to |
| `--port` | | `8080` | integer | Port to bind the dev server to |
| `--watch` | `-w` | none | path (repeatable) | Additional paths to watch for changes |
| `--no-watch` | | `false` | bool | Disable file watching (serve once and exit) |
| `--script` | `-S` | none | path | Script to run to generate the resource |
| `--script-format` | `-f` | `json` | `json`, `yaml` | Output format expected from the script |
| `--max-concurrent` | | `10` | integer | Maximum parallel push operations on reload |

Positional arguments are resource directories to serve.

### Live Dev Server Workflow

The `serve` command creates a tight edit-preview loop for dashboard development:

1. **Start the server** — gcx watches the resource directories and listens for
   browser connections.
2. **Edit a resource file** — change the JSON/YAML on disk (manually or via a script).
3. **Hot reload** — gcx detects the file change, pushes the updated resource to
   Grafana, and signals connected browsers to refresh the dashboard panel view.
4. **Browser preview** — open `http://localhost:8080` (or the configured address/port)
   to see the live Grafana panel. The preview refreshes automatically on each save.

```
Developer          gcx serve       Grafana API        Browser
    |                     |                    |                 |
    |-- edit file ------->|                    |                 |
    |                     |-- push resource -->|                 |
    |                     |<-- 200 OK ---------                 |
    |                     |-- ws: reload signal --------------->|
    |                     |                    |<-- GET panel ---|
```

### Usage

```bash
# Serve resources from the default directory (./resources)
gcx dev serve .

# Serve a specific directory
gcx dev serve ./dashboards

# Serve with a custom port, watch additional path
gcx dev serve ./dashboards --port 9090 -w ./shared-panels

# Serve a script-generated resource (re-runs script on each file change)
gcx dev serve . --script ./generate-dashboard.sh --script-format json

# Serve without watching (push once and exit)
gcx dev serve ./dashboards --no-watch
```

---

## `--on-error` Policy Reference

All commands that process multiple resources accept `--on-error` to control behavior when
an individual resource operation fails.

| Value | Behavior | Exit Code |
|-------|----------|-----------|
| `fail` | Continue processing remaining resources; exit non-zero if any failed | 1 if any failed |
| `ignore` | Continue processing remaining resources; always exit zero | 0 |
| `abort` | Stop immediately on first failure; exit non-zero | 1 |

**Default**: `fail` — processes all resources and reports failures at the end without
stopping the batch.

Use `ignore` in CI pipelines where partial success is acceptable. Use `abort` when
subsequent operations depend on all prior operations succeeding (e.g., folder creation
before dashboard push in a multi-step script).
