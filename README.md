# grafana-cli — one Agent Skill for the whole `gcx` CLI

A single [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills) that
teaches an AI coding agent to reach **Grafana / Grafana Cloud** through
[`gcx`](https://github.com/grafana/gcx), the kubectl-style Grafana CLI.

It does the same job as the official [grafana/gcx Claude
plugin](https://github.com/grafana/gcx/tree/main/claude-plugin) — but collapses
that plugin's **20+ separate skills into one**.

## Why collapse it?

Every skill a plugin ships keeps its `name` + `description` permanently loaded in
the agent's context window. The full gcx plugin therefore spends a steady chunk
of context advertising twenty-odd skills (`setup-gcx`, `create-dashboard`,
`investigate-alert`, `slo-*`, `synth-*`, …) before the agent has done anything.

This repo trades that for a single, "pushy" description plus **progressive
disclosure**:

- **One skill in context.** Only `grafana-cli` registers a description. It
  triggers on essentially any Grafana intent — dashboards, queries, alerts,
  SLOs, synthetic checks, on-call, debugging — even when the user never says
  "gcx".
- **Everything else is a reference.** The deep, domain-specific guidance from the
  original plugin lives under [`references/`](./references) as plain Markdown.
  Those files are **not** skills, so they cost zero context until the agent
  decides a task needs one and reads it on demand.

The net effect: the agent keeps the full capability surface of the plugin, but
pays for the detail only when it's actually used.

## Layout

```
grafana-cli/
├── SKILL.md                         # the only in-context skill: core gcx workflow + a router
└── references/                      # read-on-demand, never loaded as skills
    ├── setup.md                     # install, auth, contexts, config, connectivity troubleshooting
    ├── dashboards.md                # create (with snapshot loop) + manage existing dashboards
    ├── datasources-and-queries.md   # discover datasources; PromQL / LogQL / TraceQL patterns
    ├── debugging.md                 # structured cross-signal root-cause workflow; Knowledge Graph
    ├── alerts.md                    # why an alert is firing and what it impacts
    ├── slo.md                       # SLO status, breach investigation, management, optimization
    ├── synthetic-monitoring.md      # SM check status, failure diagnosis, management
    ├── resources-as-code.md         # scaffold a gcx project, Go resource stubs, import dashboards
    ├── irm-oncall.md                # on-call schedules, shifts, incidents (IRM)
    ├── ai-observability.md          # aio11y: conversations, evaluators, online eval
    ├── rollout-and-demo.md          # full-stack observability rollout + a narrated demo tour
    └── grafana-debugger-agent.md    # the plugin's autonomous debugger persona, as a blueprint
```

`SKILL.md` carries the core that applies to every command — command discovery
(`gcx help-tree`), context safety (`gcx config check`), output control (`-o json`),
and the safe-mutation workflow — followed by a **Reference Index** table that
routes the agent to exactly one file per task.

## How the agent uses it

1. The skill triggers on a Grafana request and `SKILL.md` loads.
2. The agent applies the core workflow (verify context → discover command →
   read state → build from `schemas`/`examples` → `--dry-run` → apply → verify).
3. For domain detail, it reads the single matching file from `references/`.

## Install

This is a portable Agent Skill — drop the folder wherever your agent loads
skills from.

**Claude Code (project-local, recommended):**
```bash
git clone https://github.com/Kotivskyi/grafana-cli-skill.git \
  .claude/skills/grafana-cli
```

**Claude Code (user-global):**
```bash
git clone https://github.com/Kotivskyi/grafana-cli-skill.git \
  ~/.claude/skills/grafana-cli
```

The agent installs/builds `gcx` itself via `references/setup.md` on first use
(needs Go 1.24+), or you can install it ahead of time from
[grafana/gcx](https://github.com/grafana/gcx).

## Keeping it in sync with upstream

The reference files are vendored from the gcx plugin's skill bundle with their
skill frontmatter stripped (so they don't register as skills). When upstream
changes materially, re-vendor the relevant `references/*.md` from
[grafana/gcx `claude-plugin/skills`](https://github.com/grafana/gcx/tree/main/claude-plugin/skills)
and keep the `SKILL.md` router in step.

## Attribution & license

The reference content is derived from the **[grafana/gcx](https://github.com/grafana/gcx)**
Claude plugin, © Grafana Labs, licensed under **Apache-2.0**. This repository is
likewise distributed under Apache-2.0 — see [`LICENSE`](./LICENSE). It is an
independent, unofficial repackaging and is not affiliated with or endorsed by
Grafana Labs.
