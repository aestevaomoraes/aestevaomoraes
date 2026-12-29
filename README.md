# Hi, I'm Antonio Estevão Moraes

**Operations Analytics | Analytics Engineering | Telecom Operations**

Brazil · SQL · Python · dbt · BigQuery · DuckDB · Business Intelligence

## About me

I bring more than 23 years of experience in telecommunications operations, performance monitoring, and service management. My work connects operational knowledge with data analysis, process automation, and the development of reliable business metrics.

My portfolio focuses on translating business questions into SQL analyses, data models, and dashboards, with applications in SLA monitoring, backlog management, revenue analysis, and operational performance.

**Professional focus:** Analytics Engineering, Operations Analytics, data modeling, and automation.

## Technical skills

| Area | Technologies and practices |
| --- | --- |
| Analytics Engineering | dbt Core, staging/intermediate/marts, dimensional modeling, data tests, and lineage with `source()` and `ref()` |
| SQL & analytical databases | BigQuery, PostgreSQL, DuckDB, CTEs, joins, window functions, aggregations, ARRAY, STRUCT, and UNNEST |
| Python & statistics | pandas, NumPy, SciPy, exploratory analysis, visualization, and hypothesis testing |
| Business Intelligence & automation | Power BI, DAX, Power Query, Looker Studio, AWS QuickSight, Excel, and Power Automate |
| Development | Git, GitHub, GitHub Codespaces, VS Code, and Jupyter |

## Selected projects

### [Claude Platform 101 Labs — Telecom Operations Assistant](https://github.com/aestevaomoraes/claude-platform-101-labs)

**Python · Claude API · Claude Code · Agentic AI · MCP**

Hands-on AI Engineering labs featuring an agentic assistant for Telecom B2B incident analysis, deterministic SLA calculations, six agent tools, cost management and 32 passing automated tests.

### [Telecom Repair Manager — Local-First SQLite WASM, PWA & Harness Engineering](https://github.com/aestevaomoraes/telecom-repair-manager)

**HTML5 · CSS3 · JavaScript · SQLite WASM (`sql.js`) · IndexedDB · Chart.js · PWA · GitHub Actions**

