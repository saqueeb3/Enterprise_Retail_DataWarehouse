# Dev Journal — Enterprise Retail Data Warehouse

> This is the honest, unfiltered story of building this project. Every decision, every struggle, every "why not", every moment of doubt and clarity — documented as it happened. This is not a polished writeup. This is the real process.

---

## Entry 1 — 27 June 2026 — The Beginning

**What happened today:**
Decided to build a full enterprise-grade Data Warehouse from scratch as a portfolio project.

The goal wasn't to follow a tutorial. The goal was to simulate what a real data engineer does at a company like Amazon, Flipkart, or Walmart — design the entire data platform, make real architectural decisions, and document the reasoning behind every single one.

**The vision:**
A multi-phase mega-project covering:
- Phase 1: Data Warehouse schema design (Star Schemas → Galaxy Schema)
- Phase 2: ETL/ELT pipelines with PySpark
- Phase 3: BI & Reporting with Power BI
- Phase 4: REST API integration
- Phase 5: Cloud deployment

The scope is intentionally ambitious. The point is to have something that looks and feels like real enterprise work — not a classroom exercise.

**First decision — Where to start?**
Decided to start with schema design before touching any code. You can't build pipelines if you don't know what you're loading into. You can't build dashboards if you don't know what facts and dimensions exist.

Schema design first. Everything else follows.

**First framework decision — Star Schema, not Snowflake:**
Early on I had to decide between Star Schema and Snowflake Schema for the Gold layer. Snowflake normalizes dimensions further (e.g., a `dim_product_category` table separate from `dim_product`). Star Schema keeps dimensions wide and denormalized.

Chose Star Schema. Reason: query performance and simplicity at this stage. Joins are expensive. Analysts shouldn't need 6 joins to answer a simple question. Denormalization is a conscious trade-off — more storage, faster queries, simpler logic. Worth it for a DW.

**Architecture decision — Medallion:**
Bronze → Silver → Gold. Raw data lands in Bronze as-is. Silver cleans and standardizes it. Gold is the Star Schema layer where business users and dashboards live.

Star Schemas live in Gold. That was clear from day one.

---

## Entry 2 — 28 June 2026 — First Two Star Schemas

### Order Management Schema

**Starting point — what is the grain?**
The hardest question in any fact table design is the grain. Get it wrong and everything downstream is wrong.

For orders, the obvious starting point is "one row per order." But is that enough?

Realized quickly that "one row per order" hides too much detail. An order can have 10 products from 5 sellers. If I collapse all of that into one row, I lose the ability to analyze product-level or seller-level performance within orders.

**Decision: Split into two fact tables**

- `fact_order_header` — grain: one row per order. Holds financial aggregates (subtotal, grand total, discount, tax, shipping), payment method, payment status. This is the "summary" of the order.
- `fact_order_line` — grain: one row per product per order. Line-level detail — quantity, unit price, discount per line, tax per line, shipping per seller.

Why two tables and not one? Because mixing header-level and line-level data in one table violates grain. If I put `grand_total` (header-level) alongside `unit_price` (line-level), I'd be double-counting and creating ambiguity. Separate grains = separate fact tables.

**Decision: `order_line_key` as surrogate PK for `fact_order_line`**
The natural key for a line would be `(order_id, product_key)`. But surrogate keys are a DW best practice — they're stable, they don't depend on business logic, and they're faster to join. Used `order_line_key` as an integer surrogate PK.

**Decision: Exclude `date_key` and `customer_key` from `fact_order_line`**
These are accessible via a join to `fact_order_header`. Repeating them on every line row would be redundant and could create inconsistency. If the order date changes on the header (data correction), you'd have to update every line row too. Better to join.

This is a deliberate trade-off: slightly more complex queries in exchange for data integrity and reduced redundancy.

