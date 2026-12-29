<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="840" alt="Patrick O'Brien, Automation and Systems Engineer, Cloud and Systems Administration, Identity and Access Management. Microsoft Entra ID, Azure, Microsoft 365, Terraform, Python and PowerShell. Baltimore, MD.">
</picture>

I work in IT and automate systems administration, starting with the identity layer and the
infrastructure underneath it.
At work, that is Python and PowerShell tooling on the Microsoft Graph API that automates onboarding
and offboarding in a Microsoft 365 tenant of 400+ users across 100+ communities. On my own time,
in a personal sandbox tenant, I manage app registrations and Conditional Access policies as Terraform,
with guardrails, and run a monitor for expiring credentials.

Everything above is built the way software is built: tests, CI on every pull request, and a plan posted before any infrastructure changes. I also ship full-stack apps in React and FastAPI, both live.

[pobriendev.github.io/portfolio](https://pobriendev.github.io/portfolio) · patobrien3590@gmail.com

---

### Built

**Identity and cloud**

- **[entra-conditional-access](https://github.com/pobriendev/entra-conditional-access)** — seven Conditional Access policies as reviewed Terraform, deployed in report-only and to be enforced one at a time after validation. Every PR gets a redacted plan and a fail-closed Python guardrail check (40+ tests), apply waits for a required reviewer, and a daily drift job opens one issue when a policy changes in the portal. [![Apply status](https://github.com/pobrienDev/entra-conditional-access/actions/workflows/apply.yml/badge.svg?branch=main)](https://github.com/pobrienDev/entra-conditional-access/actions/workflows/apply.yml) [![Drift status](https://github.com/pobrienDev/entra-conditional-access/actions/workflows/drift.yml/badge.svg?branch=main)](https://github.com/pobrienDev/entra-conditional-access/actions/workflows/drift.yml)
- **[entra-terraform](https://github.com/pobriendev/entra-terraform)** — the identity layer the Graph tools below need, as Terraform in a personal sandbox tenant: app registration with scoped Graph permissions and admin consent as code, a 180-day secret in Key Vault, remote state with Entra-only auth. CI plans every PR over OIDC with no stored credentials and no Azure write roles. [![Terraform plan status](https://github.com/pobrienDev/entra-terraform/actions/workflows/plan.yml/badge.svg?branch=main)](https://github.com/pobrienDev/entra-terraform/actions/workflows/plan.yml)
- **[entra-jml-pipeline](https://github.com/pobriendev/entra-jml-pipeline)** — the provisioning tool below, rebuilt as an event-driven service in a personal sandbox tenant: an HR export lands in storage and Azure Functions create, update or offboard the Entra ID accounts to match, as a managed identity with no stored credentials. Every step is safe to run twice, a brake refuses a file that would offboard more than 10% of staff, and every action lands in an audit table. All Terraform; code deploys over OIDC behind an approval. 220+ tests. [![CI status](https://github.com/pobrienDev/entra-jml-pipeline/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/entra-jml-pipeline/actions/workflows/ci.yml)
- **[employee-provisioning-tool](https://github.com/pobriendev/employee-provisioning-tool)** — Python CLI that runs the Graph side of Entra ID onboarding and offboarding in one command and prints the remaining Exchange steps: app-only auth for directory writes, dry-run mode, lockout-first offboarding, and an audit log of every completed write. In production at work, where it cut onboarding and offboarding from 20–30 minutes to 1–2 minutes per user. [![Tests status](https://github.com/pobrienDev/employee-provisioning-tool/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/pobrienDev/employee-provisioning-tool/actions/workflows/tests.yml)
- **[entra-credential-monitor](https://github.com/pobriendev/entra-credential-monitor)** — read-only monitor for expiring app secrets, certificates and SAML signing certs that names each credential's owners. Runs daily in GitHub Actions over OIDC with no stored secrets, and keeps one self-closing issue per credential. 90+ tests. [![CI status](https://github.com/pobrienDev/entra-credential-monitor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/entra-credential-monitor/actions/workflows/ci.yml)
- **[entra-stale-accounts](https://github.com/pobriendev/entra-stale-accounts)** — `pip install entra-stale-accounts`. Read-only CLI that flags Entra ID accounts inactive past a set threshold, including ones that never signed in. [![Tests status](https://github.com/pobrienDev/entra-stale-accounts/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/pobrienDev/entra-stale-accounts/actions/workflows/tests.yml) [![PyPI version](https://img.shields.io/pypi/v/entra-stale-accounts)](https://pypi.org/project/entra-stale-accounts/)

**Data pipelines**

- **[medicaid-enrollment-pipeline](https://github.com/pobriendev/medicaid-enrollment-pipeline)** — pulls public Medicaid and CHIP enrollment data from the CMS API, validates it with pandas, and upserts it into PostgreSQL every week from GitHub Actions. Reruns never duplicate rows, bad data stops before the load, and every run is logged to an audit table. 49 tests, including integration tests against a real Postgres in CI. [![CI status](https://github.com/pobrienDev/medicaid-enrollment-pipeline/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/medicaid-enrollment-pipeline/actions/workflows/ci.yml)
- **[synpuf-claims-pipeline](https://github.com/pobriendev/synpuf-claims-pipeline)** — SAS and Python pipeline for CMS DE-SynPUF synthetic Medicare claims (public data, no PHI). SAS builds the analysis tables, runs 44 data-quality checks and writes an Excel and PDF report; pandas independently recomputes all 24 KPI values from the raw files, and the run stops if the two differ. Four bugs planted in the SAS code were all caught, two of which left the SAS log clean. 210+ tests. [![CI status](https://github.com/pobrienDev/synpuf-claims-pipeline/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/synpuf-claims-pipeline/actions/workflows/ci.yml)

**Full-stack apps**

<table>
  <tr>
    <td width="50%"><a href="https://dartmetrics.onrender.com"><img src="assets/preview-dartmetrics.jpg" alt="DartMetrics live scoring screen: a 501 leg with a suggested checkout and the bot's last visit"></a></td>
    <td width="50%"><a href="https://ticket-system-azure-omega.vercel.app"><img src="assets/preview-ticket-system.jpg" alt="Ticket system queue showing tickets with priority, status, and category tags"></a></td>
  </tr>
  <tr>
    <td align="center"><b>DartMetrics</b> · <a href="https://dartmetrics.onrender.com">live demo</a> · <a href="https://github.com/pobriendev/dartmetrics">code</a></td>
    <td align="center"><b>Ticket system</b> · <a href="https://ticket-system-azure-omega.vercel.app">live demo</a> · <a href="https://github.com/pobriendev/ticket-system">code</a></td>
  </tr>
</table>

<sub>Both demos run on free tiers that sleep when idle, so the first load can take a minute or two.</sub>

- **[dartmetrics](https://github.com/pobriendev/dartmetrics)** — darts scoring platform with a framework-free scoring engine; every dart is stored individually and career stats are derived from the raw darts. 287 backend and 67 frontend tests, plus Playwright end to end. [Live demo](https://dartmetrics.onrender.com). [![CI status](https://github.com/pobrienDev/dartmetrics/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/dartmetrics/actions/workflows/ci.yml)
- **[automation-run-monitor](https://github.com/pobriendev/automation-run-monitor)** — dashboard that shows when scheduled Python jobs succeed, fail, or never report. It knows when each job is due, so a job that never ran shows as overdue instead of going unnoticed. FastAPI and SQLite behind a React and TypeScript front end; retried reports are stored once. A checker run every minute sends Slack alerts for overdue and failed jobs. Runs locally on synthetic data. 370 backend and 74 frontend tests. [![CI status](https://github.com/pobrienDev/automation-run-monitor/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/automation-run-monitor/actions/workflows/ci.yml)
- **[ticket-system](https://github.com/pobriendev/ticket-system)** — helpdesk app in React, FastAPI and PostgreSQL with JWT auth, role-based access, and an audit log of every ticket field change. 192 backend tests (96% coverage, CI fails under 85%) and 141 frontend tests. [Live demo](https://ticket-system-azure-omega.vercel.app). [![CI status](https://github.com/pobrienDev/ticket-system/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/ticket-system/actions/workflows/ci.yml)
- **[ski-resort-explorer](https://github.com/pobriendev/ski-resort-explorer)** — React + Flask REST API serving 423 resorts from MySQL, each row checked against a published source and stamped with where and when. Live weather and precipitation radar from OpenWeatherMap are proxied through Flask so the API key never reaches the browser. 70 tests, including data-integrity checks against a real MySQL in CI. [![CI status](https://github.com/pobrienDev/ski-resort-explorer/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/pobrienDev/ski-resort-explorer/actions/workflows/ci.yml)

<!-- next thing goes here -->

### Working with

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
  <img src="assets/stack-light.svg" width="692" alt="Microsoft Entra ID, Microsoft Graph API, Azure, Azure Functions, Terraform, GitHub Actions, Docker, Python, PowerShell, pytest, pandas, SAS, PostgreSQL, MySQL, TypeScript, JavaScript, React, FastAPI, Flask">
</picture>
