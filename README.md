# Hi, I'm Antonio Estevão Moraes

**Operations Analytics · Analytics Engineering · AI-Assisted Delivery (Telecom B2B)**

Brazil · SQL · Python · dbt Core · BigQuery · DuckDB · Agentic AI · Business Intelligence

## About me

I bring **23+ years of experience** in telecommunications operations, B2B SLA management, performance monitoring, and field service execution. I bridge the gap between **business operations and modern data engineering** — turning complex operational bottlenecks into reliable SQL models, executive dashboards, and automated decision workflows.

Rather than focusing on code alone, my portfolio prioritizes **business value, data trust, and decision speed**: reducing MTTR, protecting SLA compliance, estimating turnover/churn financial impact, and deploying reproducible pipelines with automated quality guardrails.

**Target roles:** Analytics Engineer · Operations Analytics Specialist · Data Analyst (Senior) · BI / AI-Assisted Analytics

---

## Technical skills

| Area | Technologies and practices |
| :--- | :--- |
| **Analytics Engineering** | dbt Core (`staging`/`intermediate`/`marts`), dimensional modeling, SCD Type 2, data tests, lineage (`source()`/`ref()`), CI/CD |
| **SQL & Analytical Engines** | BigQuery, PostgreSQL, DuckDB, CTEs, window functions, `ARRAY`, `STRUCT`, `UNNEST` |
| **Python & Statistics** | pandas, NumPy, SciPy, exploratory analysis, hypothesis testing, data validation |
| **AI Engineering & Agentic Workflows** | Claude API, MCP (Model Context Protocol), Claude Code, Harness Engineering (`AGENTS.md`/`CLAUDE.md`, `SKILL.md`, automated `pre-commit` & CI audits) |
| **BI & Process Automation** | Power BI, DAX, Power Query, Looker Studio, AWS QuickSight, Excel COM, Power Automate |
| **Engineering Practices** | Git, GitHub Actions, GitHub Pages, Streamlit, SQLite WASM, VS Code, Codespaces |

---

## Featured projects (Business Impact & Engineering)

### [Claude Platform 101 Labs — Telecom Operations Assistant](https://github.com/aestevaomoraes/claude-platform-101-labs)
**Python · Claude API · Agentic AI · MCP**

- **Business problem:** Slow, manual triage of B2B telecom incidents and inconsistent SLA calculations.
- **Solution & impact:** Built an agentic AI assistant with **6 specialized tools**, deterministic SLA calculation logic (preventing LLM hallucinations), API cost controls, and **32 passing automated tests**.

### [Credit Risk Simulator — Behavior Scoring, Offline ML & Harness Engineering](https://github.com/aestevaomoraes/credit-risk-simulator)

**Python · scikit-learn · JavaScript (ES Modules) · Playwright · GitHub Actions · GitHub Pages**

