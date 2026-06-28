# Enterprise Retail Data Warehouse

A production-grade, enterprise-level Data Warehouse modeled after the data platforms of companies like Amazon, Flipkart, and Walmart. Built from the ground up as a portfolio project — covering schema design, ETL/ELT pipelines, analytics, and cloud deployment.

---

## Project Vision

This project simulates the full data platform of a large-scale retail enterprise. Every architectural decision mirrors real-world practice — proper grain definitions, conformed dimensions, Slowly Changing Dimensions, Medallion Architecture, and a Galaxy Schema tying everything together.

This is not a tutorial follow-along. Every design decision was made independently, defended with reasoning, and documented in the [`dev_journal.md`](./dev_journal.md).

---

## Architecture Overview

**Medallion Architecture**
- **Bronze** — Raw ingested data (as-is from source systems)
- **Silver** — Cleaned, validated, standardized data
- **Gold** — Star Schema Data Warehouse (this is where all schema design lives)

**Schema Pattern** — Star Schema (optimized for query performance and analytical simplicity)

**Final Shape** — Galaxy Schema (multiple Star Schemas sharing conformed dimensions)

---

## Repo Structure

```
Enterprise_Retail_DataWarehouse/
│
├── README.md                        # You are here — clean project reference
├── dev_journal.md                   # Full development journal — decisions, struggles, reasoning
├── SETUP.md                         # Tools, requirements, setup instructions
│
├── Schema_Design/                   # All Star Schema ERDs
│   ├── SCHEMA_INDEX.md              # Guide to all 13 schema folders
│   ├── main_schema_GALAXY/          # Complete Galaxy Schema (all stars connected)
│   │
│   ├── 01_Order_Management/         # schema.mmd, schema.svg, schema.png, schema.pdf, TABLES.md
│   ├── 02_Inventory_Management/     # schema.mmd, schema.svg, schema.png, schema.pdf, TABLES.md
│   ├── 03_Procurement/
│   ├── 04_Warehouse_Operations/
│   ├── 05_Logistics/
│   ├── 06_Payments/
│   ├── 07_Returns/
│   ├── 08_Finance/
│   ├── 09_Marketing/
│   ├── 10_Customer_Support/
│   ├── 11_Seller_Management/
│   ├── 12_Customer_Management/
│   └── 13_Product_Catalog/
│
├── SQL_Scripts/                     # DDL, DML, stored procedures, analytical queries
├── Python_Scripts/                  # ETL/ELT pipelines, PySpark jobs, data quality checks
├── BI_Layer/                        # Power BI files, DAX measures, dashboard assets
└── Cloud_Config/                    # Cloud deployment configs, IaC, orchestration setup
```

Each completed schema folder contains:
- `BusinessProcess.mmd` — Mermaid ERD source code (editable)
- `BusinessProcess.svg` — Rendered SVG diagram
- `BusinessProcess.png` — Rendered PNG diagram
- `BusinessProcess.pdf` — PDF export
- `TABLES.md` — Description of every table, its grain, and key design decisions

---

## Business Processes Covered (13 Total)

| # | Business Process | Status |
|---|-----------------|--------|
| 01 | Order Management | ✅ Complete |
| 02 | Inventory Management | ✅ Complete |
| 03 | Procurement | 🔲 In Progress |
| 04 | Warehouse Operations | 🔲 Planned |
| 05 | Logistics | 🔲 Planned |
| 06 | Payments | 🔲 Planned |
| 07 | Returns | 🔲 Planned |
| 08 | Finance | 🔲 Planned |
| 09 | Marketing | 🔲 Planned |
| 10 | Customer Support | 🔲 Planned |
| 11 | Seller Management | 🔲 Planned |
| 12 | Customer Management | 🔲 Planned |
| 13 | Product Catalog | 🔲 Planned |

---

## Project Phases

| Phase | Description | Status |
|-------|-------------|--------|
| 1 | Data Warehouse Schema Design | 🟡 In Progress |
| 2 | ETL/ELT Pipelines (PySpark) | 🔲 Planned |
| 3 | BI & Reporting Layer (Power BI) | 🔲 Planned |
| 4 | REST API Integration | 🔲 Planned |
| 5 | Cloud Deployment | 🔲 Planned |

---

## Conformed Dimensions

Dimensions shared across multiple Star Schemas (the backbone of the Galaxy):

| Dimension | Used In |
|-----------|---------|
| `dim_date` | Order Management, Inventory Management, and all future schemas |
| `dim_product` | Order Management, Inventory Management, and more |
| `dim_warehouse` | Order Management, Inventory Management, and more |
| `dim_seller` | Order Management, Inventory Management, and more |
| `dim_customer` | Order Management, and more |
| `dim_address` | Order Management, and more |

---

## Tools & Technologies

| Category | Tool |
|----------|------|
| Database | SQL Server Express |
| IDE | VS Code, SSMS |
| Diagramming | Mermaid (ERDs) |
| Version Control | Git / GitHub |
| Pipeline (Planned) | PySpark |
| Reporting (Planned) | Power BI |
| Cloud (Planned) | TBD |

---

## Author

**Saqueeb**
GitHub: [@saqueeb3](https://github.com/saqueeb3)

> *"Every design decision in this project was made independently, reasoned through, and documented. This is not a copy-paste project — it's a thinking project."*
