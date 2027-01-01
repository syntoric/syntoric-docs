---
title: Quickstart — Set Up Syntoric in 5 Minutes
category:
  uri: getting-started
position: 2
content:
  excerpt: >-
    Get started with Syntoric: select your organization and project, configure
    Slack or Teams notifications, connect cloud accounts and repositories, and
    run your first scan.
---

Follow these five steps to go from sign-in to automated security posture, code scanning, and real-time notifications in **Syntoric**.

---

## Step 1 — Select Your Organization and Project

Sign in at https://console.syntoric.com and use the top header switcher to pick your **Organization** and target **Project**.

> **Note:** Organization-wide settings (**Notifications**, **Billing**, **Identity & Access**, **Remediation targets**) apply across your whole organization, while **Cloud accounts**, **Code security connections**, and **Repositories** belong to a Project.

---

## Step 2 — Create a Notification Channel First

Open **Settings → Notifications → Channels** and click **Add a channel**:
- Choose **Microsoft Teams**, **Slack**, **Email**, **Webhook**, **PagerDuty**, or **Opsgenie**.
- Configure **Routing** filters by **Minimum severity**, **Services** (such as `Code security` or `Cloud posture`), or **Projects**.
- Click **Test** on the channel row to verify `Test notification delivered.` immediately.

---

## Step 3 — Connect Your Cloud Accounts and Code Hosts

- **Cloud & Infrastructure:** Open **Settings → Integrations → Cloud Accounts**, pick **AWS**, **Azure**, **Google Cloud**, or **DigitalOcean**, and run the setup script or sign-in flow.
- **Source Repositories:** Open **Security → Code security → Repositories → Connections**, connect **GitHub**, **GitLab**, **Bitbucket**, or **Azure DevOps**, and select **Scan after adding**.

---

## Step 4 — Enable Webhooks, Pull Request Checks, and Schedules

- Under **Repositories → Manage**, enable **Check pull requests** to catch new findings before merge.
- Under **Connections → Settings → Start checks as soon as code is pushed**, create a webhook so checks run within seconds of every push.
- Enable **Daily** or **Weekly** scheduled scans for continuous posture and code monitoring.

---

## Step 5 — Install the Syntoric CLI and Connect AI Clients (Optional)

Install the CLI on developer workstations or CI runners to prevent secret leaks locally and run automated pipeline gates:

```bash
# Linux & macOS
curl -fsSL https://api.syntoric.com/cli/install.sh | SYNTORIC_API_URL=https://api.syntoric.com sh

# Local pre-commit hook (offline, blocks leaked secrets before commit)
syntoric code install-hook
```

For AI coding assistants (such as Antigravity, Claude Code, or Cursor), create a Service Account under **Settings → Identity & Access → Service accounts**, bind **`Viewer`** and/or **`Findings triager`**, and configure `syntoric mcp`.
