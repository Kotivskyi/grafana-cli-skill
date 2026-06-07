> **Reference doc — read on demand.** Vendored and consolidated from the
> [grafana/gcx](https://github.com/grafana/gcx) Claude plugin. This file is NOT a
> skill; it loads only when the `grafana-cli` skill points you here.
>
> Scaffold a gcx project, generate typed Go resource stubs, and import existing dashboards into builder code.

# Resources-as-Code (Go / Foundation SDK)


<!-- ===== from gcx plugin skill: scaffold-project/SKILL.md ===== -->
# Scaffold Project


# Scaffold a gcx Project

Scaffold a new Go project for managing Grafana resources as code using
`gcx dev scaffold`.

## Prerequisites

Verify gcx is installed:

```bash
gcx --version
```

If missing, see the `setup-gcx` skill.

## Scaffolding

### Interactive Mode (recommended for first-time users)

```bash
gcx dev scaffold
```

Prompts for:
- **Project name** — becomes the directory name (kebab-cased)
- **Go module path** — e.g. `github.com/myorg/my-dashboards`

### Non-Interactive Mode

```bash
gcx dev scaffold --project my-dashboards --go-module-path github.com/myorg/my-dashboards
```

## What Gets Generated

```
my-dashboards/
├── .github/workflows/deploy.yaml   # CI/CD workflow for gcx push
├── .gitignore
├── go.mod
├── main.go                         # Entrypoint — registers all resources
├── internal/
│   └── dashboards/
│       ├── all.go                  # Registry function returning all manifests
│       └── sample.go              # Example dashboard using foundation-sdk builders
└── README.md
```

## Next Steps After Scaffolding

1. `cd my-dashboards && go mod tidy`
2. Configure gcx: `gcx config set server <URL>` and `gcx config set token <TOKEN>`
3. Edit `internal/dashboards/sample.go` or generate new stubs with `gcx dev generate`
4. Push to Grafana: `gcx resources push`

## Common Issues

| Issue | Fix |
|-------|-----|
| `go mod tidy` fails | Ensure Go 1.24+ is installed |
| Project name has spaces | Names are auto-kebab-cased; spaces become hyphens |
| Want to add alert rules | Create `internal/alerts/` and use `gcx dev generate alerts/my-rule.go` |


<!-- ===== from gcx plugin skill: generate-resource-stubs/SKILL.md ===== -->
# Generate Resource Stubs


# Generate Typed Resource Stubs

Generate ready-to-edit Go files for dashboards and alert rules using
`gcx dev generate`. The generated code uses the grafana-foundation-sdk
builder pattern and compiles without modification.

This skill stops at scaffolding. If the task is to decide which dashboard
panels, variables, queries, and layout should exist, use `create-dashboard`
after generating the stub.

## Quick Start

```bash
# Dashboard stub
gcx dev generate dashboards/my-service-overview.go

# Alert rule stub
gcx dev generate alerts/high-cpu-usage.go

# Batch generation
gcx dev generate dashboards/a.go dashboards/b.go alerts/c.go
```

## How Type Inference Works

The resource type is inferred from the **immediate parent directory**:

| Directory | Type |
|-----------|------|
| `dashboards/` or `dashboard/` | dashboard |
| `alerts/`, `alertrules/`, or `alertrule/` | alertrule |

Override with `--type` when the directory doesn't match:

```bash
gcx dev generate internal/monitoring/cpu-alert.go --type alertrule
```

## Output

- Filename is normalized to snake_case: `my-dashboard.go` → `my_dashboard.go`
- Function name is CamelCase: `my-dashboard` → `MyDashboard()`
- Package name is derived from the parent directory

## After Generation: Building Real Dashboards

The generated stub is a starting point. See `references/foundation-sdk-guide.md`
for the full builder API reference to customize your dashboards and alerts.

### Dashboard Customization Cheat Sheet

```go
import (
    dashboard "github.com/grafana/grafana-foundation-sdk/go/dashboardv2beta1"
    "github.com/grafana/grafana-foundation-sdk/go/prometheus"
    "github.com/grafana/grafana-foundation-sdk/go/timeseries"
)

builder := dashboard.NewDashboardBuilder("My Dashboard").
    Tags([]string{"team:platform", "env:production"}).
    Editable(true).
    // Add a panel
    Panel("requests-panel",
        dashboard.NewPanelBuilder().
            Title("Request Rate").
            Visualization(timeseries.NewVisualizationBuilder()).
            Data(
                dashboard.NewQueryGroupBuilder().
                    Target(
                        dashboard.NewTargetBuilder().Query(
                            prometheus.NewDataqueryBuilder().
                                Expr(`rate(http_requests_total[$__rate_interval])`).
                                LegendFormat("{{method}} {{status}}"),
                        ),
                    ),
            ),
    ).
    // Layout
    AutoGridLayout(
        dashboard.AutoGrid().
            WithItem("requests-panel"),
    )

return dashboard.Manifest("my-dashboard", builder)
```

### Alert Rule Customization Cheat Sheet

```go
import (
    "github.com/grafana/grafana-foundation-sdk/go/alerting"
    "github.com/grafana/grafana-foundation-sdk/go/resource"
)

rule := alerting.NewRuleBuilder("High CPU Usage").
    Condition("A").
    For("5m").
    FolderUID("my-folder").
    RuleGroup("cpu-alerts").
    Labels(map[string]string{
        "severity": "critical",
        "team":     "platform",
    }).
    Annotations(map[string]string{
        "summary":     "CPU usage above 90% for 5 minutes",
        "description": "Instance {{ $labels.instance }} has high CPU usage.",
    })
```

## Common Issues

| Issue | Fix |
|-------|-----|
| "cannot infer resource type" | Directory name doesn't match known types; use `--type dashboard` or `--type alertrule` |
| "file already exists" | Delete the existing file first or use a different name |
| Need to add to registry | Manually add the function call to your `All()` function in `all.go` |


<!-- ===== from gcx plugin skill: generate-resource-stubs/references/foundation-sdk-guide.md ===== -->
# Foundation SDK Guide

# Grafana Foundation SDK — Go Builder Reference (v0.0.12)

Reference for building dashboards and alerts using `grafana-foundation-sdk/go`.

## Import Paths

```go
import (
    dashboard "github.com/grafana/grafana-foundation-sdk/go/dashboardv2beta1"
    "github.com/grafana/grafana-foundation-sdk/go/resource"
    "github.com/grafana/grafana-foundation-sdk/go/alerting"
    // Visualization types
    "github.com/grafana/grafana-foundation-sdk/go/timeseries"
    "github.com/grafana/grafana-foundation-sdk/go/stat"
    "github.com/grafana/grafana-foundation-sdk/go/gauge"
    "github.com/grafana/grafana-foundation-sdk/go/barchart"
    "github.com/grafana/grafana-foundation-sdk/go/table"
    "github.com/grafana/grafana-foundation-sdk/go/heatmap"
    "github.com/grafana/grafana-foundation-sdk/go/piechart"
    "github.com/grafana/grafana-foundation-sdk/go/logs"
    "github.com/grafana/grafana-foundation-sdk/go/text"
    // Datasource query types
    "github.com/grafana/grafana-foundation-sdk/go/prometheus"
    "github.com/grafana/grafana-foundation-sdk/go/loki"
    "github.com/grafana/grafana-foundation-sdk/go/elasticsearch"
    "github.com/grafana/grafana-foundation-sdk/go/cloudwatch"
    "github.com/grafana/grafana-foundation-sdk/go/tempo"
    "github.com/grafana/grafana-foundation-sdk/go/testdata"
    // Utilities
    "github.com/grafana/grafana-foundation-sdk/go/common"
    "github.com/grafana/grafana-foundation-sdk/go/units"
)
```

## DashboardBuilder (dashboardv2beta1)

```go
dashboard.NewDashboardBuilder(title string) *DashboardBuilder
```

### Key Methods

| Method | Description |
|--------|-------------|
| `.Title(s)` | Dashboard title |
| `.Description(s)` | Dashboard description |
| `.Tags([]string{...})` | Tags for filtering |
| `.Editable(bool)` | Allow editing in UI |
| `.CursorSync(dashboard.DashboardCursorSync)` | Crosshair sync mode |
| `.LiveNow(bool)` | Stream live data |
| `.Revision(uint16)` | Dashboard revision |

### Adding Panels

```go
.Panel("panel-key", panelBuilder)       // Named panel
.LibraryPanel("key", libraryBuilder)    // Library panel reference
```

### Panel Builder

```go
dashboard.NewPanelBuilder().
    Title("Panel Title").
    Description("Panel description").
    Visualization(timeseries.NewVisualizationBuilder()).  // or stat, gauge, etc.
    Data(queryGroupBuilder)
```

### Query Group (data for a panel)

```go
dashboard.NewQueryGroupBuilder().
    Target(
        dashboard.NewTargetBuilder().Query(
            prometheus.NewDataqueryBuilder().
                Expr(`rate(http_requests_total[$__rate_interval])`).
                LegendFormat("{{method}}"),
        ),
    ).
    Target(  // Multiple targets
        dashboard.NewTargetBuilder().Query(
            prometheus.NewDataqueryBuilder().
                Expr(`rate(http_errors_total[$__rate_interval])`),
        ),
    )
```

### Layout Options

```go
// AutoGrid — simplest, auto-arranges panels
.AutoGridLayout(
    dashboard.AutoGrid().
        WithItem("panel-1").
        WithItem("panel-2"),
)

// Grid — explicit row/col positioning
.GridLayout(
    dashboard.NewGridLayoutBuilder().
        Row(dashboard.NewGridLayoutRowBuilder().
            Panel(0, 0, 12, 8, dashboard.NewGridLayoutItemBuilder().Element("panel-1")).
            Panel(12, 0, 12, 8, dashboard.NewGridLayoutItemBuilder().Element("panel-2")),
        ),
)

// Rows — group panels into collapsible rows
.RowsLayout(
    dashboard.NewRowsLayoutBuilder().
        Row(dashboard.NewRowsLayoutRowBuilder().
            Title("Row Title").
            Panel(dashboard.NewRowsLayoutPanelBuilder().Element("panel-1")),
        ),
)
```

### Variables

```go
.QueryVariable(
    dashboard.NewQueryVariableKindBuilder().
        Name("datasource").
        Label("Data Source").
        DatasourceType("prometheus"),
)
.IntervalVariable(
    dashboard.NewIntervalVariableKindBuilder().
        Name("interval").
        Values([]string{"1m", "5m", "15m", "1h"}),
)
```

### Wrapping for gcx

```go
return dashboard.Manifest("resource-name", builder)
```

## Visualization Types

### Timeseries
```go
timeseries.NewVisualizationBuilder()  // Line/area/bar chart over time
```

### Stat
```go
stat.NewVisualizationBuilder()  // Single big number
```

### Gauge
```go
gauge.NewVisualizationBuilder()  // Gauge with thresholds
```

### Table
```go
table.NewVisualizationBuilder()  // Data table
```

### Bar Chart
```go
barchart.NewVisualizationBuilder()  // Category bar chart
```

### Heatmap
```go
heatmap.NewVisualizationBuilder()  // Heatmap
```

### Logs
```go
logs.NewVisualizationBuilder()  // Log viewer
```

### Text
```go
text.NewVisualizationBuilder()  // Markdown/HTML text panel
```

## Datasource Query Types

### Prometheus
```go
prometheus.NewDataqueryBuilder().
    Expr(`rate(http_requests_total{job="myapp"}[$__rate_interval])`).
    LegendFormat("{{method}} {{status}}").
    Instant(false)  // range query (default)
```

### Loki
```go
loki.NewDataqueryBuilder().
    Expr(`{app="myapp"} |= "error"`).
    LegendFormat("{{level}}")
```

### Testdata (for examples/testing)
```go
testdata.NewQueryBuilder().
    ScenarioId("random_walk").
    SeriesCount(3)
```

## Alert Rule Builder (alerting)

```go
alerting.NewRuleBuilder(title string) *RuleBuilder
```

### Key Methods

| Method | Description |
|--------|-------------|
| `.Condition(s)` | Condition ref (e.g., "A") |
| `.For(s)` | Pending duration (e.g., "5m") |
| `.FolderUID(s)` | Alert folder UID |
| `.RuleGroup(s)` | Rule group name |
| `.Labels(map[string]string)` | Alert labels |
| `.Annotations(map[string]string)` | Summary, description, runbook URL |
| `.ExecErrState(alerting.RuleExecErrState)` | Behavior on execution error |
| `.NoDataState(alerting.RuleNoDataState)` | Behavior when no data |
| `.IsPaused(bool)` | Pause the rule |

### Wrapping for gcx (no convenience Manifest function)

```go
ruleObj, err := rule.Build()
if err != nil {
    // handle error
}

return resource.NewManifestBuilder().
    ApiVersion("notifications.alerting.grafana.app/v0alpha1").
    Kind("AlertRule").
    Metadata(resource.NewMetadataBuilder().Name("rule-name")).
    Spec(ruleObj)
```

## Common Patterns

### Multi-panel dashboard with Prometheus

```go
func MyServiceDashboard() *resource.ManifestBuilder {
    requestRate := dashboard.NewPanelBuilder().
        Title("Request Rate").
        Visualization(timeseries.NewVisualizationBuilder()).
        Data(dashboard.NewQueryGroupBuilder().
            Target(dashboard.NewTargetBuilder().Query(
                prometheus.NewDataqueryBuilder().
                    Expr(`sum(rate(http_requests_total{service="my-svc"}[$__rate_interval])) by (method)`).
                    LegendFormat("{{method}}"),
            )),
        )

    errorRate := dashboard.NewPanelBuilder().
        Title("Error Rate").
        Visualization(stat.NewVisualizationBuilder()).
        Data(dashboard.NewQueryGroupBuilder().
            Target(dashboard.NewTargetBuilder().Query(
                prometheus.NewDataqueryBuilder().
                    Expr(`sum(rate(http_requests_total{service="my-svc",status=~"5.."}[$__rate_interval])) / sum(rate(http_requests_total{service="my-svc"}[$__rate_interval]))`).
                    LegendFormat("error ratio"),
            )),
        )

    builder := dashboard.NewDashboardBuilder("My Service Overview").
        Tags([]string{"team:platform"}).
        Panel("request-rate", requestRate).
        Panel("error-rate", errorRate).
        AutoGridLayout(
            dashboard.AutoGrid().
                WithItem("request-rate").
                WithItem("error-rate"),
        )

    return dashboard.Manifest("my-service-overview", builder)
}
```


<!-- ===== from gcx plugin skill: import-dashboards/SKILL.md ===== -->
# Import Dashboards


# Import Dashboards as Code

Import existing dashboards from a Grafana instance and convert them to Go
builder code using `gcx dev import`.

## Prerequisites

1. gcx installed and configured with a Grafana connection
   (`gcx config check` should show a valid context)
2. The target Grafana instance must be reachable

## Import Commands

### Import All Dashboards

```bash
gcx dev import dashboards
```

Writes Go files to `imported/` (default). Each dashboard becomes a function
returning `*resource.ManifestBuilder`.

### Import a Specific Dashboard

```bash
gcx dev import dashboards/my-dashboard-uid
```

### Import to a Custom Directory

```bash
gcx dev import dashboards --path src/grafana
```

### Import Multiple Resource Types

```bash
gcx dev import dashboards folders
```

## How It Works

```
Grafana Instance
    │
    ▼
gcx dev import dashboards/foo
    │
    ├── 1. Fetches resource via K8s API (/apis endpoint)
    ├── 2. Detects API version (v0alpha1, v1beta1, v2beta1)
    ├── 3. Runs version-specific converter (JSON → SDK builder code)
    ├── 4. Wraps in resource.NewManifestBuilder()
    └── 5. Writes to imported/<snake_case_name>.go
```

The converter produces Go code using the grafana-foundation-sdk builder
pattern — the same pattern used by `dev generate` and `dev scaffold`.

## Output Format

Each imported file looks like:

```go
package dashboards

import (
    "github.com/grafana/grafana-foundation-sdk/go/dashboardv2beta1"
    "github.com/grafana/grafana-foundation-sdk/go/resource"
)

func MyDashboard() *resource.ManifestBuilder {
    // ... builder code generated from the live dashboard
}
```

## Workflow: Import → Edit → Push

```bash
# 1. Import from Grafana
gcx dev import dashboards --path internal/dashboards

# 2. Review and edit the generated code
#    (fix up builder calls, add variables, etc.)

# 3. Push back to Grafana
gcx resources push
```

## Common Issues

| Issue | Fix |
|-------|-----|
| "no converter found" | Dashboard uses an unsupported API version; only v0alpha1, v1beta1, v2beta1 supported |
| Auth error (401/403) | Run `gcx config check` to verify credentials |
| Empty import | The selector matched no resources; check UID with `gcx resources get dashboards` |
| Imported code doesn't compile | Some complex dashboards produce converter output that needs manual fixup |
