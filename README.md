# Enterprise Retail Analytics & Customer Churn Data Warehouse Platform

**Technologies**: Microsoft SQL Server 2022 | Python 3.12 | Power BI (Import Mode) | T-SQL | DAX  
**Architecture**: Medallion Data Warehouse (Staging -> Bronze -> Silver -> Gold Star Schema)  
**Domain**: Multi-National E-Commerce & Retail Analytics  
**License**: MIT License  

---

An end-to-end Enterprise Data Engineering and Business Intelligence platform built to ingest, clean, model, and visualize multi-national retail transactional data across seven operating countries, nineteen warehouse hubs, fifteen product categories, and four sales channels over a multi-year timeline (2021 through 2025).

The platform features a **4-Stage Medallion Data Warehouse** in Microsoft SQL Server, an automated **Python orchestration pipeline**, robust **Power Query (M) transformations**, an OLAP **Star Schema** data model, and **six role-tailored Executive Power BI Dashboards** serving the CEO, COO, CFO, and CRM Retention Lead.

---

## Executive Summary & Commercial Impact

Enterprise retail operations frequently face severe margin erosion due to unmanaged promotional discounting, high reverse logistics costs, fulfillment backlogs, and customer churn. This platform resolves these operational friction points by enforcing empirical decision rules grounded in transactional data:

- **Promotional Guardrails & Margin Defense**: Identifies that discounts exceeding 35% collapse net margins from 51.0% to 20.1%, with discounts over 40% triggering a 20.6% negative-profit rate. Enforces a 30% checkout discount ceiling and deactivates deep coupon tiers (SAVE35 through SAVE49).
- **Reverse Logistics & Supplier Quality Auditing**: Isolates that 49.2% of product returns stem from controllable internal and vendor defects (wrong item dispatches, packaging damage, transit delays, and manufacturing flaws). Triggers automated Supplier Corrective Action Requests (SCAR) for vendor-category cells exceeding an 8.0% return rate.
- **Fulfillment Bottleneck Recovery**: Identifies \$11.75M in cancelled net sales and unblocks paid unshipped orders sitting in pick queues past 12-hour windows, raising safety stock reorder points by 25% on top stockout SKUs.
- **Customer Lifecycle Attrition & Margin-Safe Win-Back**: Pinpoints primary attrition cliffs between Order #1 and #2 (28% loss) and Order #3 and #4 (21% loss). Replaces margin-destroying coupons with zero-discount loyalty point nudges for lapsing VIP/Premium accounts, preserving 50.4%–51.8% net margins.

---

## System Architecture

The solution implements a strict Medallion Architecture pattern on Microsoft SQL Server, ensuring data lineage, transactional auditability, and sub-second analytical reporting performance.

```
+-----------------------------------------------------------------------------------+
|                               DATA SOURCE LAYER                                   |
|   Multi-Country Retail CSVs (Customers, Products, Orders, Order Items)            |
+-----------------------------------------------------------------------------------+
                                          |
                                          v  (Bulk Load / NVARCHAR(MAX))
+-----------------------------------------------------------------------------------+
|                        01_STAGING LAYER (MS SQL Server)                           |
|   Unconstrained Plain-Text Ingestion Tables (Zero Schema Crash Guarantee)         |
+-----------------------------------------------------------------------------------+
                                          |
                                          v  (Stored Procedures / Ingestion Timestamps)
+-----------------------------------------------------------------------------------+
|                         02_BRONZE LAYER (MS SQL Server)                           |
|   Immutable Historical Landing Copy (Raw Data Preservation & Audit Lines)         |
+-----------------------------------------------------------------------------------+
                                          |
                                          v  (CTEs / Data Typing / Deduplication / MERGE)
+-----------------------------------------------------------------------------------+
|                         03_SILVER LAYER (MS SQL Server)                           |
|   Cleaned, Typed 3NF Relational Tables (Referential Integrity & Formula Checks)   |
+-----------------------------------------------------------------------------------+
                                          |
                                          v  (Star Schema / Surrogate Keys / Aggregations)
+-----------------------------------------------------------------------------------+
|                         04_GOLD LAYER (MS SQL Server)                             |
|   OLAP Star Schema (Fact_Orders, Fact_OrderItems, Dim_Customer, Dim_Product)      |
|   Role-Specific Pre-Aggregated Analytical SQL Views                               |
+-----------------------------------------------------------------------------------+
                                          |
                                          v  (Import Mode / DAX Measure Engine)
+-----------------------------------------------------------------------------------+
|                   POWER BI PRESENTATION LAYER (6 Dashboards)                      |
|   CEO | COO 1 (Returns) | COO 2 (Bottlenecks) | CFO 1 (Bridge) | CFO 2 | Churn   |
+-----------------------------------------------------------------------------------+
```

