# Awesome-Financial-Budgeting-Planning

## Top Financial Budgeting & Planning Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on FP&A Budgeting & Rolling Forecasts, Multi-Dimensional Scenario Modeling, Headcount & OpEx Planning, Budget-vs-Actual Variance Analysis, Semantic Metric Layers & Spreadsheet-Database Hybrids*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Budgeting & Planning (FP&A)**. These planning engines, spreadsheet-database hybrids, semantic metric layers, and ERP budgeting suites empower CFOs, FP&A analysts, and department heads to build driver-based financial models, manage departmental budgets, simulate what-if cash-flow and headcount scenarios, and automate real-time Budget-vs-Actual variance reporting.



**Examples** include Sage Intacct Planning (Sage Budgeting and Planning), Workday Adaptive Planning, Anaplan, Planful, Vena Solutions, Pigment, Datarails, Jirav, Cube Cloud, and Mosaic (HiBob FP&A) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, multi-dimensional spreadsheet-database & Excel modeling engines (Grist, Univer, xlwings, NocoDB, Baserow), enterprise ERP cost-center budgeting & accounting suites (ERPNext, Odoo Community, Akaunting, Bigcapital), local-first budgeting & plain-text ledger engines (Actual Budget, Firefly III, hledger/Beancount), and semantic BI & forecasting platforms (Cube, Evidence, Metabase, Apache Superset, Nixtla StatsForecast) — ideal for CFOs, FP&A leads, financial controllers, and analytics engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Workday Adaptive Planning](https://workday.com)** | Enterprise cloud FP&A platform uniting continuous financial budgeting, workforce headcount planning, sales capacity modeling, and multi-dimensional scenario forecasting. | ~$25,000+/year (entry/pilot deployments; mid-market $80,000–$300,000+/year) | 30-day free trial (sandbox/test-drive with core planning features, reporting walkthrough, and foundational modeling; no production rollout) | ~$38B–$45B market cap (~$9.55B–$10.4B annual revenue) |
| **[Sage Intacct Planning](https://sage.com)** | Cloud budgeting, forecasting, and what-if scenario planning software integrated natively with Sage Intacct General Ledger for collaborative departmental budgets and rolling forecasts. | ~$15,000–$35,000+/year (core Sage Intacct starts ~$11,000–$12,000/year + Planning add-on) | No free tier or self-serve free trial (custom guided demo only) | Multi-billion LSE-listed parent (The Sage Group plc, LSE: SGE) |
| **[Anaplan](https://anaplan.com)** | Cloud-native Connected Planning platform powered by the in-memory Hyperblock engine linking corporate finance, supply chain, workforce, and revenue plans in real time. | ~$30,000–$50,000/year (entry single-use-case; enterprise $150,000–$1,000,000+/year) | No public free tier or free trial (90-day learning environment strictly for Level 1/2 certification students) | $10.4B–$10.7B acquisition valuation (Thoma Bravo; ~$592.2M FY22 revenue) |
| **[Mosaic (Strategic Finance / HiBob FP&A)](https://mosaic.tech)** | Strategic finance platform connecting ERP, CRM, HRIS, and billing data in real time to automate SaaS metrics, headcount planning, and dynamic cash-flow forecasting. | ~$6–$12+ PEPM (HiBob core HR base; Bob Finance/FP&A bundled via custom quote) | No free tier or free trial (requires custom sales demo and quote) | ~$3.2B valuation (~$400M est. annual revenue; parent HiBob) |
| **[Pigment](https://pigment.com)** | Modern business planning and FP&A platform offering intuitive multi-dimensional modeling, real-time ERP/HRIS connectors, scenario branching, and collaborative board reporting. | ~$30,000–$50,000/year (entry/pilot; mid-market $75,000–$200,000+/year) | No free tier or self-serve free trial (scheduled demo and tailored PoC/pilot only) | $2.3B valuation ($100M+ ARR) |
| **[Vena Solutions](https://venasolutions.com)** | Complete FP&A platform combining a native Microsoft Excel interface with a centralized OLAP database, workflow approvals, and audit trails for budgeting and close management. | ~$450/user/month (~$75,000–$250,000+ total first-year cost incl. implementation) | No free tier or free trial (scheduled demo and PoC discussions only) | ~$1B valuation (~$100M est. ARR) |
| **[Datarails](https://datarails.com)** | Excel-native FP&A solution allowing finance teams to keep existing Excel financial models while automating ERP/CRM data consolidation, version control, and variance dashboards. | ~$24,000/year (entry/2-user setup; scales to $50,000–$150,000+/year) | No free tier or self-serve free trial (custom demo and quote only) | ~$174M total VC funding raised (private; valuation/ARR undisclosed) |
| **[Planful](https://planful.com)** | Cloud Financial Performance Management (FPM) suite automating structured budgeting, financial consolidation, cash-flow forecasting, and executive management reporting. | ~$15,000–$20,000/year (entry; median mid-market ~$42,000/year) | No free tier or self-serve free trial (scheduled demo and paid agreement required) | ~$90M–$145M est. ARR (private, PE-backed; valuation undisclosed) |
| **[Cube Cloud](https://cube.dev)** | Universal semantic layer and FP&A data hub featuring native Excel and Google Sheets add-ins (`Cube for Excel`) that sync governed warehouse metrics and budgets bi-directionally. | $40/developer/month + ~$0.10/CCU ($99/month minimum on Starter) | Free-forever Cloud Free Tier (capped monthly AI tokens, restricted daily requests & workbooks) + open-source Cube Core | ~$10M–$15M est. annual revenue ($49M+ VC funding; private) |
| **[Jirav](https://jirav.com)** | All-in-one FP&A software built for SMBs and accounting firms uniting driver-based financial modeling, workforce planning, three-statement forecasting, and KPI dashboards. | ~$10,000–$20,000/year (direct business Starter); $50/month (accounting/vCFO wholesale) | No free tier or self-serve free trial (demo and sales-assisted PoC only) | ~$10M+ est. ARR ($33.6M total VC funding; private) |



## Open-Source GitHub Projects



- **[Grist (`gristlabs/grist-core`)](https://github.com)**  

  Flagship open-source relational spreadsheet-database hybrid (Pigment/Airtable/Excel alternative) combining Excel-compatible and Python formulas, scenario modeling tables, granular ACLs, and dynamic budget dashboards.



- **[ERPNext (`frappe/erpnext` - Cost-Center Budgeting & Financial Statements)](https://github.com)**  

  Comprehensive open-source enterprise ERP featuring multi-company and cost-center budgeting, monthly budget distribution curves, automated Purchase Order / Expense stop-or-warn budget enforcement, and real-time Budget-vs-Actual reports.



- **[Odoo Community Edition (`odoo/odoo` - Analytic Accounting & Spreadsheet)](https://github.com)**  

  Modular open-source business suite uniting double-entry accounting, analytic cost-center budgets, and native live spreadsheet cells linked directly to General Ledger actuals and forecasts.



- **[Actual Budget (`actualbudget/actual`)](https://github.com)**  

  Local-first, privacy-focused open-source zero-based budgeting and cash-flow planning engine written in TypeScript offering multi-account reconciliation, scheduled recurring transactions, and custom reports.



- **[Firefly III (`firefly-iii/firefly-iii`)](https://github.com)**  

  Battle-tested, self-hosted open-source financial manager built with PHP/Laravel supporting double-entry bookkeeping, strict departmental/category budgets, rule-based auto-categorization, and multi-currency tracking.



- **[Cube (`cube-js/cube`)](https://github.com)**  

  Leading open-source universal semantic layer and headless BI engine providing centralized financial KPI definitions, pre-aggregations, row-level security, and SQL/REST/GraphQL APIs for FP&A reporting.



- **[Univer (`dream-num/univer`)](https://github.com)**  

  High-performance open-source enterprise spreadsheet engine written in TypeScript featuring 400+ Excel-compatible financial functions (`NPV`, `IRR`, `XIRR`, `PMT`), pivot tables, and collaborative grids.



- **[xlwings (`xlwings/xlwings`)](https://github.com)**  

  Premier open-source Python library bridging Microsoft Excel workbooks with live ERP/SQL databases and Python financial models—replacing brittle VBA macros with clean, version-controlled Python UDFs.



- **[Akaunting (`akaunting/akaunting`) & Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  

  Modern, self-hosted open-source double-entry accounting platforms featuring cash-flow forecasting, vendor bills, expense categorization, and real-time P&L / Balance Sheet reporting.



- **[hledger (`simonmichael/hledger`) & Beancount (`beancount/beancount`)](https://github.com)**  

  Auditable, Git-versioned open-source Plain Text Accounting systems enabling finance engineers to model budgets, run balance assertions, and compare `budget vs actual` statements directly in Git.



- **[NocoDB (`nocodb/nocodb`) & Baserow (`bram2w/baserow`)](https://github.com)**  

  Open-source collaborative spreadsheet-database platforms widely used by finance teams to build departmental budget intake sheets, headcount hiring plans, and approval workflows over PostgreSQL.



- **[StatsForecast (`Nixtla/statsforecast`) & Prophet (`facebook/prophet`)](https://github.com)**  

  High-speed open-source Python time-series forecasting libraries enabling FP&A teams to generate driver-based revenue, churn, and seasonal cash-flow projections across thousands of SKUs or business units.



- **[Evidence (`evidence-dev/evidence`)](https://github.com)**  

  Modern open-source Business Intelligence-as-Code framework building interactive, audit-ready FP&A board packs and Budget-vs-Actual variance reports using Markdown and SQL over DuckDB/PostgreSQL.



- **[Metabase (`metabase/metabase`) & Apache Superset (`apache/superset`)](https://github.com)**  

  Enterprise open-source Business Intelligence platforms layered over financial databases to visualize burn rate, runway, gross margin, and departmental budget variance dashboards.



- **[Airbyte (`airbytehq/airbyte`) & dlt (`dlt-hub/dlt`)](https://github.com)**  

  Leading open-source ELT data ingestion tools automatically pulling actuals from Xero, QuickBooks, NetSuite, Stripe, Salesforce, and HRIS systems into a central FP&A warehouse.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source SQL transformation framework codifying three-statement financial rollups (P&L, Balance Sheet, Cash Flow), FX currency conversions, and variance logic in Git.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast open-source in-process analytical SQL database capable of querying millions of general ledger rows, Parquet files, and `.xlsx` budget templates in milliseconds.



- **[Wallos (`ellite/Wallos`)](https://github.com)**  

  Clean, self-hosted open-source recurring subscription and vendor contract tracker helping finance and IT teams forecast software renewals and multi-currency OpEx commitments.



- **[n8n (`n8n-io/n8n`)](https://github.com)**  

  Self-hostable workflow automation engine connecting budget threshold alerts, departmental submission reminders, ERP actuals syncs, and weekly CFO cash-position digests to Slack/email.
