# Hi, I am Gopal Kholade

AI/ML Engineer and Data Analyst based in Pune, India (`2` years of experience building Python, SQL, and Excel ETL workflows, anomaly checks, and Tableau dashboards, alongside end-to-end ML, Analytics, and Agentic AI systems).

- Portfolio: [gopalkholade.github.io](https://gopalkholade.github.io)
- LinkedIn: [linkedin.com/in/gopalkholade](https://www.linkedin.com/in/gopalkholade)
- Tableau Public: [public.tableau.com/app/profile/gopal.kholade](https://public.tableau.com/app/profile/gopal.kholade)
- Email: `kholadegopal12@gmail.com`

---

## Featured Systems

### Agentic AI & Applied ML
- **[MCP + Text2SQL Analytics Agent](https://github.com/Gopalkholade/MCP-Text2SQL-Analytics-Agent)** (`Python`, `MCP`, `LangGraph`, `DuckDB`, `PostgreSQL`, `SQLGlot`, `Langfuse`)
  Read-only natural-language analytics agent combining Model Context Protocol, RAG schema-linking, and **SQLGlot** AST security checks to block unsafe DML/DDL queries while generating validated SQL, Vega-Lite/Plotly chart specs, and offline LLM eval benchmarks (runs locally via Ollama or on AWS/Azure via HCL).
- **[Multimodal Financial & Document Reconciliation Engine](https://github.com/Gopalkholade/Multimodal-Financial---Document-Reconciliation-Engine)** (`FastAPI`, `LangGraph`, `PostgreSQL/pgvector`, `Next.js 15`, `TypeScript`, `Docker`)
  Auditable invoice, receipt, and ledger reconciliation engine with two-stage fuzzy + deterministic matching, strict `Decimal` math guardrails, durable LangGraph human-in-the-loop interrupts, and a spatial bounding-box review workbench.
- **[Agentic Career & Resume Intelligence](https://github.com/Gopalkholade/Agentic-Career-Resume-Intelligence)** (`LangGraph`, `Hybrid RAG`, `FastAPI`, `QLoRA`, `Next.js 16`, `MLflow`)
  Four-stage stateful LangGraph pipeline (`JobRequirementExtractor -> SkillGapSemanticMatcher -> TailoredResumeCoverLetterGenerator -> HumanInTheLoopApproval`) with BM25 + dense RRF `CandidateFact` grounding, Langfuse tracing, and `Qwen2.5-3B-Instruct` QLoRA evaluation scripts.

### Data Engineering, Analytics & Experimentation
- **[Modern ELT & Dimensional Modeling Pipeline](https://github.com/Gopalkholade/Modern-ELT-Dimensional-Modeling-Pipeline)** (`Apache Airflow`, `Snowflake`, `dbt Core`, `Power BI DAX/RLS`, `GitHub Actions`)
  Incremental Airflow CDC ingestion into Snowflake with watermarking and lookback buffers, dbt Core Kimball star schema with SCD Type 2 history, staging contracts, ephemeral PR schema CI gates (`sqlfluff`, `dbt build`), and Power BI `_Measures` / RLS definitions.
- **[End-to-End Customer Churn, Experimentation & Uplift Platform](https://github.com/Gopalkholade/Customer-Churn-Experimentation-Uplift)** (`PySpark`, `CatBoost`, `LightGBM`, `DuckDB`, `SHAP`, `MLflow`, `FastAPI`)
  Processed **20.69M REES46 events** into SHA-256 Parquet with 52 point-in-time PySpark features (leakage unit-tested), CatBoost (`0.9567` PR-AUC, `0.8051` ROC-AUC), DuckDB cohort/funnel SQL (`2.49%` conversion), CUPED variance reduction (`-75.8%`), and T-learner uplift (`0.942` Qini).
- **[Autobot Job Monitor](https://github.com/Gopalkholade/autobotjob-main)** (`Python`, `ATS APIs`, `Telegram Bot API`)
  Automated role discovery pipeline tracking public ATS portals, filtering for India and remote AI/ML/Data openings, deduplicating postings, and routing structured alerts via Telegram.

---

## Core Stack

- **AI / ML & Serving:** Python, PyTorch, Scikit-Learn, CatBoost, LightGBM, XGBoost, SHAP, Hugging Face (`transformers`, `peft`, `trl`, `bitsandbytes`), LangGraph, MCP, Hybrid RAG (`pgvector`, BM25), FastAPI, Docker, MLflow, Langfuse
- **Data, Warehousing & BI:** SQL (PostgreSQL, DuckDB, Snowflake, MySQL), PySpark, Apache Airflow, dbt Core, Power BI (DAX, RLS), Tableau, Excel (`XLOOKUP`, Pivot Tables), A/B Testing & CUPED
