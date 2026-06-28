# Schema Design — Index

This folder contains the Star Schema ERDs for all 13 business processes in the Enterprise Retail Data Warehouse.

Each business process has its own folder containing:
- `schema.mmd` — Mermaid ERD source code (editable)
- `schema.svg` — Rendered SVG diagram
- `schema.png` — Rendered PNG diagram
- `TABLES.md` — Description of every table, its grain, and its purpose

The `main_schema_GALAXY/` folder contains the complete Galaxy Schema — all 13 Star Schemas connected through their conformed dimensions.

---

## Folder Index

| Folder | Business Process | Status |
|--------|-----------------|--------|
| `01_Order_Management/` | Order Management | ✅ Complete |
| `02_Inventory_Management/` | Inventory Management | ✅ Complete |
| `03_Procurement/` | Procurement | 🔲 Planned |
| `04_Warehouse_Operations/` | Warehouse Operations | 🔲 Planned |
| `05_Logistics/` | Logistics | 🔲 Planned |
| `06_Payments/` | Payments | 🔲 Planned |
| `07_Returns/` | Returns | 🔲 Planned |
| `08_Finance/` | Finance | 🔲 Planned |
| `09_Marketing/` | Marketing | 🔲 Planned |
| `10_Customer_Support/` | Customer Support | 🔲 Planned |
| `11_Seller_Management/` | Seller Management | 🔲 Planned |
| `12_Customer_Management/` | Customer Management | 🔲 Planned |
| `13_Product_Catalog/` | Product Catalog | 🔲 Planned |
| `main_schema_GALAXY/` | Full Galaxy Schema | 🔲 In Progress |

---

## Conformed Dimensions

These dimensions are shared across multiple Star Schemas and form the backbone of the Galaxy:

| Dimension | Description |
|-----------|-------------|
| `dim_date` | Calendar dimension — used in every schema |
| `dim_product` | Product master — used in Order, Inventory, and more |
| `dim_warehouse` | Warehouse master — used in Order, Inventory, and more |
| `dim_seller` | Seller master — used in Order, Inventory, and more |
| `dim_customer` | Customer master — used in Order and more |
| `dim_address` | Address table — normalized, supports multiple addresses per customer |
