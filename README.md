# Syntoric Official Documentation

Public documentation repository for **Syntoric** (`https://syntoric.com` · `https://console.syntoric.com`), formatted as clean Markdown guides under `docs/` and ready to sync automatically to **ReadMe** (`https://readme.com`) and **GitBook** (`https://gitbook.com`) without granting any third-party OAuth access to private repositories.

## Documentation Files (`docs/`)

| File | ReadMe Category | Order | Topic |
| :--- | :--- | :---: | :--- |
| `docs/overview.md` | `getting-started` | 1 | Platform Overview (Security, FinOps, Drift, Self-Hosted Cloud, AI Platform, Media, Social) |
| `docs/quickstart.md` | `getting-started` | 2 | 5-Minute Onboarding Quickstart |
| `docs/cloud-accounts-and-posture.md` | `cloud-security` | 1 | Cloud Accounts (AWS, Azure, GCP, DigitalOcean), Cloud Posture, SLAs & Compliance |
| `docs/repository-scanning.md` | `code-security` | 1 | Code Security, Repository Scanning, PR Checks, Webhooks, `.syntoric/config.yaml` & CI/CD |
| `docs/channels-and-routing.md` | `notifications` | 1 | Notifications (Microsoft Teams, Slack, Email, Webhooks, PagerDuty, Opsgenie) & Routing |
| `docs/cli-and-mcp.md` | `cli-and-mcp` | 1 | Syntoric CLI, IAM Roles & Service Accounts, and MCP Integration |

Brand assets (`logo.svg`, `logo-white.svg`, `favicon.svg`, `opengraph-image.png`) live in `images/`.

## Connecting to GitBook (Free Plan — No Credit Card Required)

Root files [`.gitbook.yaml`](.gitbook.yaml) and [`SUMMARY.md`](SUMMARY.md) map the `docs/` pages for GitBook without interfering with ReadMe uploads:

1. Create a free account/space at [GitBook](https://app.gitbook.com) (no credit card required for the Free tier).
2. Enable **Git Sync** → **GitHub** and click **Install GitHub App**.
3. On GitHub's repository permission prompt, choose **Only select repositories** and select **only `syntoric/syntoric-docs`** (keep private org/company repos unchecked).
4. Set branch to `main` and import content from GitHub — GitBook reads `.gitbook.yaml` and `SUMMARY.md` automatically.

## Connecting to ReadMe (Zero Private-Repo Permissions)

Instead of connecting third-party OAuth across your GitHub organizations, this repository uses ReadMe's official `rdme` GitHub Action scoped **only** to this repository:

1. Create a free Starter project on [ReadMe](https://dash.readme.com) (e.g., `Syntoric Docs`).
2. Copy your **ReadMe API Key** from your ReadMe dashboard (**Configuration / API Keys**).
3. In this GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**:
   - **Name:** `README_API_KEY`
   - **Secret:** paste your ReadMe API key
4. Open the **Actions** tab and run **Sync documentation to ReadMe** (or push any edit to `main`). All Markdown guides under `docs/` upload automatically.