**Decision: `payment_method` and `payment_status` as VARCHAR on the header, not foreign keys**
Payment method (Credit Card, UPI, COD, etc.) and payment status (Paid, Pending, Failed) are low-cardinality, rarely-changing values. Creating separate dimension tables for them would be over-engineering. VARCHAR columns directly on the fact table are clean and sufficient at this stage.

Could I create a `dim_payment_method` table? Yes. Is it worth the complexity? Not yet.

**Third fact table — `fact_order_status_history`**
Orders go through status changes: Placed → Confirmed → Packed → Shipped → Delivered (or Returned, or Cancelled). Each status change is an event. Events deserve their own fact table.

Grain: one row per status change event per order.

References `dim_order_status` — a simple lookup dimension with status name and description.

This table answers questions like: "How long does it typically take from Placed to Shipped?" — a real operational question that can't be answered from the header alone.

**Dimension decisions:**
- `dim_address` as a separate table — customers have multiple addresses (home, work, etc.). Embedding address fields in `dim_customer` would collapse this into one address per customer. Wrong. Separate table, FK back to customer.
- `dim_promotion` — promotions have their own lifecycle (start date, end date, discount type). Belongs in its own dimension.
- `dim_order_status` — simple lookup, justified by the status history fact table.

**Conformed dimensions identified:** `dim_date`, `dim_product`, `dim_warehouse`, `dim_seller` — these will be reused across future schemas.

---

### Inventory Management Schema

**Starting point — what does "inventory" actually mean?**
Inventory is not a single thing. It's two different analytical questions:

1. "What happened to inventory?" — movements, adjustments, receipts, shipments out
2. "What is the current state of inventory?" — stock levels at any point in time

These are fundamentally different grains. Combining them would be a mess.

**Decision: Two fact tables**

- `fact_inventory_transaction` — grain: one row per inventory movement event. Captures every time stock moves — inbound, outbound, adjustment, damage write-off, etc.
- `fact_inventory_snapshot` — grain: one row per product-warehouse combination per day. A daily "photograph" of stock levels — opening stock, closing stock, available, reserved, damaged, in-transit.

The snapshot is pre-aggregated. Could I calculate closing stock from transactions? Technically yes. But that query would be horrifically slow at scale — scanning every transaction ever recorded. The snapshot table trades storage for query performance. Correct trade-off for a DW.

**Decision: `dim_product_warehouse` as a proper SCD dimension**
Initially questioned whether this table was necessary. Could have just used `product_key` and `warehouse_key` separately on the fact tables.

But that would lose critical information: where exactly in the warehouse is this product stored? Bin location, aisle, rack, shelf, storage zone, reorder level — these are attributes of the *product-warehouse relationship*, not of the product alone or the warehouse alone.

And these attributes change over time. A product gets moved to a different bin. Its reorder level gets updated. That's exactly what Slowly Changing Dimensions (SCD) are for.

Kept `dim_product_warehouse`. Defended the decision. It belongs.

**Decision: `transaction_reference` as VARCHAR, not a FK**
Inventory transactions come from multiple source systems — purchase orders, sales orders, returns, manual adjustments. Each source system has its own reference ID format. If I used a foreign key, I'd need a nullable FK for each source system type — messy and fragile.

`transaction_reference` as VARCHAR handles all source systems cleanly. The trade-off is losing referential integrity enforcement at the DB level. Acceptable for a multi-source DW where the source system IDs are for traceability, not joins.

**New dimension: `dim_inventory_transaction_type`**
Needed a clean way to categorize transaction types (Receipt, Shipment, Adjustment, Damage, etc.) along with their inventory effect (positive/negative) and whether they have financial impact.

This dimension makes it easy to filter, group, and analyze transaction types without hardcoding strings in queries.

**Conformed dimensions reused:** `dim_date`, `dim_product`, `dim_warehouse`, `dim_seller` — confirmed as truly conformed across schemas.

---

*Next entry: Procurement schema design*

---

> **A note on this journal:**
> Every entry reflects what was actually decided and why. Nothing is retroactively cleaned up to look smarter. The struggles are real. The reasoning is honest. That's the point.
