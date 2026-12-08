<h2>Love Pandey</h2>

**Senior FP&A Data & AI Architect.** I build the data platforms group finance runs on, and the AI that works on top of them, to a standard a CFO will sign off.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-lovepandey--fpa-0A66C2)](https://www.linkedin.com/in/lovepandey-fpa)
![Location](https://img.shields.io/badge/based%20in-Germany-555)
![Languages](https://img.shields.io/badge/English%20%C2%B7%20German%20B2-555)

![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/Microsoft%20Fabric-117865)
![dbt](https://img.shields.io/badge/dbt-FF694B?logo=dbt&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logoColor=black)
![LucaNet](https://img.shields.io/badge/LucaNet-1F3A5F)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?logo=apachespark&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?logo=mlflow&logoColor=white)

### What I do

At IDnow I own group P&L forecasting for 9 legal entities and the platform underneath it: DATEV ledgers into LucaNet consolidation, a Snowflake medallion model with dbt GL models, Power BI Premium on top, and an FP&A copilot on Claude. I lead a team of three and report at CFO level.

Two pieces of work I'd point to:

- **Group chart of accounts.** 534 accounts across 9 entities and 6 accounting standards, with DATEV, French PCG and Romanian OMFP crosswalks. Five years of actuals remapped from scratch, and one Python bridge file that Accounting, FP&A, Commercial and Product now all use.
- **FP&A copilot.** A Claude-powered copilot behind an LLM gateway, governed by a 34-test evaluation harness that runs every night for about €0.06. The rule that makes finance trust it: every figure comes from code, the model only writes, and a test fails if it invents a number.

Before IDnow: eight years in BI and analytics at TCS, Almus Risk Consulting, itmX and Applause, and an MBA in Business Risk Management.

### Portfolio: the Kestrel platform

Six repos built on one fictional 9-entity group, so each layer feeds the next and the numbers agree across all of them. The data is synthetic; the problems are the ones I deal with at work.

| Repo | Layer | What to look at |
|---|---|---|
| [**kestrel-finance-dbt**](https://github.com/LovePandey/finance-ai-portfolio-New) | Data, dbt + Snowflake | Seven local charts of accounts (SKR04, PCG, OMFP, PGC, KMU, RGS, UK) into one tested group P&L. Effective-dated mapping, IAS 21 FX, intercompany elimination, contracts, Snowflake RBAC and row access policies. A clean build ends with two warnings, and both are real close findings |
| [**kestrel-lakehouse**](https://github.com/LovePandey/coursera-test) | Data, Databricks | The same rules as a Lakeflow pipeline with Auto CDC, expectations as close controls, Unity Catalog row filters, a metric view, Genie and `ai_classify` for new account mappings. A parity test holds it to the dbt build to the cent |
| [**kestrel-finance-agent**](https://github.com/LovePandey/kestrel-finance-agent) | AI, MCP + Claude | An MCP server exposing the P&L as governed tools, row-level security by construction, a two-layer SQL guard, audit log, and a 25-question eval harness that checks numbers, grounding, refusals and leaks |
| [**kestrel-forecasting**](https://github.com/LovePandey/kestrel-forecasting) | ML | Hierarchical rolling forecast (90 series, EBITDA coherent at every level), one-off cleaning, a global gradient-boosting model, reconciliation and a 10-origin backtest. Beats the budget on group EBITDA, 3.2% error against 7.1%, and says where it doesn't |
| [**kestrel-finops**](https://github.com/LovePandey/kestrel-finops) | FinOps | SQL on FOCUS billing data: showback, cost per transaction against the P&L, anomalies, drift, Savings Plan sizing, and a month-end cloud accrual that gets within 0.15% of the invoice |
| [**fpa-ai-toolkit**](https://github.com/LovePandey/finance-ai-portfolio) | AI, commentary | Variance, GL anomalies and Claude commentary behind a numeric grounding check that rejects any figure the pipeline didn't compute |

### Stack, and what I use it for

| | How I use it |
|---|---|
| **Snowflake** | Medallion model for group finance; RBAC with least-privilege roles, row access policies, resource monitors and cost tracking |
| **Databricks** | Lakeflow pipelines with Auto CDC and expectations as close controls; Unity Catalog row filters; metric views for governed KPIs; Genie; `ai_classify` |
| **Microsoft Fabric & Power BI** | Fabric lakehouses and semantic models; Power BI Premium group P&L reporting |
| **dbt** | GL models, data contracts and unit tests; one codebase deployed to Snowflake and DuckDB |
| **Finance systems** | LucaNet consolidation, DATEV, intercompany elimination and reconciliation, IAS 21 FX translation, multi-GAAP chart-of-accounts mapping (SKR04, PCG, OMFP, PGC) |
| **AI engineering** | MCP servers with role-based row security and SQL guards; eval harnesses with SQL ground truth, grounding and leak checks; numeric guardrails on LLM commentary; LLM gateway routing and model-tier benchmarks; Claude API and agent skills |
| **ML and forecasting** | Hierarchical forecasting with reconciliation, gradient boosting and Holt-Winters, rolling-origin backtests, conformal prediction intervals, MLflow, PySpark |
| **FinOps** | FOCUS billing data, cost allocation and showback, unit economics against the P&L, Savings Plan sizing, month-end cloud accruals |
| **Also** | Python, SQL, DuckDB, AWS, Tableau, Qlik |

**Certifications:** Certified Claude AI Architect (2026) · Claude 101 and Claude in Action (Anthropic) · DevOps on AWS · Agile Practitioner

