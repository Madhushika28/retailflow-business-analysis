# Functional Requirements Specification

**Project:** RetailFlow | **Organization:** RetailMart (fictional)  
**Document ID:** RF-FRS-001 | **Version:** 1.0 | **Status:** Draft  
**Prepared by:** Madhushika Ireshamali | **Role:** Business Analyst

## Functional requirements and acceptance criteria
| ID | Module | The system shall | Source | Acceptance criterion |
| --- | --- | --- | --- | --- |
| PFR-001 | Inventory | Maintain product records | SR-015 | Authorized user saves a unique SKU; duplicate SKU is rejected. |
| PFR-002 | Inventory | Display current stock quantities | SR-011, SR-015 | Display recorded quantity for selected SKU after committed movements. |
| PFR-003 | Inventory | Record stock movements | SR-011, SR-015 | Record positive quantity, direction, actor and timestamp; reject negative resulting stock. |
| PFR-004 | Inventory | Generate low-stock alerts | SR-013 | Show alert when quantity is at or below reorder level. |
| PFR-005 | Inventory | Record inventory adjustments with reasons | SR-010, SR-014 | Require reason and authorized actor; record before/after quantity. |
| PFR-006 | Inventory | Display stock movement history | SR-015 | Filter movements by SKU and date; show actor and quantity. |
| PFR-007 | Sales | Record sales transactions | SR-016, SR-019 | Save sale with product, quantity, price and date; reject insufficient stock. |
| PFR-008 | Sales | Calculate transaction totals | SR-019 | Total equals sum of quantity multiplied by unit price. |
| PFR-009 | Sales | Deduct stock on completed sales | SR-018 | Completed sale deducts quantity exactly once; failed sale leaves stock unchanged. |
| PFR-010 | Sales | Search products | SR-020 | Search by SKU or name; show matching products. |
| PFR-011 | Sales | Display sales history | SR-019, SR-027 | Retrieve saved transactions by date and reference. |
| PFR-012 | Suppliers | Maintain supplier profiles | SR-021 | Save supplier name and contact details with unique ID. |
| PFR-013 | Suppliers | Associate suppliers with products | SR-021, SR-036 | Link existing supplier and product; reject duplicate link. |
| PFR-014 | Suppliers | Display supplier purchase history | SR-021, SR-027 | Show orders linked to selected supplier. |
| PFR-015 | Procurement | Create and submit purchase orders | SR-022 | Save draft and submit with supplier and positive line quantities. |
| PFR-016 | Procurement | Approve or reject purchase orders | SR-009, SR-023 | Authorized approver records approval or rejection; unauthorized attempt denied. |
| PFR-017 | Procurement | Track purchase order status | SR-025 | Show current status and valid transition history. |
| PFR-018 | Procurement | Generate standardized approved orders | SR-036, SR-037 | Only approved orders can be issued; output includes reference, items, quantities and delivery date. |
| PFR-019 | Procurement | Verify goods receipts against issued orders | SR-024 | Reject receipt against unissued order or quantity exceeding outstanding balance. |
| PFR-020 | Procurement | Update stock after verified receipt | SR-011, SR-024 | Accepted receipt increments stock once; partial receipt leaves outstanding quantity. |
| PFR-021 | Reporting | Generate daily and monthly sales reports | SR-026 | Date-filtered totals reconcile to completed sales. |
| PFR-022 | Reporting | Generate inventory and low-stock reports | SR-008, SR-026 | Report shows stock and reorder threshold for each product. |
| PFR-023 | Reporting | Generate procurement reports | SR-026 | Report shows order counts and statuses for selected dates. |
| PFR-024 | Reporting | Display operational KPIs | SR-003, SR-008 | Dashboard totals reconcile with underlying records. |
| PFR-025 | Reporting | Generate reports on demand | SR-030 | Authorized user selects report and date range and receives results. |
| PFR-026 | Access | Authenticate individual users | SR-031 | Valid credentials permit login; invalid credentials do not. |
| PFR-027 | Access | Manage user accounts | SR-031, SR-032 | Authorized administrator creates or disables account; disabled account cannot log in. |
| PFR-028 | Access | Assign roles and permissions | SR-032 | Administrator assigns permitted role; changes logged. |
| PFR-029 | Access | Restrict sensitive information | SR-029, SR-032 | Unauthorized request for sensitive report is denied server-side. |
| PFR-030 | Access | Log critical activities | SR-034 | Log actor, timestamp, action and reference for adjustments, approvals and permission changes. |

## Limitations
All sources and requirements are simulated. No actual stakeholder approval or implementation testing has occurred. Proposed thresholds and priorities require validation.