---

## Repository Directory Layout

```
.
├── DWH/
│   └── RetailChurn/
│       └── Source/
│           ├── 00_dwh/ddl/             # Database initialization & schema creation
│           ├── 01_staging/             # Staging DDL & Bulk Insert procedures
│           ├── 02_bronze/              # Bronze DDL & raw migration procedures
│           ├── 03_silver/              # Silver DDL, CTE cleaning & MERGE procedures
│           └── 04_gold/                # Gold Star Schema DDL, Fact/Dim loads & Views
├── Python/
│   ├── pipeline_orchestrator.py        # End-to-end 1-click Python pipeline runner
│   ├── requirements.txt                # Dependencies (pyodbc, python-dotenv)
│   └── .env.example                    # Environment variable configuration template
├── PowerBI/
│   ├── Data_Model.pbit                 # Power BI Template file with Star Schema
│   ├── Power_Query_M_Scripts/          # M transformation scripts for dimensions & facts
│   └── DAX_Measures.dax                # Centralized DAX measures definition library
├── Data/                               # Source CSV datasets (1,000-row sample slices)
│   ├── customer.csv
│   ├── product.csv
│   ├── orders.csv
│   └── order_items.csv
└── README.md                           # Master system documentation
```

---

## Database Schema & Data Modeling

The analytical layer transforms relational operational data into an **OLAP Star Schema** with surrogate keys, conformed dimensions, and single-directional 1-to-Many relationships to guarantee high-performance queries in Power BI Import Mode.

### Schema Relationship Topology

1. **`dim_customer` (1) ──< (N) `fact_order_items`**: Active | Single Direction (`dim_customer` filters line items).
2. **`dim_customer` (1) ──< (N) `fact_orders`**: Inactive | Prevents dual-path filter ambiguity; activated in DAX via `TREATAS` or `USERELATIONSHIP`.
3. **`customer_summary` (1) ──< (1) `dim_customer`**: Active | Both Directions (Header snapshot table passing churn flags to dimension queries).
4. **`Calendar` (1) ──< (N) `fact_order_items`**: Active | Single Direction time-intelligence filtering.
5. **`Calendar` (1) ──< (N) `fact_orders`**: Inactive | Single Direction.
6. **`dim_product` (1) ──< (N) `fact_order_items`**: Active | Single Direction (`dim_product` filters line items).
7. **`fact_orders` (1) ──< (N) `fact_order_items`**: Active | Both Directions (Allows line-item selections to filter order header attributes).

### Core Data Tables

- **`gold.fact_orders`**: Order-header fact table (Grain: 1 row per order transaction). Stores gross sales, discounts, tax, shipping, net sales, COGS, profit, delivery status, and delay days.
- **`gold.fact_order_items`**: Line-item fact table (Grain: 1 row per SKU line item). Stores unit prices, line quantities, markdown amounts, and line-item COGS/profit.
- **`gold.dim_customer`**: Customer dimension. Contains demographics, age groups, account segments (Consumer, Premium, Business, VIP), country/city details, and acquisition costs.
- **`gold.dim_product`**: Product dimension. Contains 15 categories, 117 subcategories, 144 brands, 10 suppliers, list prices, COGS, and review ratings.
- **`gold.dim_exchange_rates`**: Dynamic FX reference lookup matrix storing monthly USD conversion factors across seven operating currencies (USD, GBP, EUR, AED, AUD, CAD, INR) spanning 2021–2025.
- **`Calendar`**: DAX-generated date dimension (2021-01-01 to 2025-12-31) providing ISO week, month, quarter, and day-of-week attributes.
- **`Bridge_Steps` & `dim_order_transitions`**: Disconnected DAX data tables driving the CFO P&L Waterfall chart and the CRM Retention Cohort Attrition matrix.

