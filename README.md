### Love Pandey

Senior FP&A Data & AI Architect. I build the data platform underneath group finance and the AI on top of it, and make both trustworthy enough for a CFO to sign off on.

Since 2023 that has meant group P&L forecasting across 9 legal entities at IDnow: DATEV ledgers flowing through LucaNet consolidation into a Snowflake medallion model, dbt GL models on top, Power BI at the end, and an FP&A copilot I'm building on Claude. Before IDnow I did BI and analytics at TCS, Almus Risk Consulting, itmX and Applause, about eight years in all, plus an MBA in Business Risk Management.

**What I'm good at**

I take finance data nobody trusts and make it boring. The 2026 example: one group chart of accounts across 9 entities, 6 accounting standards and 534 accounts, with DATEV, French PCG and Romanian OMFP crosswalks, then five years of actuals remapped from scratch and a Python bridge file that Accounting, FP&A, Commercial and Product now share.

Then I put LLMs where language is the product and keep them away from the arithmetic. Every figure comes from code; the model writes; a test checks the model didn't invent anything.

**Start here: the Kestrel platform**

Six repos built on one fictional 9-entity group, so each layer feeds the next and the numbers agree across all of them. The data is synthetic; the problems are the ones I deal with at work.

| Repo | Layer | What to look at |
|---|---|---|
| [**kestrel-finance-dbt**](https://github.com/LovePandey/finance-ai-portfolio-New) | Data, dbt + Snowflake | Seven local charts of accounts (SKR04, PCG, OMFP, PGC, KMU, RGS, UK) into one tested group P&L. Effective-dated mapping, IAS 21 FX, intercompany elimination, contracts, Snowflake RBAC and row access policies. A clean build ends with two warnings, and both are real close findings |
| [**kestrel-lakehouse**](https://github.com/LovePandey/coursera-test) | Data, Databricks | The same rules as a Lakeflow pipeline with Auto CDC, expectations as close controls, Unity Catalog row filters, a metric view, Genie and `ai_classify` for new account mappings. A parity test holds it to the dbt build to the cent |
| [**kestrel-finance-agent**](https://github.com/LovePandey/kestrel-finance-agent) | AI, MCP + Claude | An MCP server exposing the P&L as governed tools, row-level security by construction, a two-layer SQL guard, audit log, and a 25-question eval harness that checks numbers, grounding, refusals and leaks |
| [**kestrel-forecasting**](https://github.com/LovePandey/kestrel-forecasting) | ML | Hierarchical rolling forecast (90 series, EBITDA coherent at every level), one-off cleaning, a global gradient-boosting model, reconciliation and a 10-origin backtest. Beats the budget on group EBITDA, 3.2% error against 7.1%, and says where it doesn't |
| [**kestrel-finops**](https://github.com/LovePandey/kestrel-finops) | FinOps | SQL on FOCUS billing data: showback, cost per transaction against the P&L, anomalies, drift, Savings Plan sizing, and a month-end cloud accrual that gets within 0.15% of the invoice |
| [**fpa-ai-toolkit**](https://github.com/LovePandey/finance-ai-portfolio) | AI, commentary | Variance, GL anomalies and Claude commentary behind a numeric grounding check that rejects any figure the pipeline didn't compute |

**Stack**

| | |
|---|---|
| Data platform | Snowflake, dbt, DuckDB, SQL, medallion modelling |
| Finance systems | LucaNet, DATEV, group consolidation, multi-GAAP CoA mapping |
| Python & ML | pandas, PySpark, scikit-learn, statsmodels, MLflow, pytest |
| AI | Claude API, MCP servers, agent evals, LLM guardrails, LangGraph, RAG (FAISS) |
| Reporting | Power BI, Tableau, Qlik |
| Also | Databricks (Lakeflow, Unity Catalog, Genie), FinOps on AWS (FOCUS) |

**Certifications**: Certified Claude AI Architect (2026) · Claude 101 and Claude in Action (Anthropic) · DevOps on AWS · Agile Practitioner

**Contact**: [LinkedIn](https://www.linkedin.com/in/lovepandey-fpa) · based in Germany · English, German (B2)
