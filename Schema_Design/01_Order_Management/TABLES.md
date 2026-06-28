# Order Management — Table Descriptions

**Business Process:** Order Management
**Schema Type:** Star Schema
**Number of Fact Tables:** 3
**Number of Dimensions:** 8 (including 4 conformed)

---

## Fact Tables

### `fact_order_header`
**Grain:** One row per order

The top-level summary of each order. Contains financial aggregates (subtotal, total discount, tax, shipping, grand total) and order-level attributes like payment method and payment status.

| Column | Type | Description |
|--------|------|-------------|
| `order_id` | INT PK | Surrogate key for the order |
| `customer_key` | INT FK | Link to dim_customer |
| `address_key` | INT FK | Delivery address used for this order |
| `date_key` | INT FK | Date the order was placed |
| `total_items` | INT | Total number of items in the order |
| `subtotal` | DECIMAL | Sum of all line amounts before tax/shipping |
| `total_discount` | DECIMAL | Total discount applied across all lines |
| `total_tax` | DECIMAL | Total tax applied across all lines |
| `shipping_cost` | DECIMAL | Total shipping cost for the order |
| `grand_total` | DECIMAL | Final amount charged to the customer |
| `payment_method` | VARCHAR | e.g., Credit Card, UPI, COD |
| `payment_status` | VARCHAR | e.g., Paid, Pending, Failed |

**Design decision:** `payment_method` and `payment_status` stored as VARCHAR (not FK to a dim table) — low cardinality, rarely changing, not worth a separate dimension at this stage.

---

### `fact_order_line`
**Grain:** One row per product per order

Line-level detail of each order. Captures product, seller, warehouse, promotion, and all line-level financials.

| Column | Type | Description |
|--------|------|-------------|
| `order_line_key` | INT PK | Surrogate key for the order line |
| `order_id` | INT FK | Link to fact_order_header |
| `product_key` | INT FK | Link to dim_product |
| `seller_key` | INT FK | Link to dim_seller |
| `warehouse_key` | INT FK | Fulfilling warehouse |
| `promotion_key` | INT FK | Promotion applied to this line (if any) |
| `quantity` | INT | Units ordered |
| `unit_price` | DECIMAL | Price per unit |
| `discount_amount` | DECIMAL | Discount on this line |
| `tax_amount` | DECIMAL | Tax on this line |
| `shipping_charge` | DECIMAL | Shipping charge for this seller/line |
| `total_amount` | DECIMAL | Net amount for this line |

**Design decision:** `date_key` and `customer_key` intentionally excluded — accessible via join to `fact_order_header`. Avoids redundancy and potential inconsistency.

---

### `fact_order_status_history`
**Grain:** One row per status change event per order

Tracks every status transition an order goes through — from Placed to Delivered (or Returned/Cancelled). Enables operational analytics like fulfillment time analysis.

| Column | Type | Description |
|--------|------|-------------|
| `status_history_key` | INT PK | Surrogate key |
| `order_id` | INT FK | Link to fact_order_header |
| `customer_key` | INT FK | Denormalized for query convenience |
| `date_key` | INT FK | Date of the status event |
| `status_key` | INT FK | Link to dim_order_status |
| `warehouse_key` | INT FK | Warehouse where the event occurred |
| `event_timestamp` | TIMESTAMP | Exact time of the status change |
| `remarks` | VARCHAR | Optional notes about the status change |

---

## Dimension Tables

### `dim_customer` *(Conformed)*
Customer master data. Shared across multiple schemas.

### `dim_product` *(Conformed)*
Product master data. Shared across multiple schemas.

### `dim_date` *(Conformed)*
Full calendar dimension — day, month, quarter, year, week number, weekend/holiday flags. Used in every schema.

### `dim_address`
Normalized address table. Customers can have multiple addresses (home, work, etc.). Linked to `dim_customer` via `customer_key`.

**Design decision:** Address is a separate table, not embedded in `dim_customer`. A customer can have many addresses — embedding would collapse this.

### `dim_seller` *(Conformed)*
Seller master data. Shared across multiple schemas.

### `dim_warehouse` *(Conformed)*
Warehouse master data. Shared across multiple schemas.

### `dim_promotion`
Promotion details including type, discount percentage, and validity period.

### `dim_order_status`
Lookup table for order status values (Placed, Confirmed, Packed, Shipped, Delivered, Returned, Cancelled) with descriptions.
