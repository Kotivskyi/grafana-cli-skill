> **Reference doc — read on demand.** Vendored and consolidated from the
> [grafana/gcx](https://github.com/grafana/gcx) Claude plugin. This file is NOT a
> skill; it loads only when the `grafana-cli` skill points you here.
>
> Install gcx, configure contexts/auth, and troubleshoot connectivity.

# gcx Setup, Auth & Configuration


<!-- ===== from gcx plugin skill: setup-gcx/SKILL.md ===== -->
# Setup gcx (install, auth, contexts, troubleshooting)


# Setup gcx

This skill teaches agents to configure gcx for a Grafana instance,
covering the three configuration paths (Grafana Cloud, on-premise, and
environment variables) and resolving common setup errors.

## Step 0: Install gcx

First, check whether gcx is already installed:

```bash
gcx --version
```

If the command is not found, build it from source. Requires
[git](https://git-scm.com/) and [Go](https://go.dev/) v1.24+:

```bash
tmp=$(mktemp -d) && git clone --depth 1 https://github.com/grafana/gcx.git "$tmp" && (cd "$tmp" && go install ./cmd/gcx) && rm -rf "$tmp"
```

After installing, verify the binary is on PATH:

```bash
gcx --version
```

## Configuration Model

gcx uses a context-based configuration model inspired by kubectl's
kubeconfig. A single YAML file (default: `~/.config/gcx/config.yaml`)
stores named contexts. Each context points to one Grafana instance and holds
the server URL, authentication credentials, and namespace identifiers. One
context is active at a time; all commands operate against it unless overridden.

Use `gcx config view` to inspect the current configuration at any time.
Use `gcx config check` to validate that the active context is correct
and can reach the server.

---

## Path A: Grafana Cloud

Use this path when connecting to a Grafana Cloud instance
(URLs ending in `.grafana.net`).

### Step 1: Create a context

```bash
gcx config set contexts.cloud.grafana.server https://myorg.grafana.net
```

Replace `cloud` with any name you prefer for this context (e.g., `prod`,
`myorg-cloud`). Replace the server URL with your Grafana Cloud URL.

### Step 2: Set the API token

```bash
gcx config set contexts.cloud.grafana.token glsa_XXXXXXXXXXXXXXXX
```

Obtain a service account token from **Administration > Service accounts** in
your Grafana Cloud instance. The token must have sufficient permissions for the
operations you intend to run (Viewer for read-only, Editor or Admin for write
operations).

The `grafana.token` field takes precedence over `grafana.user`/`grafana.password`
when both are present.

### Step 3: Switch to the context

```bash
gcx config use-context cloud
```

### Step 4: Verify the connection

```bash
gcx config check
```

A successful check prints the active context name and server URL without
errors. For Grafana Cloud, the stack ID (namespace) is auto-discovered from
the server's `/bootdata` endpoint -- you do not need to set `grafana.stack-id`
manually unless auto-discovery fails.

**Namespace note**: gcx maps Grafana Cloud instances to a Kubernetes
namespace of the form `stacks-<id>`. This namespace is discovered automatically
by calling the `/bootdata` endpoint on the server URL. If the discovered stack
ID conflicts with a manually configured `grafana.stack-id`, gcx raises a
validation error. To resolve: either remove the manually configured stack ID
(`gcx config unset contexts.cloud.grafana.stack-id`) or correct it to
match the discovered value.

---

## Path B: On-Premise Grafana

Use this path when connecting to a self-hosted Grafana instance.

### Step 1: Create a context

```bash
gcx config set contexts.onprem.grafana.server https://grafana.example.com
```

Replace `onprem` with a name that identifies this environment (e.g.,
`production`, `staging`, `local`).

### Step 2: Set authentication

**Option B-1: API token (recommended)**

```bash
gcx config set contexts.onprem.grafana.token glsa_XXXXXXXXXXXXXXXX
```

**Option B-2: Username and password**

```bash
gcx config set contexts.onprem.grafana.user admin
gcx config set contexts.onprem.grafana.password mysecretpassword
```

Use Option B-1 when service accounts are available. Use Option B-2 for
development or when service accounts are not configured.

### Step 3: Set the org ID

On-premise Grafana uses an org ID to identify the namespace for API calls.
Set it to the numeric ID of the organization (default org is 1):

```bash
gcx config set contexts.onprem.grafana.org-id 1
```

To find the org ID: in Grafana, go to **Administration > Organizations** and
note the numeric ID shown in the URL when you select an org.

### Step 4: Switch to the context

```bash
gcx config use-context onprem
```

### Step 5: Verify the connection

```bash
gcx config check
```

**TLS options** (optional): If your Grafana instance uses a self-signed
certificate or a custom CA, configure TLS:

```bash
# Skip TLS verification (development only -- do not use in production)
gcx config set contexts.onprem.grafana.tls.insecure-skip-verify true

# Supply a custom CA certificate (base64-encoded PEM)
gcx config set contexts.onprem.grafana.tls.ca-data <base64-encoded-pem>
```

---

## Path C: Environment Variables (CI/CD)

Use this path when gcx runs in a CI/CD pipeline or another automated
environment where writing a config file is impractical. Environment variables
override the active context's fields at runtime without modifying the config
file.

| Environment Variable  | Overrides Field       | Description                          |
|-----------------------|-----------------------|--------------------------------------|
| `GRAFANA_SERVER`      | `grafana.server`      | Server URL                           |
| `GRAFANA_TOKEN`       | `grafana.token`       | API token (takes precedence over user/pass) |
| `GRAFANA_USER`        | `grafana.user`        | Username for basic auth              |
| `GRAFANA_PASSWORD`    | `grafana.password`    | Password for basic auth              |
| `GRAFANA_ORG_ID`      | `grafana.org-id`      | Org ID (on-premise namespace)        |
| `GRAFANA_STACK_ID`    | `grafana.stack-id`    | Stack ID (Grafana Cloud namespace)   |

### Example: GitHub Actions

```yaml
- name: Run gcx
  env:
    GRAFANA_SERVER: ${{ secrets.GRAFANA_SERVER }}
    GRAFANA_TOKEN: ${{ secrets.GRAFANA_TOKEN }}
    GRAFANA_ORG_ID: "1"
  run: gcx resources get dashboards -o json
```

Environment variables apply to the **current context** only and do not
modify the config file on disk.

### Config file location

If you need to supply a config file path explicitly:

```bash
gcx --config /path/to/config.yaml resources get dashboards
# or
export GCX_CONFIG=/path/to/config.yaml
```

Config file search order (highest to lowest priority):

1. `--config <path>` CLI flag
2. `$GCX_CONFIG` environment variable
3. `$XDG_CONFIG_HOME/gcx/config.yaml`
4. `$HOME/.config/gcx/config.yaml`
5. `$XDG_CONFIG_DIRS/gcx/config.yaml`

---

## Default Datasource Configuration

To avoid passing `-d <uid>` on every query command, configure default
datasource UIDs for the active context.

### Find your datasource UIDs

```bash
gcx datasources list -o json
```

Locate the `uid` field for each datasource. Example output:

```json
{
  "datasources": [
    { "uid": "prometheus-uid-abc123", "name": "Prometheus", "type": "prometheus" },
    { "uid": "loki-uid-def456",       "name": "Loki",       "type": "loki"       }
  ]
}
```

### Set defaults

```bash
# Set the default Prometheus datasource
gcx config set contexts.cloud.default-prometheus-datasource prometheus-uid-abc123

# Set the default Loki datasource
gcx config set contexts.cloud.default-loki-datasource loki-uid-def456
```

Replace `cloud` with your context name and the UID values with those from the
output above. After setting these, query commands that support a `-d` flag will
use the configured defaults automatically.

---

## Multi-Context Management

To work with multiple Grafana environments, create a context for each:

```bash
# Create contexts
gcx config set contexts.production.grafana.server https://grafana.example.com
gcx config set contexts.production.grafana.token glsa_PROD_TOKEN
gcx config set contexts.production.grafana.org-id 1

gcx config set contexts.staging.grafana.server https://grafana-staging.example.com
gcx config set contexts.staging.grafana.token glsa_STAGING_TOKEN
gcx config set contexts.staging.grafana.org-id 1

# Switch between contexts
gcx config use-context production
gcx config use-context staging

# Use a context for a single command without switching
gcx --context staging resources get dashboards
```

To list all configured contexts, view the full config:

```bash
gcx config view
```

Secrets (`token`, `password`) are redacted in this output. To see raw values:

```bash
gcx config view --raw
```

---

## Troubleshooting

### config check fails

Run `gcx config check` to diagnose configuration problems. It prints the
active context and performs a live health check against the server.

If it reports a missing server or empty context:

```bash
# Verify current context is set
gcx config view

# Ensure the current-context field is not empty
gcx config set current-context <your-context-name>
```

If it reports a missing namespace (stack ID or org ID):

- **Grafana Cloud**: either let auto-discovery resolve it (no manual action
  needed for `.grafana.net` URLs) or set `grafana.stack-id` explicitly.
- **On-premise**: set `grafana.org-id` to the numeric org ID (usually `1`).

### 401 Unauthorized

The token or credentials are invalid or expired.

```bash
# Replace with a fresh token
gcx config set contexts.<name>.grafana.token glsa_NEW_TOKEN
```

Verify the token has not expired and has the correct permissions for the
operations you intend to run.

### 403 Forbidden

The token is valid but lacks permissions for the requested operation. In
Grafana, navigate to **Administration > Service accounts**, select the service
account, and assign an appropriate role (Viewer, Editor, or Admin).

### Connection refused or timeout

The server URL is unreachable.

1. Confirm the URL is correct:

   ```bash
   gcx config view
   ```

2. Test connectivity from the machine running gcx:

   ```bash
   curl -I https://grafana.example.com/api/health
   ```

3. Check for proxy requirements or VPN. If the instance uses a self-signed
   certificate:

   ```bash
   gcx config set contexts.<name>.grafana.tls.insecure-skip-verify true
   ```

   Use `insecure-skip-verify` only for development; supply a CA certificate in
   production environments instead.

### Namespace resolution issues

gcx resolves the API namespace (Kubernetes namespace for all calls) in
this order:

1. Attempt auto-discovery via `/bootdata` HTTP call to the server
2. If discovery fails and `org-id` is non-zero: use `org-<id>` namespace
3. If discovery fails and `org-id` is zero: use configured `stack-id`

If you see a "mismatched stack ID" error, a configured `grafana.stack-id`
differs from the auto-discovered value. Resolve by unsetting the manual value:

```bash
gcx config unset contexts.<name>.grafana.stack-id
```

If you see a "missing namespace" error and auto-discovery is failing (e.g.,
the server does not expose `/bootdata`), set the namespace manually:

```bash
# On-premise
gcx config set contexts.<name>.grafana.org-id 1

# Grafana Cloud (if auto-discovery is unavailable)
gcx config set contexts.<name>.grafana.stack-id 12345
```

---

## Complete Example: Grafana Cloud Setup

```bash
# 1. Set server and token
gcx config set contexts.mycloud.grafana.server https://myorg.grafana.net
gcx config set contexts.mycloud.grafana.token glsa_XXXXXXXXXXXXXXXX

# 2. Activate the context
gcx config use-context mycloud

# 3. Verify
gcx config check

# 4. Set default datasources (after listing available ones)
gcx datasources list -o json
gcx config set contexts.mycloud.default-prometheus-datasource <prometheus-uid>
gcx config set contexts.mycloud.default-loki-datasource <loki-uid>

# 5. Test a resource listing
gcx resources get dashboards -o json
```

---

## Reference

For a complete listing of all config set paths, environment variables,
namespace resolution logic, and multi-context patterns, see
`references/configuration.md`.


<!-- ===== from gcx plugin skill: setup-gcx/references/configuration.md ===== -->
# Full Configuration Reference

# gcx Configuration Reference

gcx uses a context-based configuration model inspired by kubectl's kubeconfig. A single YAML
file holds named contexts, each describing a Grafana instance. One context is "current" at any time;
all commands operate against it unless overridden.

---

## Config File Location

gcx searches for the config file in the following order (highest priority first):

| Priority | Source |
|----------|--------|
| 1 | `--config <path>` CLI flag |
| 2 | `$GCX_CONFIG` environment variable |
| 3 | `$XDG_CONFIG_HOME/gcx/config.yaml` |
| 4 | `$HOME/.config/gcx/config.yaml` |
| 5 | `$XDG_CONFIG_DIRS/gcx/config.yaml` (e.g., `/etc/xdg/gcx/config.yaml`) |

If no file is found, an empty one is created at the standard location with a single `default` context.

---

## Config File Structure

```yaml
current-context: "production"

contexts:
  # On-prem Grafana with API token
  production:
    grafana:
      server: "https://grafana.example.com"
      token: "glsa_xxxx"
      org-id: 1
      tls:
        insecure-skip-verify: false
        ca-data: <base64-encoded PEM>
        cert-data: <base64-encoded PEM>
        key-data: <base64-encoded PEM>

  # Grafana Cloud with stack-id
  cloud-staging:
    grafana:
      server: "https://myorg.grafana.net"
      token: "glsa_yyyy"
      stack-id: 12345

  # Local dev with basic auth
  local:
    grafana:
      server: "http://localhost:3000"
      user: "admin"
      password: "admin"
      org-id: 1
```

---

## Config Set Paths

Use `gcx config set <path> <value>` to write individual fields. Paths use dot-separated YAML
tag names. If a context does not exist, it is created automatically.

### Grafana Connection

| Path | YAML Key | Description |
|------|----------|-------------|
| `contexts.<name>.grafana.server` | `server` | Grafana server URL (required) |
| `contexts.<name>.grafana.token` | `token` | Service account API token (takes precedence over user/password) |
| `contexts.<name>.grafana.user` | `user` | Username for basic auth |
| `contexts.<name>.grafana.password` | `password` | Password for basic auth (redacted in `config view`) |
| `contexts.<name>.grafana.org-id` | `org-id` | Organization ID for on-prem Grafana (maps to namespace `org-N`) |
| `contexts.<name>.grafana.stack-id` | `stack-id` | Stack ID for Grafana Cloud (maps to namespace `stacks-N`; can be omitted if auto-discovery succeeds) |

### TLS

| Path | YAML Key | Description |
|------|----------|-------------|
| `contexts.<name>.grafana.tls.insecure-skip-verify` | `insecure-skip-verify` | Disable TLS certificate validation (bool) |
| `contexts.<name>.grafana.tls.ca-data` | `ca-data` | Custom CA bundle (base64-encoded PEM) |
| `contexts.<name>.grafana.tls.cert-data` | `cert-data` | Client certificate (base64-encoded PEM) |
| `contexts.<name>.grafana.tls.key-data` | `key-data` | Client certificate key (base64-encoded PEM; redacted in `config view`) |

### Datasource Defaults

| Path | YAML Key | Description |
|------|----------|-------------|
| `contexts.<name>.default-prometheus-datasource` | `default-prometheus-datasource` | UID of default Prometheus datasource |
| `contexts.<name>.default-loki-datasource` | `default-loki-datasource` | UID of default Loki datasource |

### Examples

```bash
gcx config set contexts.production.grafana.server https://grafana.example.com
gcx config set contexts.production.grafana.token glsa_xxxx
gcx config set contexts.production.grafana.org-id 1
gcx config set contexts.production.grafana.tls.insecure-skip-verify true
gcx config set contexts.local.grafana.user admin
gcx config set contexts.local.grafana.password admin
gcx config set contexts.cloud.grafana.stack-id 12345
gcx config set contexts.production.default-prometheus-datasource <uid>
gcx config unset contexts.production.grafana.password
```

---

## Environment Variables

Environment variables patch the **current context only** at load time. They do not affect other
contexts and never mutate the config file.

| Variable | Config Path | Type |
|----------|-------------|------|
| `GRAFANA_SERVER` | `contexts.<current>.grafana.server` | string |
| `GRAFANA_USER` | `contexts.<current>.grafana.user` | string |
| `GRAFANA_PASSWORD` | `contexts.<current>.grafana.password` | string |
| `GRAFANA_TOKEN` | `contexts.<current>.grafana.token` | string |
| `GRAFANA_ORG_ID` | `contexts.<current>.grafana.org-id` | integer |
| `GRAFANA_STACK_ID` | `contexts.<current>.grafana.stack-id` | integer |

**Precedence:** env vars override config file values for the active context. Token takes precedence
over user/password when both are set.

```bash
# Override server and token for the current context without editing the config file
export GRAFANA_SERVER=https://grafana.example.com
export GRAFANA_TOKEN=glsa_xxxx
gcx resources get dashboards
```

---

## Namespace Resolution

Every API call to Grafana's Kubernetes-compatible API requires a namespace. gcx derives it
automatically:

```
Resolution order:
1. DiscoverStackID via /bootdata HTTP call
   → if success: use discovered stack-id → namespace "stacks-N"
   → discovery result overrides even an explicit org-id
2. If discovery fails:
   a. org-id != 0  → namespace "org-N"
   b. org-id == 0  → use configured stack-id → namespace "stacks-N"
```

| Deployment | Config Field | Namespace Format |
|------------|-------------|-----------------|
| On-prem Grafana | `org-id: 1` | `org-1` |
| Grafana Cloud | `stack-id: 12345` | `stacks-12345` |
| Grafana Cloud (auto) | neither (auto-discovery) | `stacks-<discovered>` |

**Validation rules:**
- `org-id` set → skip discovery entirely; namespace derived from org-id
- Discovery succeeds, no `stack-id` in config → valid (use discovered ID)
- Discovery succeeds, `stack-id` in config matches → valid
- Discovery succeeds, `stack-id` in config mismatches → validation error
- Discovery fails, `stack-id` in config set → valid (use configured ID)
- Discovery fails, no `stack-id`, no `org-id` → validation error

---

## Multi-Context Management

### List and inspect

```bash
gcx config view                  # show full config (secrets redacted)
gcx config view --raw            # show full config including secrets
gcx config current-context       # print active context name
```

### Switch context

```bash
# Permanent switch — updates current-context in the config file
gcx config use-context production

# Temporary override — affects only the current command
gcx --context staging resources get dashboards
```

### Create or update a context

```bash
gcx config set contexts.myctx.grafana.server https://grafana.example.com
gcx config set contexts.myctx.grafana.token glsa_xxxx
gcx config set contexts.myctx.grafana.org-id 1
gcx config use-context myctx
```

### Remove a context

```bash
gcx config unset contexts.myctx
```

---

## Authentication

gcx supports two authentication methods. Token takes precedence when both are configured.

**Service account token (recommended):**
```bash
gcx config set contexts.<name>.grafana.token glsa_xxxx
```

**Basic authentication:**
```bash
gcx config set contexts.<name>.grafana.user admin
gcx config set contexts.<name>.grafana.password admin
```

---

## Secret Redaction

`gcx config view` redacts sensitive fields by default:

| Field | Redacted |
|-------|---------|
| `grafana.token` | yes |
| `grafana.password` | yes |
| `grafana.tls.key-data` | yes |

Pass `--raw` to display the actual values.

---

## Quick-Start: Minimum Valid Configuration

**On-prem Grafana:**
```bash
gcx config set contexts.prod.grafana.server https://grafana.example.com
gcx config set contexts.prod.grafana.token glsa_xxxx
gcx config set contexts.prod.grafana.org-id 1
gcx config use-context prod
```

**Grafana Cloud (stack-id explicit):**
```bash
gcx config set contexts.cloud.grafana.server https://myorg.grafana.net
gcx config set contexts.cloud.grafana.token glsa_yyyy
gcx config set contexts.cloud.grafana.stack-id 12345
gcx config use-context cloud
```

**Grafana Cloud (stack-id auto-discovered):**
```bash
gcx config set contexts.cloud.grafana.server https://myorg.grafana.net
gcx config set contexts.cloud.grafana.token glsa_yyyy
gcx config use-context cloud
# stack-id is resolved automatically from /bootdata at runtime
```
