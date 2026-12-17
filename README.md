# Cortex Analyst in Snowflake: a conversational AI agent for IT incident management

**Ask your incident data questions in plain English ("Which applications have high downtime but few incidents?") and get governed SQL answers. Snowflake Cortex Analyst + a Semantic View + a Cortex Agent on a dimensional IT incident model with SLA, downtime, workload and customer-impact metrics.**

![Project overview](docs/project_main_image.png)

▶️ **Video walkthrough:** [Conversational AI Agent with Cortex Analyst](https://youtu.be/uanaLwb5uwk)

---

## What this project does

- Builds a star schema for IT service management: `APP_DIM`, `OWNER_DIM`, `PRIORITY_DIM`, `STATUS_DIM`, `DATE_DIM` (365 days) and `INCIDENT_FACT` (600 incidents).
- Defines business meaning once in a **semantic view** `INCIDENT_ANALYST_SV`: relationships, dimensions, metrics like SLA compliance and downtime, and synonyms (ticket, issue, incident).
- Creates a **Cortex Agent** `INCIDENT_ANALYST_AGENT` with the `cortex_analyst_text_to_sql` tool, so answers always come from generated SQL on the approved model.
- Adds cost control: an XSMALL warehouse with auto-suspend and a 30-credit resource monitor.

![Data model](docs/incident_data_model.jpg)

## Architecture

```mermaid
flowchart TB
    U["Business user<br/>Snowflake Intelligence / CoWork<br/>or SQL"] --> AG{{"Cortex Agent<br/>INCIDENT_ANALYST_AGENT"}}
    AG -->|cortex_analyst_text_to_sql| SV[["Semantic view<br/>INCIDENT_ANALYST_SV<br/>metrics · synonyms · relationships"]]
    SV --> SQL["Generated SQL"]
    SQL --> WH["CORTEX_DEMO_WH<br/>(resource monitor 30 credits)"]
    WH --> F[("INCIDENT_FACT")]
    F --- D1[(APP_DIM)] & D2[(OWNER_DIM)] & D3[(PRIORITY_DIM)] & D4[(STATUS_DIM)] & D5[(DATE_DIM)]
    WH --> AG --> U
```

## Prerequisites

- A Snowflake account with `ACCOUNTADMIN`, Cortex Analyst, semantic views and Cortex Agents in your region (or cross-region inference on).
- Snowsight. No local tools needed.

## Setup and run order

```bash
git clone https://github.com/deept-agl/cortex_analyst_incident_management_assistant.git
```

**Option 1, step by step**

| # | File | What happens |
|---|---|---|
| 1 | `01_setup_data_model/01_create_db_schema_warehouse.sql` | Database `CORTEX_DEMO_DB`, schema `DWH_SCHEMA`, warehouse `CORTEX_DEMO_WH`, resource monitor `CORTEX_DEMO_COST_MONITOR` (notify 80%, suspend 90%, suspend immediately 100%). |
| 2 | `01_setup_data_model/02_create_dimensions.sql` | The 5 dimension tables with generated data. |
| 3 | `01_setup_data_model/03_create_facts.sql` | `INCIDENT_FACT` with 600 incidents. |
| 4 | `02_setup_cortex_analyst/01_create_semantic_view.sql` | The semantic view. |
| 5 | `02_setup_cortex_analyst/02_create_agent.sql` | The Cortex Agent. |
| 6 | `02_setup_cortex_analyst/03_test_agent_queries.sql` | Asks the agent business questions with `SNOWFLAKE.CORTEX.DATA_AGENT_RUN` and parses the answers. |

**Option 2, fast:** run `consolidated_setup/00_full_setup.sql`, then `consolidated_setup/01_cortex_analyst_semantic_view_and_agent.sql`.

Then chat with the agent in Snowsight (AI & ML > Agents, or Snowflake Intelligence). No secrets or config.

## Expected output

Questions the agent answers from the data:

- Which applications have high downtime but low incident count?
- Which engineers resolve incidents quickly while handling the highest workload?
- Which support team has the highest SLA compliance?
- Show P4 and P5 incidents that breached SLA.
- Which business unit has the highest customer impact?

Each answer shows the SQL it ran, so you can check it.

## Troubleshooting

| Problem | Fix |
|---|---|
| Agent or semantic view syntax error | Your account may not have these features yet. Check your region, or turn on cross-region inference: `ALTER ACCOUNT SET CORTEX_ENABLED_CROSS_REGION = 'ANY_REGION';` |
| Warehouse suspended unexpectedly | The resource monitor hit its quota. Check `cost_monitoring/check_credits_cost.sql` and raise `CREDIT_QUOTA` if needed. |
| Agent picks the wrong metric | Add synonyms or a clearer description to that metric in the semantic view. |

## Cleanup

Run `cleanup/cleanup_objects.sql` (drops the schema, database and warehouse). The resource monitor stays, so also run `DROP RESOURCE MONITOR IF EXISTS CORTEX_DEMO_COST_MONITOR;`.

## What you'll learn

- Designing a dimensional model that an LLM can query well
- Semantic views: metrics, dimensions, relationships and synonyms
- Cortex Agents with the Cortex Analyst text-to-SQL tool
- Keeping AI costs under control with resource monitors
## More from DeeptiBuilds

I build real Snowflake, data engineering and Gen AI projects every week and share the code here.

[![YouTube](https://img.shields.io/badge/YouTube-@DeeptiBuilds-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@DeeptiBuilds)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Deepti%20Agrawal-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/deeptiagrawal29)
[![Medium](https://img.shields.io/badge/Medium-Articles-000000?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@deepti.agl2912)

If this helped, a ⭐ on the repo helps other people find it.