---

## Power Query (M) Transformation Pipelines

Power Query executes sequence-dependent data preparation steps prior to model loading:

1. **Multi-Currency Normalization (`dim_exchange_rates`)**: Generates a 420-row Cartesian grid (60 months × 7 currencies). Evaluates monthly FX multiplier formulas to standardize local transactions into USD ($1 \text{ Local Unit} \times \text{usd\_multiplier} = \text{USD Equivalent}$).
2. **Multi-Tier Statistical Imputation**:
   - **CAC Imputation (`dim_customer`)**: Groups customers by segment and state to calculate mean CAC (`Avg_CAC`). Imputes missing costs via coalesce logic (`[customer_acquisition_cost] ?? [Avg_CAC] ?? 41.57`).
   - **Product Rating Imputation (`dim_product`)**: Groups items by category to compute average ratings (`Avg_Rating`). Imputes missing review scores via coalesce logic (`[product_rating] ?? [Avg_Rating] ?? 3.7`).
3. **Customer Order Sequence Indexing (`fact_orders`)**: Groups transactions by `customer_key`, sorts chronologically by `date_key` and `order_key`, and appends an incremental 1-based index (`order_sequence`) to track customer purchase progression.
4. **Operational & Marketing Categorization**:
   - **Coupon Tiers**: Categorizes discounts into `Zero-Discount`, `SAVE15`, `SAVE25`, and `SAVE35+ Coupon` with integer sort keys.
   - **Delay Status Tiers**: Classifies dispatch delays into `Unfulfilled`, `On-Time / Early`, `1 Day Late`, `2 Days Late`, and `3+ Days Late`.

---

## Python Pipeline Orchestration

The pipeline is fully automated via `Python/pipeline_orchestrator.py`. Running a single command builds and populates the entire data warehouse across all Medallion stages:

```bash
python Python/pipeline_orchestrator.py
```

### Pipeline Execution Flow & Error Protocol

1. **Layer 00 (DWH Initialization)**: Connects to `master` database and executes DDL scripts to create `RetailChurn` database and `staging`, `bronze`, `silver`, and `gold` schemas.
2. **Layer 01 (Staging)**: Creates staging tables and executes `BULK INSERT` stored procedures to load source CSVs into plain-text columns (`NVARCHAR(MAX)`).
3. **Layer 02 (Bronze)**: Executes procedures to snapshot raw data into immutable bronze tables with `bronze_created_at` timestamps.
4. **Layer 03 (Silver)**: Executes T-SQL CTE cleaning procedures inside `TRY...CATCH` blocks to enforce data types, calculate mathematical financial identities, deduplicate records via `ROW_NUMBER()`, and execute `MERGE INTO` upserts.
5. **Layer 04 (Gold)**: Populates surrogate-key dimension and fact tables, generating pre-aggregated analytical SQL views.

Every layer function operates under strict `try/except` exception handlers. If any sub-step fails, execution halts immediately, logs the exact failing layer and T-SQL procedure, and rolls back active database transactions.

---

## Power BI Executive Command Centers

The presentation layer comprises **six widescreen (16:9) executive dashboard pages**, offering zero vertical scrolling, sub-second cross-filtering, and strict 4-color semantic palette encoding (Navy/Blue for volume, Teal/Emerald for profit/retention, Amber for warnings, and Coral Red for defects/churn).

