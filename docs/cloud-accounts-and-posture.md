---
title: Cloud Accounts & Security Posture
category:
  uri: cloud-security
position: 1
content:
  excerpt: >-
    Connect AWS, Azure, Google Cloud, and DigitalOcean accounts to Syntoric,
    configure Cloud Posture scans, set remediation targets, and monitor
    compliance frameworks.
---

Syntoric **Cloud Posture (CSPM)** continuously evaluates connected cloud accounts across **Exposure**, **Compliance**, **Identity and access**, and **Secrets**, alongside Compliance Frameworks, Asset Inventory, Attack Paths, and Remediation Targets.

---

## Supported Cloud Providers

Navigate to **Settings → Integrations → Cloud Accounts** (`/integrations`). Ensure a **Project** is selected in the header switcher, as cloud accounts and their findings are scoped to a project.

| Provider | Connection Method | Required Identifiers & Notes |
| :--- | :--- | :--- |
| **AWS** | IAM Role stack in **AWS CloudShell** | Uses read-only scanner role (e.g., `SyntoricSecurityScanner`) and external ID. Reported automatically after stack completion. |
| **Azure** | **Azure Cloud Shell** service principal | Requires **Subscription ID**, **Application (client) ID**, and **Directory (tenant) ID** (Microsoft Entra directory). Role assignments can take up to 5 minutes to propagate. |
| **Google Cloud** | **Cloud Shell** workload identity federation | Uses **Project ID**, **Project number**, and scanner **Service account email** (`syntoric-scanner@<project>.iam.gserviceaccount.com`). |
| **DigitalOcean** | OAuth Sign-In or **Read-only API token** | Supports `dop_v1_...` read-only tokens and Team ID; optional encrypted read-only credentials for **Container Registry** and **Spaces**. |

---

## Step 1 — Connect a Cloud Account

1. **Select Provider and Account Label:** Under **Settings → Integrations → Cloud Accounts**, choose **AWS**, **Azure**, **Google Cloud**, or **DigitalOcean** and provide a friendly account name.
2. **Run Provider Setup (Read-Only Access):**
   - **For AWS, Azure, and Google Cloud:** Syntoric issues an external ID and generates a setup template / Cloud Shell command. Run it in **AWS CloudShell**, **Azure Cloud Shell**, or **GCP Cloud Shell**. Once completed, the setup reports back and the account status changes automatically from **Pending** to **Connected** *(you can also click **Verify** manually if needed)*.
   - **For DigitalOcean:** Either click **Sign in** to authorize via OAuth or paste a read-only personal access token (`dop_v1_...`).
3. **Verify Connection Status:** Confirm the account badge shows **Connected** (*"Syntoric can read this account; scans use it."*). If a permission error appears, inspect the card detail (for example, an AWS SCP / permissions boundary, Azure Policy deny assignment, or GCP organization policy) and re-verify once updated.

---

## Step 2 — Run Cloud Posture Scans & Configure Scope

Navigate to **Security → Cloud posture → Scans** (`/security/scans`) to trigger on-demand scans or configure recurring schedules:

1. Select a connected cloud account and run a scan.
2. Under account scan settings, choose which categories to report:
   - **Exposure**
   - **Compliance**
   - **Identity and access**
   - **Secrets**
3. Set the minimum severity threshold (**Critical**, **High**, **Medium**, **Low**) and enable recurring scheduled scans so posture stays current automatically.

> **Note:** Cloud accounts also power Syntoric scan families including **Vulnerabilities**, **Container Security**, **Network**, **Certificates**, **Asset Inventory**, **Service Quotas**, **Resilience & DR**, and **Drift Detection**.

---

## Step 3 — Configure Remediation Targets (SLAs)

Navigate to **Security → Settings → Remediation targets** (`/security/targets`) to define organization-wide SLA fix windows for each severity:

- **Critical** *(up to 365 days)*
- **High** *(up to 365 days)*
- **Medium** *(up to 730 days)*
- **Low** *(up to 730 days)*

Open findings, scan results, and application findings without a custom due date automatically inherit due dates from their first-seen timestamp based on these targets, and are flagged as **overdue** past their target window.

---

## Step 4 — Track Compliance Frameworks

Navigate to **Security → Compliance → Frameworks** (`/compliance/frameworks`) to monitor compliance posture across your connected accounts:

- Every framework scores controls using three states (**Passing**, **Failing**, and **Unassessed**), ensuring unassessed controls are never falsely marked as passing.
- Filter framework posture by specific cloud account or saved view.
- Export compliance evidence directly from the **Frameworks** screen (`compliance:evidence:export` permission required), and manage risks, policies, assessments, and Statement of Applicability under Compliance screens.
