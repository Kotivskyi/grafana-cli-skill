---
name: grafana-cli
description: >
  Use the gcx CLI to reach Grafana / Grafana Cloud for ANY resource or signal —
  dashboards, datasources, PromQL/LogQL/TraceQL queries, alerts, SLOs, synthetic
  monitoring, on-call/incidents (IRM), k6, the Knowledge Graph, AI observability,
  and resources-as-code. Trigger this skill whenever the user wants to inspect,
  query, create, update, delete, debug, or automate anything in Grafana, or
  mentions gcx, a Grafana dashboard/datasource/alert/SLO, "why is this alert
  firing", "check our SLOs", "query Prometheus/Loki/Tempo", or "set up Grafana
  access" — even if they don't say "gcx" by name. This single skill replaces the
  full gcx plugin: its body is the working core, and everything else lives in
  references/ to read on demand instead of polluting context.
user-invocable: true
disable-model-invocation: false
allowed-tools: Bash, Read, Write, Edit, Glob, Grep, Agent, AskUserQuestion
---

# grafana-cli — reach Grafana through the gcx CLI

`gcx` is a unified, kubectl-style CLI for Grafana / Grafana Cloud: named
contexts, a consistent verb model across every resource type, and structured
output. This skill is the single entry point for all Grafana work. The core
workflow you need most of the time is below; deep, domain-specific guidance is
split into `references/` so it loads only when the task actually needs it.

## How to use this skill

1. Read this body — it covers discovery, context safety, output control, and the
   safe-mutation workflow that apply to **every** gcx command.
2. When the task is domain-specific, open the one matching file in the
   **Reference Index** below with the Read tool. Read only what you need; the
   references are large and intentionally out of context until then.
3. If gcx is not installed or no context is configured, start with
   `references/setup.md`.

## Reference Index — read on demand

| The task is about… | Read |
|--------------------|------|
| Installing gcx, auth, contexts, config, connectivity errors | `references/setup.md` |
| Creating, editing, or operating dashboards (incl. snapshots) | `references/dashboards.md` |
| Finding datasources/metrics/labels; PromQL, LogQL, TraceQL queries | `references/datasources-and-queries.md` |
| A structured cross-signal debug / root-cause workflow; KG diagnosis | `references/debugging.md` |
| Why an alert is firing and what it impacts | `references/alerts.md` |
| SLO status, breach investigation, management, optimization | `references/slo.md` |
| Synthetic Monitoring check status, failures, management | `references/synthetic-monitoring.md` |
| Scaffolding a gcx project, Go resource stubs, importing dashboards | `references/resources-as-code.md` |
| On-call schedules, shifts, incidents (IRM) | `references/irm-oncall.md` |
| AI Observability (aio11y): conversations, evaluators, online eval | `references/ai-observability.md` |
| Full-stack observability rollout, or a narrated read-only demo tour | `references/rollout-and-demo.md` |
| Blueprint for an autonomous deep-debug persona | `references/grafana-debugger-agent.md` |

## Discover Before You Act

gcx has a built-in command catalog. Never guess a command — discover it first.
Use **progressive disclosure** to minimize token cost:

**Step 1 — Orient** (all top-level groups):
```bash
gcx help-tree --depth 1 -o text
```

**Step 2 — Drill down** (one group, then exact flags):
```bash
gcx help-tree <group> -o text      # full subtree for one group
gcx <group> <subcommand> --help    # exact flags and args
```

**Build payloads from the source of truth, not from memory:**
```bash
gcx resources schemas <kind>        # JSON schema for a resource type
gcx resources examples <kind>       # example manifest
```

Only fall back to `gcx commands --flat -o json` when you need structured metadata
for automation — it is ~255KB and should not be used for orientation.

### Intent-to-Group Quick Reference

When you already know the user's intent, skip discovery and go straight to the
right group:

