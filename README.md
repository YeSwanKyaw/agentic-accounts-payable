# Agentic Accounts Payable Command Center

**3rd Place — Autopilot Asia Hackathon 2026, Finance Track**

A team-built accounts payable command center designed to streamline invoice processing, monitor exceptions and support human oversight of automated financial workflows.

## Overview

Manual invoice processing can create delays and make exceptions difficult to track. This prototype brings invoice submissions, processing results, operational metrics and exception policies into a single interface. It builds on the AutoPilot hackathon starter template.

## Key Features

- **AP dashboard:** Tracks processed invoices, touchless processing rate and pending verification exceptions.
- **Invoice processing:** Accepts PDF invoices and submits them to an external workflow, with streaming updates supported by the backend.
- **Invoice history:** Retrieves invoice records and processing results from Supabase.
- **Exception policies:** Configures whether exceptions should be escalated to a human or automatically rejected.
- **AI insights:** Requests workflow-generated insights for a selected time period.
- **Administration:** Starter-template authentication, role management and audit logging capabilities.

## Hackathon Demonstration

The demonstration analysed 46 invoice records, reporting a 47.83% automation rate, 16 duplicate flags and 8 purchase-order mismatches. These are prototype demonstration metrics, not validated production outcomes.

### AI governance policies
Configure human review or automatic rejection for financial exceptions.

![AI policies](screenshots/ai-policies.png)

### Workflow orchestration
The hackathon workflow coordinates invoice extraction, validation, exception handling and logging.

![Workflow orchestration](screenshots/workflow-orchestration.png)

### AI insights and operational metrics

| Invoice metrics | PO mismatch insight | AP intelligence report |
|---|---|---|
| ![Invoice metrics](screenshots/invoice-metrics.png) | ![PO mismatch insight](screenshots/po-mismatch-insight.png) | ![AP intelligence report](screenshots/ap-intelligence-report.png) |

### Connected services
Hackathon integration screen showing OneDrive, Outlook and Supabase. Account identifiers are redacted.

![Connected services](screenshots/integrations.png)

## Architecture

```mermaid
flowchart LR
    U[Finance user] --> F[Next.js dashboard]
    F --> B[FastAPI backend]
    B --> P[(PostgreSQL)]
    B --> S[(Supabase)]
    B --> W[External workflow API]
```

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript, Tailwind CSS, Radix UI, Recharts |
| Backend | Python, FastAPI, HTTPX |
| Data | PostgreSQL, Supabase, SQLAlchemy, Alembic |
| Authentication | NextAuth |
| Infrastructure | Docker, Docker Compose |
| Workflow integration | Supervity API integration in the submitted code |

## Local Setup

Prerequisites: Git and Docker Desktop (WSL 2 on Windows).

```bash
git clone https://github.com/YeSwanKyaw/agentic-accounts-payable.git
cd agentic-accounts-payable
```

Copy `.env.example` to `.env` (`Copy-Item .env.example .env` in PowerShell, or `cp .env.example .env` on macOS/Linux). Set `NEXTAUTH_SECRET` to a securely generated random secret.

The AP features require access to the original external services or equivalent configured resources. Set the following environment variables in `.env`:

```dotenv
SUPABASE_URL=
SUPABASE_TOKEN=
SUPERVITY_API_KEY=
SUPERVITY_ACTIVE_ORG=
SUPERVITY_BASE_URL=https://auto-workflow-api.supervity.ai
SUPERVITY_WORKFLOW_ID=
SUPERVITY_INSIGHTS_WORKFLOW_ID=
```

The Supabase integration expects the `invoices_log`, `bank_verification_cases` and `policy_config` tables. External workflow definitions and a complete Supabase provisioning schema are not included in this repository. Full AP functionality therefore requires additional setup and authorized service access.

Start Docker Desktop, then run:

```bash
docker compose up --build -d
docker compose ps
```

| Service | URL |
|---|---|
| Dashboard | http://localhost:3001 |
| API documentation | http://localhost:8001/api/docs |

On Windows, `./scripts/start.ps1` is also available for startup troubleshooting.

Stop services with `docker compose down`.

**Security:** The template defaults to development authentication bypass and local database credentials. Do not expose this configuration publicly or commit real credentials. Use test invoices rather than confidential financial documents.

## Repository Structure

```text
app/          FastAPI backend, AP routes and service integrations
frontend/     Next.js dashboard and administrative interface
alembic/      Local PostgreSQL migrations
docs/         Starter-template guides and hackathon brief
packages/     Python dependencies
scripts/      Startup and database utilities
tests/        Backend tests
docker-compose.yml
```

## Project Status and Credits

Hackathon prototype, not a production payment system. External workflow execution and end-to-end local startup have not been independently verified for this documentation.

Developed collaboratively by Team YeS for the AutoPilot Asia Hackathon, using the supplied AutoPilot starter template. Original team repository: [SuMyatMyatHtay/Supervity_TeamYeS](https://github.com/SuMyatMyatHtay/Supervity_TeamYeS).
