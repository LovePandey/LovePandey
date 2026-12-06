### Love Pandey

Senior FP&A Data & AI Architect. I build the data platform underneath group finance and the AI on top of it, and make both trustworthy enough for a CFO to sign off on.

Since 2023 that has meant group P&L forecasting across 9 legal entities at IDnow: DATEV ledgers flowing through LucaNet consolidation into a Snowflake medallion model, dbt GL models on top, Power BI at the end, and an FP&A copilot I'm building on Claude. Before IDnow I did BI and analytics at TCS, Almus Risk Consulting, itmX and Applause, about eight years in all, plus an MBA in Business Risk Management.

**What I'm good at**

I take finance data nobody trusts and make it boring. The 2026 example: one group chart of accounts across 9 entities, 6 accounting standards and 534 accounts, with DATEV, French PCG and Romanian OMFP crosswalks, then five years of actuals remapped from scratch and a Python bridge file that Accounting, FP&A, Commercial and Product now share.

Then I put LLMs where language is the product and keep them away from the arithmetic. Every figure comes from code; the model writes; a test checks the model didn't invent anything.

**Start here**

[**fpa-ai-toolkit**](https://github.com/LovePandey/finance-ai-portfolio): month-end FP&A with LLMs, built so the numbers can't be made up. Variance engine, GL anomaly detection, forecasting with a backtest, and Claude commentary behind a numeric grounding check that rejects any figure the pipeline didn't compute. 30 tests, CI, runs offline in under a minute. The [architecture note](https://github.com/LovePandey/finance-ai-portfolio/blob/main/docs/architecture.md) explains the design decisions and what each one costs.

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