| Intent | Group | Example |
|--------|-------|---------|
| Dashboards, folders, K8s resources | `resources` | `gcx resources get dashboards` |
| SLO definitions and reports | `slo` | `gcx slo definitions list` |
| Alert rules and groups | `alert` | `gcx alert rules list` |
| Synthetic Monitoring checks | `synthetic-monitoring` | `gcx synthetic-monitoring checks list` |
| IRM (OnCall + Incidents) | `irm` | `gcx irm oncall schedules list`, `gcx irm incidents list` |
| k6 load tests, projects, runs | `k6` | `gcx k6 load-tests list` |
| PromQL / Adaptive Metrics | `metrics` | `gcx metrics query -d <uid> 'up'` |
| LogQL / Adaptive Logs | `logs` | `gcx logs query -d <uid> '{app="foo"}'` |
| Profiling (Pyroscope) | `profiles` | `gcx profiles query` |
| Tracing (Tempo) | `traces` | `gcx traces query -d <uid> '{ status = error }'` |
| Datasource info and queries | `datasources` | `gcx datasources list` |
| Fleet pipelines, collectors | `fleet` | `gcx fleet pipelines list` |
| Knowledge Graph (Asserts) | `kg` | `gcx kg entities list` |
| Frontend Observability | `frontend` | `gcx frontend apps list` |
| App Observability | `appo11y` | `gcx appo11y overrides list` |

If no command exists for the requested operation, say so and propose the nearest
supported flow. For query patterns (PromQL/LogQL/TraceQL) and Tempo's
LLM-friendly trace encoding, see `references/datasources-and-queries.md`.

### Avoid Raw API Passthrough

**Do not use `gcx api`** when a dedicated command exists. `gcx api` is a
low-level fallback for endpoints not yet covered by dedicated commands. Dedicated
commands provide proper output formatting, pagination, error handling, and
token-efficient output. Prefer `gcx metrics query` over
`gcx datasources query <prometheus-uid>` — the signal-specific command resolves
the datasource automatically.

## Verify Context First

Before any operation, confirm which environment is targeted — this is the single
most important safety habit, because every command silently runs against the
active context:
- `gcx config check` — validates the active context and tests connectivity
- `gcx config view` — shows full config (secrets redacted; `--raw` to reveal)
- `gcx config current-context` — shows just the active context name
- `gcx config use-context <name>` — switch contexts
- `--context <name>` on any command — target a context without switching

## Output Control

| Intent | Flag |
|--------|------|
| Structured output for parsing | `-o json` |
| Field selection | `--json <field1,field2>` (`--json list` / `--json ?` to discover fields) |
| Full table output (no truncation) | `--no-truncate` |
| YAML output | `-o yaml` |
| Wide table with extra columns | `-o wide` |

Default to `-o json` when working programmatically.

## Safe Mutation Workflow

Follow this sequence for any change. Skip steps only when the user explicitly
asks for speed.

1. **Verify context** — confirm which environment is targeted
2. **Read current state** — list or get the resource first
3. **Build from template** — use `schemas`/`examples` output, not hand-crafted payloads
4. **Preview** — use `--dry-run` where available before applying
5. **Apply** — create, update, or delete
6. **Verify** — re-read the resource to confirm the change landed

### Key flags for operations

| Intent | Flag |
|--------|------|
| Preview without changing anything | `--dry-run` |
| Target a specific context | `--context <name>` |
| Continue on errors vs stop | `--on-error fail\|ignore\|abort` |
| Control concurrency | `--max-concurrent <n>` (default 10) |

## Deterministic Commands vs the Grafana Assistant

gcx also exposes the Grafana Assistant (`gcx assistant prompt`,
`gcx assistant investigations`). Use deterministic commands when you know the
exact query — they are faster, cheaper, and repeatable. Reach for the Assistant
only for reasoning and exploration: when you don't know which metrics/labels
exist, or need cross-signal root-cause analysis. A good incident loop interleaves
both: **detect** deterministically → **understand** with the Assistant →
**investigate** if needed → **verify the fix** deterministically.

## Parallelism

gcx commands are stateless API calls. When operations are independent (no output
dependency), issue them as parallel Bash tool calls in a single message —
multiple list/get calls, schema/example fetches, independent writes, or
concurrent datasource queries. Only sequence when a later call needs an earlier
call's output.

## Secret Safety

Never read raw config files — they contain plaintext tokens. Use
`gcx config view` (redacts secrets) for inspection. When passing tokens to
external tools, use shell variables rather than inline values.
