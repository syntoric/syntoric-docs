---
title: 'Syntoric CLI, IAM Service Accounts & MCP Integration'
category:
  uri: cli-and-mcp
position: 1
content:
  excerpt: >-
    Install the Syntoric CLI on Linux, macOS, and Windows, configure
    least-privilege IAM roles and service accounts, run scans and CI gates, and
    connect AI assistants over MCP.
---

Use the **Syntoric CLI** (`syntoric`) to scan repositories locally and in CI, inspect cloud findings, enforce release gates, and connect AI coding assistants (such as Antigravity, Claude Code, Claude Desktop, and Cursor) via **Model Context Protocol (MCP)**.

---

## Step 1 — Install the Syntoric CLI

### Linux and macOS
```bash
curl -fsSL https://api.syntoric.com/cli/install.sh | SYNTORIC_API_URL=https://api.syntoric.com sh
```

### Windows (PowerShell)
```powershell
New-Item -ItemType Directory -Force -Path C:\Tools\syntoric
curl.exe -fL https://api.syntoric.com/cli/syntoric-windows-amd64.exe -o C:\Tools\syntoric\syntoric.exe
C:\Tools\syntoric\syntoric.exe --help
```

### Environment Variables

| Variable | Description |
| :--- | :--- |
| `SYNTORIC_API_KEY` | Service account API key *(required for API, MCP, and upload commands)*. |
| `SYNTORIC_API_URL` | API origin (defaults to `https://api.syntoric.com`). |
| `SYNTORIC_PROJECT` | Optional project ID to scope CLI and MCP requests to one project. |

---

## Step 2 — Create a Service Account & Assign IAM Roles

Navigate to **Settings → Identity & Access → Service accounts** (`/iam/service-accounts`):

1. Create a Service Account (or select an existing one).
2. Under **Roles → Bind role**, assign the least-privilege predefined role matching your workflow *(you can bind multiple roles to one service account)*:

| Role | Best Used For | Permissions Scope |
| :--- | :--- | :--- |
| **`Viewer`** | Read-only CLI checks (`syntoric summary`) & full MCP inspection | Read access across the organization (`Cloud posture`, `Code security`, `Compliance`, `Cost & FinOps`, `Audit log`, etc.); cannot modify or triage findings. |
| **`Findings triager`** | Coding agents fixing and resolving findings | Read findings and perform finding triage (`triage_finding`: state, owner, due date) and comments (`add_finding_comment`). *(Does not include org-wide `security:summary:get`.)* |
| **`Viewer` + `Findings triager`** | **Full AI Assistant MCP workflow** | Enables both full read commands (`summary`, dashboards, coverage) and finding triage actions without admin IAM access. |
| **`CI scanner`** | CI/CD pipelines uploading scans | Scoped strictly to uploading code scans and checking container images. |
| **`Security engineer` / `Security auditor`** | Security administration / audit access | Security posture, findings management, and compliance workflows. |

3. Under **API keys**, enter a **Key name** and click **Create key** *(maximum **2 active keys** per service account; the key value is displayed once)*.

### Creating a Custom Role (Optional)
If organization policy prohibits broad `Viewer` access, go to **Identity & Access → Roles → Create role**:
- **Where:** Select **The whole organization** for org-wide endpoints (such as `security:summary:get` and listing projects) or **Only these projects** for project-restricted access.
- **By service:** Set individual services (for example, `Cloud posture`, `Code security`, `Apps & APIs`, `Workloads`, `Host security`, `Compliance`, `Audit log`, `Organization`) to **Read only**, **Choose actions**, or **No access**.

> **Security Tip:** Keep **Identity & Access** (`iam`) set to **No access** for automated CLI and MCP service accounts so automation keys cannot modify users, roles, or API tokens.

---

## Step 3 — Verify CLI Authentication

### Linux / macOS
```bash
export SYNTORIC_API_KEY="sk_..."
syntoric summary
syntoric findings --service codescan
```

### Windows PowerShell
```powershell
$env:SYNTORIC_API_KEY="sk_..."
C:\Tools\syntoric\syntoric.exe summary
C:\Tools\syntoric\syntoric.exe findings --service codescan
```

If `summary` returns `403 Forbidden: Access Denied principal is not allowed to security:summary:get`, verify that the **`Viewer`** role (or a custom role with `Cloud posture` read access) is bound to that service account.

---

## Step 4 — Connect AI Clients via MCP (`syntoric mcp`)

Syntoric ships a built-in Model Context Protocol server over stdio (`syntoric mcp`) that proxies read tools across Cloud Posture, Code Security, AppSec, Workloads, Compliance, Cost, Databases, Fleet, VPC, Automation, AI Workforce, Billing, and Audit Trail, plus safe finding triage (`triage_finding` and `add_finding_comment`).

### Claude Code
```bash
claude mcp add syntoric --env SYNTORIC_API_KEY=sk_... -- syntoric mcp
```

### Antigravity, Cursor, and Claude Desktop (`mcp_config.json`)
Add Syntoric to your MCP client configuration (on Windows, use the full path to `syntoric.exe` if it is not in your system `PATH`):

```json
{
  "mcpServers": {
    "syntoric": {
      "command": "C:\\Tools\\syntoric\\syntoric.exe",
      "args": ["mcp"],
      "env": {
        "SYNTORIC_API_KEY": "sk_..."
      }
    }
  }
}
```

### Streamable HTTP Clients
Clients that support Streamable HTTP MCP can connect directly to `https://api.syntoric.com/v1/mcp` using an access token and the `X-Syntoric-Org-Id` header.

---

## Common Syntoric CLI Commands

| Command | Purpose |
| :--- | :--- |
| `syntoric code install-hook` | Install offline pre-commit secret scanner in a local Git repo. |
| `syntoric code scan [--staged] [--upload] [--fail-on high]` | Scan repository code locally or upload findings to Syntoric. |
| `syntoric image scan --fail-on critical <image>` | Scan a container image or archive for known package CVEs. |
| `syntoric summary [--service <svc>]` | View severity, state, and service finding counts. |
| `syntoric findings [--service <svc>] [--format csv\|sarif\|ocsf]` | List or export findings. |
| `syntoric gate --fail-on <sev>` | Exit with code `2` in CI when open findings meet threshold. |
| `syntoric triage` / `syntoric bulk` / `syntoric comment` | Resolve, reopen, suppress, assign owner/due date, or comment on findings. |
| `syntoric deploy --service <name> --environment <env> --status <st>` | Record CI/CD deployments for incident investigation timelines. |
| `syntoric mcp` | Start the Syntoric stdio MCP server for AI clients. |
