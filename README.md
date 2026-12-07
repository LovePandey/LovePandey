### Love Pandey

Senior FP&A Data & AI Architect. I build the data platform underneath group finance and the AI on top of it, and make both trustworthy enough for a CFO to sign off on.

Since 2023 that has meant group P&L forecasting across 9 legal entities at IDnow: DATEV ledgers flowing through LucaNet consolidation into a Snowflake medallion model, dbt GL models on top, Power BI at the end, and an FP&A copilot I'm building on Claude. Before IDnow I did BI and analytics at TCS, Almus Risk Consulting, itmX and Applause, about eight years in all, plus an MBA in Business Risk Management.

**What I'm good at**

I take finance data nobody trusts and make it boring. The 2026 example: one group chart of accounts across 9 entities, 6 accounting standards and 534 accounts, with DATEV, French PCG and Romanian OMFP crosswalks, then five years of actuals remapped from scratch and a Python bridge file that Accounting, FP&A, Commercial and Product now share.

Then I put LLMs where language is the product and keep them away from the arithmetic. Every figure comes from code; the model writes; a test checks the model didn't invent anything.

**Start here**

Three repos, one platform, built on the same fictional 9-entity group so they plug into each other:

[**kestrel-finance-dbt**](https://github.com/LovePandey/finance-ai-portfolio-New): the data layer on dbt and Snowflake. Seven local charts of accounts (SKR04, PCG, OMFP, PGC, Swiss KMU, Dutch RGS, UK) and three ledger formats into one tested group P&L. Effective-dated CoA mapping, FX per IAS 21, intercompany elimination and reconciliation, an enforced contract on the mart, and Snowflake RBAC, row access policies and cost monitoring. A clean build ends with two warnings, and both are real close findings.

[**kestrel-lakehouse**](https://github.com/LovePandey/coursera-test): the same platform on Databricks. Lakeflow pipeline with Auto Loader, Auto CDC for re-delivered extracts and expectations as close controls; Unity Catalog row filters; a metric view for governed KPIs; a Genie agent; and `ai_classify` proposing group mappings for new local accounts. The finance rules are plain PySpark, tested locally, and a parity test holds them to the dbt build to the cent.

[**fpa-ai-toolkit**](https://github.com/LovePandey/finance-ai-portfolio): the AI layer on top. Variance engine, GL anomaly detection, forecasting with a backtest, and Claude commentary behind a numeric grounding check that rejects any figure the pipeline didn't compute. 30 tests, runs offline in under a minute. The [architecture note](https://github.com/LovePandey/finance-ai-portfolio/blob/main/docs/architecture.md) explains each design decision and what it costs.

**Stack**

| | |
|---|---|
| Data platform | Snowflake, dbt, DuckDB, SQL, medallion modelling |
| Finance systems | LucaNet, DATEV, group consolidation, multi-GAAP CoA mapping |
| Python | pandas, scikit-learn, Streamlit, pytest |
| AI | Claude API, LangGraph, RAG (FAISS), agent chains, eval harnesses, LLM guardrails |
| Reporting | Power BI, Tableau, Qlik |
| Also | Databricks (Bronze→Gold pipelines, Genie agents), AWS |

**Certifications**: Certified Claude AI Architect (2026) · Claude 101 and Claude in Action (Anthropic) · DevOps on AWS · Agile Practitioner

**Contact**: [LinkedIn](https://www.linkedin.com/in/lovepandey-fpa) · based in Germany · English, German (B2)
