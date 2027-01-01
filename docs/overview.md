---
title: Syntoric Documentation — Platform Overview
category:
  uri: getting-started
position: 1
content:
  excerpt: >-
    Official documentation for Syntoric: Cloud Posture (CSPM), Code Security
    (SAST, Secrets, SCA, IaC), AppSec, Host Security, Compliance, FinOps, Drift
    Detection, Self-Hosted Cloud, AI Gateway, MCP, and Security Notifications.
---

Welcome to the **Syntoric Documentation** portal. Syntoric is an all-in-one **Cloud Security, Governance, FinOps, Self-Hosted Infrastructure, and AI Operations** platform designed for engineering, DevSecOps, and cloud teams.

- **Web Console:** https://console.syntoric.com
- **Main Website:** https://syntoric.com

---

## Core Documentation Guides

1. **Quickstart (5-Minute Setup)** — Select your organization and project, configure alert channels, connect cloud accounts & repos, and run your first scan.
2. **Cloud Accounts & Security Posture** — Connect AWS, Azure, Google Cloud, and DigitalOcean, run CSPM scans, configure SLAs, and track SOC 2 / ISO / DPDP compliance.
3. **Code Security & Repository Scanning** — Connect GitHub, GitLab, Bitbucket, and Azure DevOps for secrets, OSV dependencies, SAST, IaC, PR checks, webhooks, and CI gates.
4. **Notifications & Alert Routing** — Send scan, finding, budget, and compliance alerts to Microsoft Teams, Slack, Email, Webhooks (CloudEvents), PagerDuty, and Opsgenie.
5. **CLI, IAM Service Accounts & MCP** — Install the Syntoric CLI, bind least-privilege IAM roles, automate CI gates, and connect Antigravity, Claude, or Cursor over MCP.

---

## Complete Platform Suites

### 1. Security & Compliance

Unified visibility and automated triage across cloud accounts, source code, running applications, Kubernetes workloads, and Linux servers.

| Service | Capabilities |
| :--- | :--- |
| **Cloud Posture (CSPM)** | Continuous posture checks, attack paths, decoys, identity reports, and remediation targets across **AWS, Azure, GCP, and DigitalOcean**. |
| **Code Security** | Secrets, git history leaks, OSV dependency scanning, SAST, IaC, package licences, PR checks, SARIF import, and CI/CD pipelines. |
| **Apps & APIs (AppSec)** | Automated web application and API security testing (DAST / OWASP checks) with configurable crawl depth and scan profiles. |
| **Workloads & Host Security** | Container image vulnerability scans, Kubernetes (`k8s-scan`) posture, Linux intrusion detection (HIDS/EDR), file integrity monitoring (FIM), and OS benchmarks. |
| **Compliance Frameworks** | Continuous control scoring, Statement of Applicability, risks, policies, and evidence export across **SOC 2, ISO 27001, HIPAA, GDPR, PCI, DPDP, and CIS**. |
| **Audit Log** | Full organization audit trail tracking user and service account actions, permission denials, and configuration changes. |

---

### 2. FinOps, Operations & Drift

| Service | Capabilities |
| :--- | :--- |
| **Cost & FinOps** | Daily cloud spend visibility, cost anomaly detection, budget alerts, rightsizing, and idle resource savings recommendations. |
| **Database Insights & Quotas** | Slow query analysis, index recommendations, multi-cloud asset inventory, tagging governance, and provider service quotas. |
| **Workflows & Incidents** | Scheduled cloud and repository scans, cron triggers, automated incident investigation, AI responder, and change requests. |
| **Resilience & Drift Detection** | Backup coverage monitoring across cloud accounts and **Terraform / OpenTofu** Infrastructure-as-Code state drift detection. |

---

### 3. Self-Hosted Cloud, AI Platform, Media & Social

| Service | Capabilities |
| :--- | :--- |
| **Self-Hosted Cloud** | Enroll servers with **Fleet Manager**, run Virtual Machines, **Managed Databases** (PostgreSQL, MySQL, Redis), S3-compatible **Object Storage**, **VPC**, **CDN**, **Backup & Restore**, and **Certificate Manager**. |
| **AI Gateway & Workforce** | Centralized LLM gateway with API keys, guardrails, evaluations, role-based **AI Workforce** agents, and **Model Context Protocol (`syntoric mcp`)**. |
| **Media (Live & VOD)** | Adaptive bitrate live transcoding, VOD processing, **HLS / DASH / AES-128** packagers, and **FairPlay / Widevine** DRM. |
| **Social Publishing** | Schedule, publish, and monitor posts across connected social media accounts from a unified inbox. |