| Page # | Dashboard View | Target Audience | Primary Focus & Strategic Decision Rule | Key Visuals |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **CEO Executive** | Executive Team | Geographic Capital Allocation: Redirects expansion capital to high-margin countries maintaining $\ge 45\%$ profit margins (UK, Germany). | Combo Net Sales vs Margin, Regional Growth Trend, CLV vs CAC Scatter Matrix, Tier Share Stacked Bar, City Profit Table |
| **2** | **COO 1: Returns** | Operations | Supplier Quality Auditing: Issues SCAR notices for vendor-category cells exceeding 8.0% return rate and mitigates 49.2% controllable return causes. | Return Reason Bar, Supplier-Category Heatmap, Subcategory Mismatch vs Defect Bar, Warehouse Delay Rate Column |
| **3** | **COO 2: Bottlenecks** | Operations | Fulfillment Pipeline Recovery: Clears paid unshipped orders sitting >12h in pick queues and raises safety stock reorder points by 25% on top stockout SKUs. | Channel-Payment Cancellation Heatmap, Top 10 Stockout Loss SKUs Bar, Warehouse Backlog Stacked Column, Quarterly Cancellation Line |
| **4** | **CFO 1: Margin Guardrails** | Finance | Promotional Discount Ceilings: Enforces a 30% discount ceiling in checkout engine and deactivates deep coupon tiers (SAVE35+) to protect 30% profit floor. | Gross-to-Net P&L Waterfall Bridge, Coupon Tier Margin Bar, Campaign Profit vs Discount Column, Segment Discount Rate Bar |
| **5** | **CFO 2: Unit Economics** | Finance | Capital Reallocation: Reallocates 25% of ad spend from low-payback channels to top acquisition streams (Referral, Organic, Email >220x CLV/CAC). | CLV/CAC Payback by Channel Bar, Cumulative CLV by Purchase Stage Area, First-Order Profit vs CAC Column, Currency Cost Structure Column |
| **6** | **Customer Churn** | CRM / Retention | At-Risk Equity Protection: Rings-fences 65% of retention budget for VIP/Premium accounts; dispatches zero-discount loyalty point nudges preserving ~51% net margin. | Cohort Attrition Loss Column, Segment Equity Share Donut, Delay SLA Churn Spline, Win-Back Offer Margin Bar, Prioritized CRM Outreach Queue |

---

## DAX Measure Engine & Key Calculations

The DAX measure library incorporates explicit measures with strict divide-by-zero protection (`DIVIDE(num, den, 0)`).

### Core Financial & Operational Measures

```dax
-- Total Net Sales
Total Net Sales = SUM(fact_order_items[net_sales])

-- Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Net Sales], 0)

-- Segment Volume Share % (Overrides Segment Filters for Ratio Evaluation)
Segment Volume Share % = 
DIVIDE(
    [Total Orders], 
    CALCULATE([Total Orders], REMOVEFILTERS(dim_customer[customer_segment])), 
    0
)

-- Controllable Operational Failure Share %
Controllable Operational Failure Share % = 
CALCULATE(
    [Share of Total Returns %], 
    fact_orders[return_reason] IN {"Wrong Product", "Late Delivery", "Damaged Product", "Defective Product"}
)

-- CLV to CAC Payback Multiple (Virtual Relationship via TREATAS)
CLV to CAC Payback Multiple = 
VAR Cust = VALUES(fact_orders[customer_key])
VAR CLV  = CALCULATE(AVERAGE(dim_customer[Customer_Lifetime_Value]), TREATAS(Cust, dim_customer[customer_key]))
VAR CAC  = CALCULATE(AVERAGE(dim_customer[customer_acquisition_cost]), TREATAS(Cust, dim_customer[customer_key]))
RETURN DIVIDE(CLV, CAC, 0)

-- Stockout SKU Ranking
Stockout SKU Rank = RANKX(ALL(dim_product[product_name]), [Cancelled Net Sales], , DESC)

-- Top 10 Stockout Unfulfilled Revenue Loss
Top 10 Stockout Unfulfilled Sales = IF([Stockout SKU Rank] <= 10, [Cancelled Net Sales], BLANK())

-- Cohort Attrition Loss Rate %
Cohort Attrition Loss Rate % = 
VAR CurrentSeq = SELECTEDVALUE(dim_order_transitions[Start_Sequence])
VAR CustomersAtCurrentSeq = CALCULATE(DISTINCTCOUNT(fact_orders[customer_key]), REMOVEFILTERS(fact_orders), fact_orders[order_sequence] >= CurrentSeq)
VAR CustomersAtNextSeq    = CALCULATE(DISTINCTCOUNT(fact_orders[customer_key]), REMOVEFILTERS(fact_orders), fact_orders[order_sequence] >= CurrentSeq + 1)
RETURN IF(ISBLANK(CurrentSeq), BLANK(), DIVIDE(CustomersAtCurrentSeq - CustomersAtNextSeq, CustomersAtCurrentSeq, 0))
```

