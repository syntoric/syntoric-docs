---
title: Code Security — Repository Scanning & CI/CD Setup
category:
  uri: code-security
position: 1
content:
  excerpt: >-
    Connect GitHub, GitLab, Bitbucket, or Azure DevOps repositories to Syntoric,
    scan for secrets, SAST, dependencies, and IaC, enable PR checks and push
    webhooks, and automate CI/CD gates.
---

Syntoric **Code Security** scans source code repositories for **Secrets**, **Secrets in git history**, **Vulnerable dependencies (OSV)**, **Insecure code (SAST)**, **Infrastructure as code (IaC)** misconfigurations, and **Package licences**. Code is scanned in memory on Syntoric scan runners or on your own enrolled servers — only findings metadata (repository, file, line, or package) is stored.

```mermaid
flowchart LR
    A["1. Connect Code Host"] --> B["2. Onboard & Sync Repos"]
    B --> C["3. Webhooks, PR Checks & Schedules"]
    C --> D["4. Platform / Pre-Commit / CI Scans"]
    D --> E["5. Triage Findings & Alerts"]
```

---

## Step 1 — Connect Your Code Host

Navigate to **Security → Code security → Repositories → Connections** (`/codescan/connections`). Ensure a **Project** is selected in the top header switcher, then click **Connect a code host**.

### Connection Details

| Field | Guidance |
| :--- | :--- |
| **Code host** | Choose **GitHub**, **GitLab**, **Bitbucket**, or **Azure DevOps**. |
| **Name** | Label for the connection (e.g., `GitHub - Production`). |
| **Self-hosted server** | *(GitHub and GitLab)* Tick **It runs on our own server** and enter its HTTPS **Address** (e.g., `https://git.example.com`). For **Azure DevOps**, enter your **Organization address** (`https://dev.azure.com/your-organization` or self-hosted Azure DevOps Server collection URL). |

### Authentication Methods

1. **OAuth Sign-In (`Sign in to GitHub / GitLab / Bitbucket`) — Recommended for Cloud Hosts:**
   - Approve read access and return to Syntoric. Tokens are stored encrypted and renewed automatically.
   - **GitHub Private Repositories:** If the connection badge shows **App not installed**, click **Install the GitHub app** and grant access to the accounts or organizations owning your private repositories.
2. **Read-Only Access Token (`Paste an access token`):**
   - **GitHub:** Fine-grained personal access token with read access to **Contents** and **Metadata** for target repositories.
   - **GitLab:** Personal, group, or project access token with `read_api` and `read_repository`.
   - **Bitbucket:** Atlassian account email and API token formatted as `email:token` with repository read access.
   - **Azure DevOps:** Personal access token with **Code (Read)**. *(For PR checks and comments, also grant **Code (Status)** and **Pull request threads (Read & write)**.)*

### Execution Runner & Connection Options

- **Where scans run:** Use **Syntoric's scan runners** for cloud-hosted repositories, or choose an enrolled Fleet server (**Server that reaches it and scans**) for private/self-hosted Git servers or strict network isolation.
- **Check dependencies:** Leave enabled to check pinned lockfile package names and versions against the public **OSV vulnerability database**.
- **Post pull request results:** Enable to report check statuses and comments on new findings introduced by pull requests. For GitLab, Bitbucket, Azure DevOps, or GitHub Enterprise, configure a write-capable **Bot access token** (`Post as`) on the connection card if your read-only connection cannot post PR updates.

---

## Step 2 — Onboard & Sync Repositories

### Add Repositories Selectively
1. On your connection card under **Connections**, click **Add repositories**.
2. Search by name or type `owner/name` directly to add a repository not shown on the first page.
3. Keep **Scan after adding** checked to trigger an initial scan immediately.
4. Select repositories and click **Add selected** (or **Add N repositories**).

### Automated Connection Sync & Schedules (`Settings → Every repository`)
Expand **Settings** on your connection card to manage repositories automatically:
- **Add every repository:** Imports all readable repositories in the background.
- **Keep in sync (hourly):** Automatically adds newly created repositories every hour and marks removed ones.
- **Scan new repositories:** Automatically queues a first scan for newly synced repositories.
- **Scan every repository:** Choose **Off**, **Daily**, or **Weekly** *(requires a plan supporting scheduled scans)* to stagger recurring scans automatically.

---

## Step 3 — Run Manual, Branch, and Scheduled Scans

Navigate to **Security → Code security → Repositories** (`/codescan/repositories`).

