# Data Dictionary

**Project:** RetailFlow | **Author:** Madhushika Ireshamali | **Status:** Draft (simulated)

Logical schema proposal; PK = primary key, FK = foreign key, UQ = unique. Monetary values use decimal, not floating point. All quantities are integers. IDs are proposed surrogate integers except the supplier-product composite key.

| Entity | Field | Proposed type | Constraint |
|---|---|---|---|
| Role | role_id | INTEGER | PK |
| Role | name | VARCHAR(255) | UQ |
| User | user_id | INTEGER | PK |
| User | role_id | INTEGER | FK |
| User | username | VARCHAR(255) | UQ |
| User | password_hash | VARCHAR(255) | Required |
| User | active | BOOLEAN | Required |
| Product | product_id | INTEGER | PK |
| Product | sku | VARCHAR(255) | UQ |
| Product | name | VARCHAR(255) | Required |
| Product | stock_qty | INTEGER | Required |
| Product | reorder_level | INTEGER | Required |
| Product | unit_price | DECIMAL(12,2) | Required |
| Supplier | supplier_id | INTEGER | PK |
| Supplier | name | VARCHAR(255) | Required |
| Supplier | contact | VARCHAR(255) | Required |
| SupplierProduct | supplier_id | INTEGER | PK/FK |
| SupplierProduct | product_id | INTEGER | PK/FK |
| Sale | sale_id | INTEGER | PK |
| Sale | user_id | INTEGER | FK |
| Sale | created_at | TIMESTAMP | Required |
| Sale | total | DECIMAL(12,2) | Required |
| SaleLine | sale_line_id | INTEGER | PK |
| SaleLine | sale_id | INTEGER | FK |
| SaleLine | product_id | INTEGER | FK |
| SaleLine | quantity | INTEGER | Required |
| SaleLine | unit_price | DECIMAL(12,2) | Required |
| PurchaseOrder | po_id | INTEGER | PK |
| PurchaseOrder | supplier_id | INTEGER | FK |
| PurchaseOrder | created_by | VARCHAR(255) | FK |
| PurchaseOrder | status | VARCHAR(255) | Required |
| PurchaseOrder | delivery_date | DATE | Required |
| POLine | po_line_id | INTEGER | PK |
| POLine | po_id | INTEGER | FK |
| POLine | product_id | INTEGER | FK |
| POLine | quantity | INTEGER | Required |
| POStatusHistory | history_id | INTEGER | PK |
| POStatusHistory | po_id | INTEGER | FK |
| POStatusHistory | user_id | INTEGER | FK |
| POStatusHistory | status | VARCHAR(255) | Required |
| POStatusHistory | changed_at | TIMESTAMP | Required |
| Receipt | receipt_id | INTEGER | PK |
| Receipt | po_id | INTEGER | FK |
| Receipt | user_id | INTEGER | FK |
| Receipt | received_at | TIMESTAMP | Required |
| ReceiptLine | receipt_line_id | INTEGER | PK |
| ReceiptLine | receipt_id | INTEGER | FK |
| ReceiptLine | po_line_id | INTEGER | FK |
| ReceiptLine | quantity | INTEGER | Required |
| StockMovement | movement_id | INTEGER | PK |
| StockMovement | product_id | INTEGER | FK |
| StockMovement | user_id | INTEGER | FK |
| StockMovement | sale_line_id | INTEGER | FK nullable |
| StockMovement | receipt_line_id | INTEGER | FK nullable |
| StockMovement | direction | VARCHAR(255) | Required |
| StockMovement | quantity | INTEGER | Required |
| StockMovement | before_qty | INTEGER | Required |
| StockMovement | after_qty | INTEGER | Required |
| StockMovement | reason | VARCHAR(255) | Required |
| StockMovement | created_at | TIMESTAMP | Required |
| AuditLog | audit_id | INTEGER | PK |
| AuditLog | user_id | INTEGER | FK |
| AuditLog | action | VARCHAR(255) | Required |
| AuditLog | reference | VARCHAR(255) | Required |
| AuditLog | created_at | TIMESTAMP | Required |

## Integrity rules
- Stock cannot be negative; quantities must be positive.
- Sale and receipt stock movements are atomic and deduplicated by source line.
- Receipt lines must refer to the same order as the receipt; cumulative accepted quantity cannot exceed ordered quantity.
- Approval history records authorized actor and timestamp.
- Adjustment reason required; movement source references are nullable for manual movements.
- Role-to-permission mapping and approval thresholds remain design decisions requiring refinement.

