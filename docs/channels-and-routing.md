---
title: Notifications & Alert Routing
category:
  uri: notifications
position: 1
content:
  excerpt: >-
    Configure Syntoric organization notification channels for Microsoft Teams,
    Slack, Email, Webhooks (CloudEvents), PagerDuty, and Opsgenie with routing
    filters and weekly digests.
---

Syntoric sends security, scan, compliance, budget, and operational alerts at the **organization** level. You can route every event or narrow notifications by service, project, cloud account, and minimum severity.

> **Note:** Notification channels are **organization-scoped**. Select your organization in the header switcher and open **Settings → Notifications → Channels** (`/notifications`).

---

## Supported Channel Types

Click **Add a channel** (or **New channel**) and select a **Type**:

### 1. Microsoft Teams (Power Platform Workflow)
1. Open your target channel in Microsoft Teams.
2. Select **More options (`…`)** beside the channel name → **Workflows**.
3. Choose **"Send webhook alerts to a channel"**.
4. Name the workflow, confirm your Team and Channel, and finish creating it.
5. Copy the generated webhook URL (`https://…powerplatform.com/…/workflows/…`).
6. In Syntoric, select **Type: `Microsoft Teams`**, optionally enter a **Name**, and paste the URL into **Teams webhook URL**.

### 2. Slack
Syntoric supports two connection options for Slack:
- **Method A — Add to Slack (App Integration):**
  1. Click **Add to Slack** and authorize Syntoric in your Slack workspace.
  2. Open the destination Slack channel and type `/invite @Syntoric` *(Syntoric only lists and posts to channels where it is invited)*.
  3. Select your workspace and channel in Syntoric and save.
- **Method B — Incoming Webhook URL:**
  1. Click **Paste a webhook URL instead**.
  2. Paste an Incoming Webhook URL (`https://hooks.slack.com/services/…`) created from a Slack app in your workspace.

### 3. Email
- Select **Type: `Email`**.
- Under **Recipients**, enter up to **10** comma-separated email addresses (for example, `secops@example.com, engineering@example.com`). Type `owners` to reach whoever owns the organization.

### 4. Webhook (Custom HTTPS Endpoint / CloudEvents)
- Select **Type: `Webhook`**.
- Enter a public `https://` **Endpoint URL** (non-HTTPS or private/internal IP addresses are rejected) and an optional **Signing secret**.
- Receives a JSON `POST` per event.
- *(Optional)* In routing, enable **Platform events (CloudEvents)** to receive payloads as `application/cloudevents+json` (at-least-once delivery; deduplicate downstream using the CloudEvent `id`).

### 5. PagerDuty & Opsgenie (On-Call Paging)
- **PagerDuty:** Select **Region** (`United States` or `Europe`) and enter your 32-character Events API v2 **Integration key**.
- **Opsgenie:** Select **Region** (`United States`, `Europe`, or `Jira Service Management`) and enter a team API integration **API key** with create and update alert permissions.
- Paging channels automatically default **Minimum severity** to `critical and above` and do not receive Weekly digests.

---

## Configure Routing Filters & Weekly Digest

By default, leaving a filter group empty sends **all values** in that group to the channel. Click **Routing** on any channel to narrow what it receives:

- **Minimum severity:** `Any severity`, `info and above`, `warning and above`, or `critical and above`.
- **Services:** Select specific services (such as **`Code security`**, **`Cloud posture`**, **`Compliance`**, **`Cost & FinOps`**, **`Host security`**, **`Apps & APIs`**, **`Workloads`**, **`Database Insights`**, etc.) or leave empty for all services.
- **Projects:** Select specific projects, or leave empty to receive events across the entire organization.
- **Cloud accounts:** Filter by connected cloud account if needed.
- **Weekly digest (opt-in):**
  - Delivers every **Monday at 09:00 UTC** with open findings, weekly new and resolved findings, scans, budget alerts, savings, compliance scores, and top fixes. *(Other routing filters besides Projects do not apply to the weekly digest.)*
  - *(Optional)* Enable **AI summary** beneath Weekly digest and select a **Project** from the active organization that has an AI Gateway model and budget configured.

> **Important:** When configuring **AI summary**, the chosen project must belong to the active organization; otherwise Syntoric returns `Invalid Notification Channel: filter.digest_summary.project_id is not a project of this organization`.

---

## Verify Notification Delivery

1. On the channel row under **Channels**, click **Test** (synchronous check that immediately reports success with `Test notification delivered.` or surfaces HTTP/URL delivery errors).
2. If **Weekly digest** is enabled, click **Send test digest** to validate the weekly digest layout and AI summary before Monday.

---

## Troubleshooting Alerts

| Issue | Resolution |
| :--- | :--- |
| **Test passes, but scan alerts do not arrive** | Open **Routing** on the channel and verify that **Services** includes the relevant service (or is left empty), **Projects** includes your target project (or is empty), and **Minimum severity** does not filter out lower-severity findings. |
| **Webhook / Teams test fails immediately** | Verify the endpoint uses `https://` and resolves to a public IP (not an internal/private address), and ensure the Teams Power Platform workflow URL has not been disabled or deleted. |
| **Slack channel missing from dropdown** | Open the channel in Slack and run `/invite @Syntoric`, then click **Check channels again** in Syntoric. |
