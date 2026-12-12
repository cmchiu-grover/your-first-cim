# Your First CIM App

A lightweight CIM (Computer Integrated Manufacturing) application designed for entry-level Industrial Engineering (IE) engineers to practice, manage, and monitor production-related data.

> 一個輕量化的 CIM（電腦整合製造）應用，讓初階工業工程（IE）工程師練習管理與監控生產相關資料。本 repo 是三個作品集 repo 的核心，另外兩個把同一套模擬生產資料延伸成 ETL pipeline 與 AI Agent 查詢層。

## Ecosystem

Your First CIM is the core application. Two companion repositories extend
the same simulated production data into a data pipeline and an AI agent
query layer — together they reproduce, with public demo data, the
manufacturing-data architecture pattern used in production smart-factory
systems: **ETL organizes the data, the app presents it, the agent answers
questions about it.**

| Repository | Role |
|---|---|
| **your-first-cim** (this repo) | CIM web app: simulated production data, MySQL, SSE notifications, Gantt chart |
| [your-first-cim-etl](https://github.com/cmchiu-grover/your-first-cim-etl) | Databricks-style ETL Jobs DAG + Bronze/Silver/Gold Delta Lake pipeline publishing daily OEE |
| [your-first-cim-agent](https://github.com/cmchiu-grover/your-first-cim-agent) | SKILL + FastMCP (streamable HTTP) read-only MCP service for agent queries |

```mermaid
flowchart LR
    SIM["Simulated MES events<br/>eqp_status · eqp_wip"]
    ETL["your-first-cim-etl<br/>Jobs DAG · Bronze/Silver/Gold"]
    GOLD[("Gold: final_oee<br/>equipment_utilization")]
    APP["your-first-cim (this repo)<br/>Dashboard · Gantt · SSE"]
    AGENT["your-first-cim-agent<br/>SKILL + MCP tools"]
    USER["User / IE engineer"]

    SIM --> ETL --> GOLD
    GOLD --> APP
    GOLD --> AGENT
    USER --> APP
    USER -->|natural-language question| AGENT
```

## Features

- Simulated production data
- MySQL schema design and CRUD operations
- Real-time notifications using Server-Sent Events (SSE)
- Gantt chart visualization via frontend interface
- Dockerized environment with AWS deployment support
- Daily simulated-data jobs (equipment status, WIP, OEE) — refactored into a Bronze/Silver/Gold ETL pipeline in [your-first-cim-etl](https://github.com/cmchiu-grover/your-first-cim-etl)
- Agent-ready query layer (SKILL + MCP) in [your-first-cim-agent](https://github.com/cmchiu-grover/your-first-cim-agent)

## Tech Stack

**Backend:**

- Python (FastAPI)
- MySQL
- Redis (for SSE pub/sub)

**Frontend:**

- HTML, SCSS, JavaScript

**Database:**

- MySQL

**DevOps & Deployment:**

- Docker, Nginx
- AWS EC2, RDS, S3, CloudFront

## Companion Repositories

### ETL — your-first-cim-etl

This app originally generated its daily simulated data with APScheduler
clock-time jobs (06:30 equipment status, 06:39 WIP, 06:42 temp OEE,
06:45 final OEE), where ordering was implied by the gaps between
triggers. That logic was extracted and refactored into
[your-first-cim-etl](https://github.com/cmchiu-grover/your-first-cim-etl)
as a Databricks-style Jobs DAG with explicit dependencies:

`simulate_sources → bronze_ingest → silver_transform → data_quality → gold_publish`

- **Bronze**: raw simulated MES events, append-only with ingestion metadata
- **Silver**: deduplicated, validated, joined with equipment/station/product dimensions
- **Data quality gate**: 7 checks; failure stops the job before Gold is published
- **Gold**: daily OEE per equipment (same availability/performance formulas as this app), published with Delta MERGE for idempotent reruns and backfill
- dev/prod namespace by `env` parameter; Databricks Asset Bundle job definition included

![ETL job workflow](img/etl_workflow.png)

### Agent — your-first-cim-agent

[your-first-cim-agent](https://github.com/cmchiu-grover/your-first-cim-agent)
adds an agentic query layer on top of the same production data: a
`SKILL.md` that guides tool selection and answer rules, plus a FastMCP
server over streamable HTTP exposing five read-only tools
(`query_production`, `get_equipment_status`, `get_standard_times`,
`get_oee_summary`, `compare_oee`). A project agent connects to the MCP
server and answers natural-language questions — for example comparing
OEE across equipment or dates — with values, deltas, and query scope,
instead of requiring manual report pulling and cross-checking.

![Agentic workflow](img/agent_workflow.png)

## Project Instructions

**Structure:**

- Users visit the website and log in to access features.
- The main index page includes a data table for daily production monitoring.
- Core functions include:
  - **Search**: query production data by date, equipment, or status.
  - **Maintain**: update standard times and equipment status records.
  - **Notifications**: receive real-time alerts via Server-Sent Events (SSE).

![image](https://github.com/cmchiu-grover/your-first-cim/blob/main/img/structure.png)

**ER Diagram:**

The database schema includes the following key tables:

- `eqp_status`: tracks the status of each equipment.
- `standard_times`: stores standard operation time for each product.
- `prod_info`: basic product information.
- `temp_oee`: temporarily stores raw data for calculating OEE (Overall Equipment Effectiveness).
- `final_oee`: stores finalized and aggregated OEE results for display and analysis.
- `users`: stores user credentials and roles.

![image](https://github.com/cmchiu-grover/your-first-cim/blob/main/img/ER_diagram.png)

**Redis & SSE Flow:**

![image](https://github.com/cmchiu-grover/your-first-cim/blob/main/img/drawio.jpg)