---

## Installation & Getting Started

### Prerequisites

- **Database Server**: Microsoft SQL Server 2019+ or Azure SQL Database (ODBC Driver 18 for SQL Server installed).
- **Python Environment**: Python 3.12+.
- **Business Intelligence**: Microsoft Power BI Desktop (May 2023 release or newer).

### Setup Instructions

1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd Retail-Analytics-Data-Warehouse
   ```

2. **Configure Python Environment & Dependencies**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r Python/requirements.txt
   ```

3. **Configure Environment Variables**:
   Copy `.env.example` to `.env` and fill in your SQL Server instance details:
   ```env
   DB_DRIVER="ODBC Driver 18 for SQL Server"
   DB_SERVER="localhost\\SQLEXPRESS"
   DB_NAME="RetailChurn"
   DB_TRUSTED_CONNECTION="yes"
   DATA_DIR="Data"
   LOG_LEVEL="INFO"
   ```

4. **Execute Automated Orchestration Pipeline**:
   Run the orchestration script to execute end-to-end database creation, staging loads, bronze migration, silver cleaning, and gold star schema generation:
   ```bash
   python Python/pipeline_orchestrator.py
   ```

5. **Open Power BI Dashboard**:
   - Open `PowerBI/Data_Model.pbit` in Power BI Desktop.
   - Enter your SQL Server parameters (`localhost\SQLEXPRESS` and `RetailChurn`).
   - Allow Import Mode to load pre-aggregated Gold views and refresh the data model.

---

## Performance SLAs & Verification Matrix

The architecture underwent rigorous validation against defined performance benchmarks:

| Metric / Dimension | Targeted SLA / Benchmark | Achieved Verification Result | Status |
| :--- | :--- | :--- | :---: |
| **Pipeline Execution Speed** | $< 5$ minutes for 100MB dataset | Executed full build in $< 3.5$ minutes | Verified |
| **Pipeline Success Rate** | $\ge 99.0\%$ execution success rate | Zero unhandled T-SQL or Python errors | Verified |
| **Data Cleansing Pass Rate** | $\ge 98.0\%$ source row retention | 99.4% row pass rate from Bronze to Silver | Verified |
| **UI Rendering Latency** | $< 150\text{ ms}$ slicer re-render | Average visual response time $< 110\text{ ms}$ | Verified |
| **Power BI Refresh SLA** | $< 2$ minutes Import Mode refresh | Full dataset refresh completed in $< 45\text{ seconds}$ | Verified |
| **Data Reconciliation** | 100% match (\$0 variance) | Dashboard metrics match raw SQL queries exactly | Verified |

---

## Engineering Team & Roles

This project was developed by a 5-member data engineering and business intelligence team under the **Digital Egypt Pioneers Initiative (DEPI)**:

- **Mostafa Mahmoud Abdelhamid**: GitHub Repository Architecture, Staging Layer DDL & Bulk Loader procedures, Source CSV Data Management.
- **Noureldien Mohamed Mahmoud**: Bronze & Silver Layer Data Engineering, T-SQL Cleaning Logic, Incremental MERGE Procedures, Gold Star Schema Design.
- **Momen Shreif Mohamed**: Gold Layer OLAP Modeling, Executive SQL Views, Power BI Import Mode Architecture, Centralized DAX Measure Library.
- **Ali Mohamed Ahmed**: Python Pipeline Orchestration Engine (`pipeline_orchestrator.py`), Database Connectors, Exception Handling & Transaction Rollbacks.
- **Mohamed Gehad Mohamed**: Lead BI Developer & Dashboard UI/UX Designer, Role-Based Command Centers, Executive Prototyping & Visual Data Reconciliation.

---

## License & Acknowledgments

This project is released under the MIT License. Built as part of the **Digital Egypt Pioneers Initiative (DEPI)** - Professional Data Analysis Track.