- **Business problem:** Risk and finance leaders need to evaluate how tightening or relaxing credit cutoffs impacts portfolio retention, expected default loss, and net profit without relying on black-box models, external backends, or fragmented spreadsheets.
- **Solution & impact:** Built an interactive, offline-first **behavior scoring** simulator on **30,000 credit card client records** (*Default of Credit Card Clients*), exporting a standardized Logistic Regression model (**ROC-AUC 0.7797**, **PR-AUC 0.5449**, **Brier 0.1350**) into pure JavaScript with **1.1e-10 max parity** vs. `scikit-learn`. Enforced Harness Engineering guardrails (`AGENTS.md` / `CLAUDE.md`, `tabular-ml-audit` skill, `pre-commit --history`, **31 Python + 15 Node + 8 Playwright E2E tests**, CI/CD deploy gate) and adjustable simulated assumptions (LGD, CCF, margin). Includes a [live GitHub Pages simulator](https://aestevaomoraes.github.io/credit-risk-simulator/) with dark/light mode, step-curve chart, and individual "what-if" scoring.
  

### [Global E-Commerce Dashboard — Choropleth Map, Cohort/RFM & Harness Engineering](https://github.com/aestevaomoraes/global-ecommerce-dashboard)

**Python · JavaScript (ES Modules) · D3/TopoJSON · Chart.js · GitHub Actions · GitHub Pages**

* **Business problem:** Executive teams need unified visibility into global retail revenue, profit margins, customer retention, and country-level performance across thousands of orders without relying on slow, fragmented spreadsheets or external CDN dependencies.
* **Solution & impact:** Built an interactive, offline-first executive dashboard analyzing **51,290 order lines** (**25,754** composite-key orders, **795** unique customers, **147** countries, **2011–2014**) from the Kaggle Global Superstore dataset (MIT). Compacts data into a **~550 KB gzipped** JSON payload with zero `NaN`/`Infinity` values and local assets in `docs/vendor/`. Features a **vector choropleth world map** (`countries-110m.json`) with **cross-filtering**, `Day / Month / Year` revenue vs. profit analysis, **cohort retention**, **RFM segmentation**, and category/product rankings (preserving all 6 territories without 110m polygons in totals and rankings), backed by layered **Harness Engineering** (`AGENTS.md`/`CLAUDE.md`, `scripts/pre-commit` hook with `--history`, 13 Python contract tests, 23 Node.js pure-module tests) and automated deployment to [GitHub Pages](https://aestevaomoraes.github.io/global-ecommerce-dashboard/).
  

### [Telecom Repair Manager — Local-First Operations App](https://github.com/aestevaomoraes/telecom-repair-manager)
**SQLite WASM · JavaScript · Chart.js · PWA · GitHub Actions**

- **Business problem:** Field and operations teams need reliable fault tracking, MTTR monitoring, and recurring-asset visibility even without stable backend connectivity.
- **Solution & impact:** Delivered a zero-backend, offline-ready PWA tracking **1,000 synthetic 2026 tickets** with transactional workflows, backup invariant checks, `30D`/`90D`/`YEAR` KPI views, and **125 automated tests** (Node.js + Python) deployed via CI/CD to [GitHub Pages](https://aestevaomoraes.github.io/telecom-repair-manager/).

### [Employee Attrition Dashboard — People Analytics & Cost Simulator](https://github.com/aestevaomoraes/employee-attrition-dashboard)
**Python · JavaScript · GitHub Actions · Harness Engineering**

- **Business problem:** HR and finance leaders need to estimate the financial impact of turnover without being misled by small sample sizes.
- **Solution & impact:** Compressed **699,689 employee records** (Kaggle S6E12) into a **307 KB** instant-loading cube (`10,200` filter combinations) featuring a **What-if turnover cost simulator**, side-by-side group comparator, small-sample guardrails (`n < 500`), and automated full-history CI validation on [GitHub Pages](https://aestevaomoraes.github.io/employee-attrition-dashboard/).

### [Airline Satisfaction Dashboard — Executive SLA & Delay Analysis](https://github.com/aestevaomoraes/airline-satisfaction-dashboard)
**Python · JavaScript · SVG/CSS · GitHub Actions**

- **Business problem:** Quantify how operational delays and cabin class drive passenger satisfaction across high-volume flight data.
- **Solution & impact:** Turned a 64 MB dataset (**699,635 passengers**, Kaggle S6E10) into a **432 KB** zero-dependency cube. Highlights that satisfaction ranges from **72.5% (Business)** to **16.8% (Economy)** and drops from **45.2% (on time)** to **30.6% (16–60 min delay)**. [Live Dashboard](https://aestevaomoraes.github.io/airline-satisfaction-dashboard/).

### [Customer Churn Dashboard — Revenue Risk & Retention](https://github.com/aestevaomoraes/customer-churn-dashboard)
**Python · JavaScript · Chart.js · GitHub Actions**

- **Business problem:** Identify which customer segments put monthly recurring revenue at highest risk.
- **Solution & impact:** Analyzed **594,194 customers** (Kaggle S6E3), showing churn falls from **54.35% (first 6 months)** to **5.27% (after 48 months)**, while **22.52% of customers drive 27.90% of monthly revenue**. Backed by **26 automated data/UI tests** on [GitHub Pages](https://aestevaomoraes.github.io/customer-churn-dashboard/).

### [Extreme Data Cleansing — dbt Core + BigQuery](https://github.com/aestevaomoraes/extreme-data-cleansing-dbt-bigquery)
**DuckDB · dbt Core · BigQuery · GitHub Actions · Streamlit**

- **Business problem:** Corrupted operational feeds (duplicates, mixed date formats, dirty currencies) break executive KPIs.
- **Solution & impact:** Built an end-to-end dbt pipeline on BigQuery with multi-currency standardization, SCD Type 2 customer history, **14 data tests** running on every PR via GitHub Actions, and a [live Streamlit Audit App](https://saneamento-extremo-dbt.streamlit.app).

---

## Additional Data & Analytics Projects

- **[Operational Data Update Automation](https://github.com/aestevaomoraes/automacao-estacoes-deaverage)** — Production-grade unattended automation (`Python`, `Power Automate`, `Power Query`, `Excel COM`, `Windows Task Scheduler`) with audit logging.
- **[Commerce Analytics](https://github.com/aestevaomoraes/commerce-analytics-dbt-bigquery)** — `dbt Core` + `BigQuery` layered pipeline (`fct_orders`, `dim_customers`, gross margin) with **24 data tests**.
- **[Austin Bikeshare Analytics](https://github.com/aestevaomoraes/austin-bikeshare-analytics-dbt-bigquery)** — `dbt Core` + `BigQuery` (`2.9M+` trips) with `dev`/`prod` targets and monthly station marts.
- **[Telco Analytics Platform](https://github.com/aestevaomoraes/telco-analytics-platform)** — `DuckDB` + `dbt Core` + `Parquet` SLA breach analysis over 10k telemetry events *(in progress)*.
- **[DuckDB Masterclass](https://github.com/aestevaomoraes/duckdb-masterclass)** — 14-chapter hands-on curriculum covering DuckDB architecture, temporal joins, and Operations Analytics *(in progress)*.
- **[Transportadora Operations Analytics](https://github.com/aestevaomoraes/transportadora-operations-analytics)** — `PostgreSQL` + `Looker Studio` logistics KPIs with 15 documented SQL analyses.
- **[Google Analytics Revenue & Conversion](https://github.com/aestevaomoraes/google-analytics-revenue-conversion-analysis)** — `BigQuery` nested session analysis using `ARRAY`, `STRUCT`, and `UNNEST`.
- **[BigQuery Advanced Aggregations](https://github.com/aestevaomoraes/bigquery-agregacoes-especiais-ecommerce)** — `APPROX_COUNT_DISTINCT`, `APPROX_QUANTILES`, `ARRAY_AGG`, `LOGICAL_AND`/`OR`.
- **[Loja Premium Sales Analytics](https://github.com/aestevaomoraes/looker-bigquery-sales-lojpremium)** — `Google Sheets`, `BigQuery` views, and `Looker Studio` currency cleansing.
- **[Telecom Revenue Analysis](https://github.com/aestevaomoraes/t-test-salary-analysis)** — ARPU comparison between plans using `pandas` and Welch's t-test.
- **[AWS QuickSight Analytics Dashboard](https://github.com/aestevaomoraes/aws-quicksight-analytics-dashboard)** & **[Looker Studio + BigQuery Dashboard](https://github.com/aestevaomoraes/looker-studio-bigquery-dashboard)** — Interactive BI reporting with calculated fields and parameters.
- **[DuckDB SQL Portfolio](https://github.com/aestevaomoraes/duckdb-sql-portfolio)** & **[Databricks Lab](https://github.com/aestevaomoraes/databricks-lab)** — Reproducible SQL, PySpark, Delta Lake, and Lakehouse study labs.

[Browse all public repositories →](https://github.com/aestevaomoraes?tab=repositories)

---

## Learning & development

- **DataCamp Tracks:** Associate Data Analyst in SQL · Data Analyst in Python · Data Analyst in Databricks · dbt Fundamentals
- **Specializations:** Power BI Complete & Specialist · Statistics for Data Analysis · Linear Algebra for ML · SQL for Data Analytics · AWS QuickSight
- **Current Focus:** DuckDB + Polars for Operations Analytics, advanced dbt, and Agentic AI engineering.

---

## Contact

Open to technical discussions and opportunities in **Operations Analytics, Analytics Engineering, and AI-Assisted Data Solutions**.

- **LinkedIn:** [linkedin.com/in/antonio-neto-09518686](https://www.linkedin.com/in/antonio-neto-09518686/)
- **Email:** aestevao@gmail.com