Local-first web application (zero backend) for telecom fault tracking, ticketing, repair logs, POP/asset management, and operational KPIs (**SLA compliance**, **MTTR**, and **recurring assets**), built end-to-end with **Harness Engineering** across Google Antigravity, Claude Code, and independent read-only review with OpenAI Codex. Features a deterministic 2026 synthetic dataset (**1,000 tickets**), Admindek-inspired dashboard with `30D`/`90D`/`ANO` time-series charts, transactional ticket status workflows, business-invariant `.db` backup validation, CSV export, multi-tab revision locking (`BroadcastChannel` + `IndexedDB`), and offline-ready Service Worker with atomic versioned caching. Backed by a `schema.sql` single source of truth, deterministic `pre-commit` secret/data-leak hook (`core.hooksPath`), **106 Node.js + 19 Python tests**, and automated GitHub Actions CI/CD deploying to [GitHub Pages](https://aestevaomoraes.github.io/telecom-repair-manager/).


### [Employee Attrition Dashboard — People Analytics & Harness Engineering](https://github.com/aestevaomoraes/employee-attrition-dashboard)

**Python · JavaScript · HTML/CSS · GitHub Actions · GitHub Pages · Harness Engineering**

Executive **dark command center** dashboard (with manual dark/light mode saved in `localStorage`) analyzing **699,689 synthetic employee records** from Kaggle Playground Series S6E12 (Predicting Employee Attrition). Compacts the raw dataset into a **307 KB** aggregated JSON cube (`10,200` filter combinations) with zero `NaN`/`Infinity` values and strict non-causal, small-sample (`n < 500` / `< 2%`) guardrails. Built with layered **Harness Engineering** practices: `AGENTS.md` / `CLAUDE.md` + People Analytics `SKILL.md`, a deterministic `scripts/pre-commit` hook via `core.hooksPath` blocking raw data files and non-finite JSON tokens, and a GitHub Actions CI/CD workflow that audits the full git history before deploying to [GitHub Pages](https://aestevaomoraes.github.io/employee-attrition-dashboard/). Includes a **What-if turnover cost simulator**, a **side-by-side group comparator**, and a dynamic **"Leitura do recorte"** executive summary with one-click copy.

### [Airline Satisfaction Dashboard — Harness Engineering, Skills & CI/CD](https://github.com/aestevaomoraes/airline-satisfaction-dashboard)

**Python · JavaScript · SVG/CSS · GitHub Actions · GitHub Pages · Harness Engineering**

Interactive executive dashboard analyzing **699,635 passengers** from Kaggle Playground Series S6E10 (Predicting Airline Satisfaction), built end-to-end with **Harness Engineering** across Google Antigravity and Claude Code. Compacts a 64.13 MB raw CSV into a **432.3 KB pre-aggregated JSON cube** (369 filter combinations) for exact weighted averages with zero external chart dependencies. Enforces `AGENTS.md` / `CLAUDE.md` context, a reusable `executive-dashboard` **`SKILL.md`**, `.gitignore` guardrails, and automated **GitHub Actions** validation (`validate.yml`). Features a dynamic **"Leitura do recorte"** executive summary card (live delta vs. baseline, findings, recommendations, and small-sample alerts for *n* < 500). Key finding: overall satisfaction is **44.4%**, ranging from **72.5%** in Business to **16.8%** in Economy, and dropping from **45.2%** (on time) to **30.6%** (16–60 min arrival delay). Includes a [live GitHub Pages dashboard](https://aestevaomoraes.github.io/airline-satisfaction-dashboard/) with dark/light mode and responsive cross-filtering.


### [Customer Churn Dashboard — Harness Engineering & CI/CD](https://github.com/aestevaomoraes/customer-churn-dashboard)

**Python · JavaScript · Chart.js · GitHub Actions · GitHub Pages · Harness Engineering**

Interactive executive dashboard analyzing **594,194 customers** from Kaggle Playground Series S6E3 (Predict Customer Churn), built from scratch using **Harness Engineering** practices across Google Antigravity and Claude Code. Compacts an ~80 MB dataset into a 41 KB JSON, enforces strict `AGENTS.md` / `CLAUDE.md` context and `.gitignore` guardrails, and runs **26 automated tests** (data integrity + UI across 1,440 filter combinations and responsive viewports) on GitHub Actions. Key finding: churn drops from **54.35%** in the first 6 months to **5.27%** after 48 months, with **22.52%** of customers accounting for **27.90%** of monthly revenue. Includes a [live GitHub Pages dashboard](https://aestevaomoraes.github.io/customer-churn-dashboard/) with dark/light mode and dynamic cross-filtering.

### [Extreme Data Cleansing — dbt + BigQuery](https://github.com/aestevaomoraes/extreme-data-cleansing-dbt-bigquery)

**DuckDB · dbt Core · BigQuery · GitHub Actions · Streamlit**

End-to-end Analytics Engineering pipeline. A Python/DuckDB generator creates intentionally corrupted data (duplicates, mixed date formats, dirty currency strings, missing values). dbt models in BigQuery clean it through staging, intermediate and marts layers, with multi-currency conversion and an SCD Type 2 customer dimension. Includes 14 data tests, a CI workflow that runs `dbt build` on every pull request, and a [live Streamlit dashboard](https://saneamento-extremo-dbt.streamlit.app) with business KPIs and a data quality audit page.

### [Telco Analytics Platform](https://github.com/aestevaomoraes/telco-analytics-platform)

**DuckDB · dbt Core · Python · Parquet**

Operational analytics using 10,000 synthetic telemetry events. The documented implementation includes a staging model and an aggregated data mart for SLA breach analysis by network node, supported by Python visualizations. The project is under development.

### [Commerce Analytics](https://github.com/aestevaomoraes/commerce-analytics-dbt-bigquery)

**dbt Core · BigQuery · SQL · YAML**

Layered transformation pipeline over the public TheLook E-Commerce dataset. Includes order-level financial aggregation, gross margin calculations, and the `fct_orders` and `dim_customers` models. The repository documents 24 data tests covering uniqueness, nullability, relationships, and accepted values.

### [Operational Data Update Automation](https://github.com/aestevaomoraes/automacao-estacoes-deaverage)

**Power Automate · Python · Power Query · Excel COM · Windows Task Scheduler**

End-to-end automation of operational data updates including XLSB-to-XLSX conversion, Power Query refresh, ETL refresh, audit logging, scheduling and unattended execution. The solution is fully documented, versioned with Git/GitHub and running in production.

### [Austin Bikeshare Analytics](https://github.com/aestevaomoraes/austin-bikeshare-analytics-dbt-bigquery)

**dbt Core · BigQuery · SQL · Jinja**

Analytics pipeline over a dataset documented at more than 2.9 million trips. Includes staging and intermediate transformations, station and trip models, a monthly station summary, temporal categorization, and separate development and production targets.

### [Transportadora Operations Analytics](https://github.com/aestevaomoraes/transportadora-operations-analytics)

**PostgreSQL · SQL · Looker Studio**

Educational logistics scenario combining analytical views, operational and financial KPIs, and an executive dashboard. Includes 15 documented SQL analyses covering routes, drivers, revenue, margins, rankings, and temporal trends.

### [Google Analytics Revenue & Conversion Analysis](https://github.com/aestevaomoraes/google-analytics-revenue-conversion-analysis)

**BigQuery · SQL · ARRAY · STRUCT · UNNEST**

Analysis of nested and repeated session data from the public Google Analytics sample dataset. Queries explore conversion, revenue, acquisition channels, landing pages, devices, and engagement.

### [DuckDB SQL Portfolio](https://github.com/aestevaomoraes/duckdb-sql-portfolio)

**DuckDB · Python · pandas · GitHub Codespaces**

Reproducible SQL study environment with CSV loading and table registration in DuckDB. Includes reusable SQL scripts and notebooks for joins, aggregations, window functions, rankings, and exploratory analysis.


### [DuckDB Masterclass — From Fundamentals to Advanced Analytics](https://github.com/aestevaomoraes/duckdb-masterclass)

**DuckDB · Advanced SQL · Python · Jupyter Notebook · Data Engineering**

A hands-on learning project covering DuckDB architecture, advanced SQL analytics, temporal joins, data integration, and query optimization.
The repository features 14 technical chapters with Jupyter notebooks, guided labs, practical exercises, and Operations Analytics use cases.
**Status:** Active development and technical validation.


### Additional technical work

- [BigQuery Advanced Aggregations](https://github.com/aestevaomoraes/bigquery-agregacoes-especiais-ecommerce) — Seven documented queries using `APPROX_COUNT_DISTINCT`, `APPROX_QUANTILES`, `ARRAY_AGG`, `STRUCT`, `LOGICAL_AND`, and `LOGICAL_OR`.
- [Loja Premium Sales Analytics](https://github.com/aestevaomoraes/looker-bigquery-sales-lojpremium) — Google Sheets, BigQuery SQL views, and Looker Studio, with Brazilian currency string cleaning and type standardization.
- [Telecom Revenue Analysis](https://github.com/aestevaomoraes/t-test-salary-analysis) — Educational comparison of ARPU between customer plans using synthetic data, Python, pandas, and Welch's t-test.
- [AWS QuickSight Analytics Dashboard](https://github.com/aestevaomoraes/aws-quicksight-analytics-dashboard) — Interactive filters, parameters, KPI monitoring, and regional and customer satisfaction analyses.
- [Looker Studio + BigQuery Dashboard](https://github.com/aestevaomoraes/looker-studio-bigquery-dashboard) — SQL views, calculated fields, and interactive business reporting.

[Browse all public repositories](https://github.com/aestevaomoraes?tab=repositories)

## Learning & development

**Completed learning tracks**

- DataCamp — Associate Data Analyst in SQL
- DataCamp — Data Analyst in Python
- DataCamp — Data Analyst in Databricks
- DataCamp — dbt Fundamentals
  
 **Courses & Professional Development**

- **Power BI** — Formação Completa em Power BI · Power BI Specialist
- **Udemy** — Estatística para Análise de Dados · Álgebra Linear para ML · SQL para Análise de Dados · AWS QuickSight
- **LinkedIn Learning** — Fundamentos de Estatística

**Current learning priorities**

- DuckDB + Polars for Operations Analytics, with advanced dbt practice
- Continued development in Python, statistics, and Data Science

**Study lab:** [Databricks Lab](https://github.com/aestevaomoraes/databricks-lab) — SQL, Python, PySpark, Delta Lake, and Lakehouse studies.

## Contact

Interested in technical exchanges and collaboration on analytics, automation, and operational data projects.

- [LinkedIn — Antonio Neto](https://www.linkedin.com/in/antonio-neto-09518686/)
- Email: aestevao@gmail.com