- **On-Demand Default Branch Scan:** Click **Scan now** on a repository row (**Retry scan** after failures/cancellations, or **Cancel scan** while active).
- **Scan a Specific Branch:** Click **Manage → Scan a branch**, pick a branch, and click **Scan &lt;branch&gt;**.
- **Per-Repository Weekly Schedule:** Click **Manage → Schedule weekly** to add a `@weekly` scan schedule.

> **Warning (Default Branch Closure Rule):** Only a **complete scan of the repository's default branch** automatically closes findings that are no longer present. Scans of non-default branches (or incomplete scans) only add newly detected findings.

---

## Step 4 — Pull Request Checks & Instant Push Webhooks

### Configure Pull Request Checks
1. Under **Repositories**, expand **Manage** on the repository row and scroll to **Check pull requests**.
2. Turn **Check pull requests** ON.
3. Enter **Target branches** (comma- or newline-separated patterns like `main, release/*`, or `**` for every branch; leave empty to check PRs targeting the default branch).
4. *(Optional)* Tick **Comment on pull requests too** to post a summary comment and line-level annotations on GitHub PRs.
5. Click **Save pull request checks**.

### Enable Instant Push Webhooks (Recommended)
By default, Syntoric polls for new pull requests roughly every minute. To start scans within seconds of every push:

1. In **Connections → Settings**, under **Start checks as soon as code is pushed**, click **Create webhook**.
2. Copy the generated **Address** and one-time **Secret** and register them at your code host:
   - **GitHub:** Organization or Repository **Settings → Webhooks → Add webhook** → Payload URL + Secret, content type **`application/json`**, events **`Pushes`** and **`Pull requests`**.
   - **GitLab:** Group or Project **Settings → Webhooks → Add new webhook** → URL + Secret token, tick **`Push events`** and **`Merge request events`**.
   - **Bitbucket:** Workspace or Repository **Settings → Webhooks → Add webhook** → URL + Secret, choose **`Repository push`** and **`Pull request created, updated, merged and declined`**.
3. Click **I have copied it** in Syntoric.

---

## Step 5 — Exclusions, Fine-Tuning & Other Tools

- **Repository UI Controls (`Manage`):** Toggle reported categories (**Secrets**, **Vulnerable dependencies**, **Insecure code**, **Infrastructure as code**), set minimum severity, enable **Send results to GitHub code scanning**, or click **Import SARIF** (up to `20 MiB` from Semgrep, CodeQL, etc.).
- **Secret Verification:** At the bottom of **Repositories**, optionally turn on **Do found secrets still work?** to validate detected credentials read-only (never run on pull requests; verified active secrets are elevated to **critical**).
- **Repository Configuration File (`.syntoric/config.yaml`):** Commit at the repository root so platform, CI, and pre-commit scans share consistent exclusions and severity rules:

```yaml
# .syntoric/config.yaml — read by platform, CI, and pre-commit scans
exclude:            # paths never scanned or reported
  - "legacy/**"
  - "docs/examples/**"
include:            # paths scanned even if skipped by default (vendored, test, build)
  - "vendor/acme-internal/**"
severity:           # first matching rule overrides severity
  - rule: weak_hash
    severity: low
  - category: iac
    path: "examples/**"
    severity: off   # do not report
```

- **Inline & UI Suppressions:** Add `syntoric:allow` in a line comment to ignore a documented test value, or suppress an individual finding with justification and optional expiry in **Findings**.

---

## Step 6 — Pre-Commit Hooks & CI/CD Pipelines

Navigate to **Security → Code security → Repositories → CLI & CI setup** (`/codescan/setup`) for ready-to-copy pipeline templates (**GitHub Actions**, **GitLab CI**, **Bitbucket Pipelines**, **Azure Pipelines**, **Jenkins**):

1. Create a Service Account under **Settings → Identity & Access → Service accounts** with the predefined **`CI scanner`** role and save its API key as `SYNTORIC_API_KEY`.
2. Ensure full git history checkout (`fetch-depth: 0` in GitHub Actions / `GIT_DEPTH: 0` in GitLab CI / `clone: depth: full` in Bitbucket) so PR scans evaluate only changed lines.
3. Run:
   ```bash
   syntoric code scan --upload --fail-on high
   ```
   - Add `--history` to scan recent commits for credentials leaked in git history.
   - Add `--no-deps` on offline CI runners without OSV network access.
   - Optionally scan built container images with `syntoric image scan --fail-on critical --ignore-unfixed <image>`.
