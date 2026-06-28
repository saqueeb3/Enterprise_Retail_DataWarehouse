# Inventory Management — Table Descriptions

**Business Process:** Inventory Management
**Schema Type:** Star Schema
**Number of Fact Tables:** 2
**Number of Dimensions:** 6 (including 4 conformed)

---

## Fact Tables

### `fact_inventory_transaction`
**Grain:** One row per inventory movement event

Captures every time stock moves — inbound receipts, outbound shipments, adjustments, damage write-offs, returns to stock, etc. This is the event log of inventory.

| Column | Type | Description |
|--------|------|-------------|
| `inventory_transaction_key` | INT PK | Surrogate key |
| `date_key` | INT FK | Date of the transaction |
| `product_warehouse_key` | INT FK | Link to dim_product_warehouse |
| `seller_key` | INT FK | Seller associated with this movement |
| `transaction_type_key` | INT FK | Link to dim_inventory_transaction_type |
| `quantity_change` | INT | Units moved (positive = in, negative = out) |
| `unit_cost` | DECIMAL | Cost per unit at time of transaction |
| `total_cost` | DECIMAL | Total cost of this movement |
| `transaction_reference` | STRING | Reference ID from the source system (PO number, order ID, etc.) |
| `remarks` | STRING | Optional notes |

**Design decision:** `transaction_reference` is VARCHAR, not a FK. Transactions originate from multiple source systems (purchase orders, sales orders, returns, manual adjustments) each with different ID formats. A nullable FK per source type would be messy. VARCHAR handles all cleanly.

---

### `fact_inventory_snapshot`
**Grain:** One row per product-warehouse combination per day

A daily "photograph" of stock levels. Pre-aggregated for query performance — calculating closing stock from transactions at scale would require scanning the entire transaction history.

| Column | Type | Description |
|--------|------|-------------|
| `inventory_snapshot_key` | INT PK | Surrogate key |
| `date_key` | INT FK | Snapshot date |
| `product_warehouse_key` | INT FK | Link to dim_product_warehouse |
| `seller_key` | INT FK | Seller associated with this stock |
| `opening_stock` | INT | Stock at start of day |
| `closing_stock` | INT | Stock at end of day |
| `available_stock` | INT | Stock available for new orders |
| `reserved_stock` | INT | Stock reserved for pending orders |
| `damaged_stock` | INT | Units marked as damaged |
| `in_transit_stock` | INT | Units currently in transit |

**Design decision:** Snapshot and transaction are separate fact tables with different grains. Combining them would violate grain integrity and make both types of analysis harder.

---

## Dimension Tables

### `dim_date` *(Conformed)*
Calendar dimension. Shared across all schemas.

### `dim_product` *(Conformed)*
Product master data. Shared across all schemas.

### `dim_warehouse` *(Conformed)*
Warehouse master data. Shared across all schemas.

### `dim_seller` *(Conformed)*
Seller master data. Shared across all schemas.

### `dim_inventory_transaction_type`
Classifies inventory transaction types with their effect and financial impact.

| Column | Type | Description |
|--------|------|-------------|
| `transaction_type_key` | INT PK | Surrogate key |
| `transaction_type` | STRING | e.g., Receipt, Shipment, Adjustment |
| `transaction_category` | STRING | Grouping category |
| `inventory_effect` | STRING | Positive / Negative / Neutral |
| `financial_impact` | BOOLEAN | Whether this transaction affects financials |
| `description` | STRING | Full description of the transaction type |

### `dim_product_warehouse` *(SCD)*
Tracks the relationship between a product and a warehouse, including physical location details and storage parameters. This is a Slowly Changing Dimension — attributes like bin location, reorder level, and storage zone change over time and those changes need to be tracked.

| Column | Type | Description |
|--------|------|-------------|
| `product_warehouse_key` | INT PK | Surrogate key |
| `product_key` | INT FK | Link to dim_product |
| `warehouse_key` | INT FK | Link to dim_warehouse |
| `bin_location` | STRING | Specific bin identifier |
| `aisle` | STRING | Aisle in the warehouse |
| `rack` | STRING | Rack within the aisle |
| `shelf` | STRING | Shelf on the rack |
| `storage_zone` | STRING | e.g., Cold, Ambient, Hazardous |
| `storage_type` | STRING | e.g., Bulk, Pick face |
| `max_storage_capacity` | INT | Maximum units this location can hold |
| `default_reorder_level` | INT | Threshold to trigger reorder |
| `preferred_pick_sequence` | INT | Pick order for efficiency |
| `is_active` | BOOLEAN | Whether this product-warehouse slot is active |

**Design decision:** `dim_product_warehouse` is a proper SCD, not just a bridge table. The attributes it holds (bin location, reorder level, storage zone) are dimensional attributes that change over time. SCD is the correct pattern here.
