# Use Case Specifications

**Project:** RetailFlow | **Author:** Madhushika Ireshamali | **Status:** Draft (simulated)

Each use case requires authentication and applicable permissions except login. Failed validation must leave committed business records unchanged.

## UC-001 — Maintain product records

- Actor: Inventory staff
- Trace: PFR-001, US-001
- Trigger: Actor requests maintain product records.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Authorized user saves a unique SKU; duplicate SKU is rejected.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-002 — Display current stock quantities

- Actor: Inventory staff
- Trace: PFR-002, US-002
- Trigger: Actor requests display current stock quantities.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Display recorded quantity for selected SKU after committed movements.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-003 — Record stock movements

- Actor: Inventory staff
- Trace: PFR-003, US-003
- Trigger: Actor requests record stock movements.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Record positive quantity, direction, actor and timestamp; reject negative resulting stock.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-004 — Generate low-stock alerts

- Actor: Inventory staff
- Trace: PFR-004, US-004
- Trigger: Actor requests generate low-stock alerts.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Show alert when quantity is at or below reorder level.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-005 — Record inventory adjustments with reasons

- Actor: Inventory staff
- Trace: PFR-005, US-005
- Trigger: Actor requests record inventory adjustments with reasons.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Require reason and authorized actor; record before/after quantity.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-006 — Display stock movement history

- Actor: Inventory staff
- Trace: PFR-006, US-006
- Trigger: Actor requests display stock movement history.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Filter movements by SKU and date; show actor and quantity.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-007 — Record sales transactions

- Actor: Sales staff
- Trace: PFR-007, US-007
- Trigger: Actor requests record sales transactions.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Save sale with product, quantity, price and date; reject insufficient stock.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-008 — Calculate transaction totals

- Actor: Sales staff
- Trace: PFR-008, US-008
- Trigger: Actor requests calculate transaction totals.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Total equals sum of quantity multiplied by unit price.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-009 — Deduct stock on completed sales

- Actor: Sales staff
- Trace: PFR-009, US-009
- Trigger: Actor requests deduct stock on completed sales.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Completed sale deducts quantity exactly once; failed sale leaves stock unchanged.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-010 — Search products

- Actor: Sales staff
- Trace: PFR-010, US-010
- Trigger: Actor requests search products.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Search by SKU or name; show matching products.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-011 — Display sales history

- Actor: Sales staff
- Trace: PFR-011, US-011
- Trigger: Actor requests display sales history.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Retrieve saved transactions by date and reference.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-012 — Maintain supplier profiles

- Actor: Procurement officer
- Trace: PFR-012, US-012
- Trigger: Actor requests maintain supplier profiles.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Save supplier name and contact details with unique ID.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-013 — Associate suppliers with products

- Actor: Procurement officer
- Trace: PFR-013, US-013
- Trigger: Actor requests associate suppliers with products.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Link existing supplier and product; reject duplicate link.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-014 — Display supplier purchase history

- Actor: Procurement officer
- Trace: PFR-014, US-014
- Trigger: Actor requests display supplier purchase history.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Show orders linked to selected supplier.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-015 — Create and submit purchase orders

- Actor: Procurement officer
- Trace: PFR-015, US-015
- Trigger: Actor requests create and submit purchase orders.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Save draft and submit with supplier and positive line quantities.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-016 — Approve or reject purchase orders

- Actor: Authorized store manager
- Trace: PFR-016, US-016
- Trigger: Actor requests approve or reject purchase orders.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Authorized approver records approval or rejection; unauthorized attempt denied.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-017 — Track purchase order status

- Actor: Procurement officer
- Trace: PFR-017, US-017
- Trigger: Actor requests track purchase order status.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Show current status and valid transition history.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-018 — Generate standardized approved orders

- Actor: Procurement officer
- Trace: PFR-018, US-018
- Trigger: Actor requests generate standardized approved orders.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Only approved orders can be issued; output includes reference, items, quantities and delivery date.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-019 — Verify goods receipts against issued orders

- Actor: Procurement officer
- Trace: PFR-019, US-019
- Trigger: Actor requests verify goods receipts against issued orders.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Reject receipt against unissued order or quantity exceeding outstanding balance.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-020 — Update stock after verified receipt

- Actor: Procurement officer
- Trace: PFR-020, US-020
- Trigger: Actor requests update stock after verified receipt.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Accepted receipt increments stock once; partial receipt leaves outstanding quantity.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-021 — Generate daily and monthly sales reports

- Actor: Finance officer
- Trace: PFR-021, US-021
- Trigger: Actor requests generate daily and monthly sales reports.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Date-filtered totals reconcile to completed sales.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-022 — Generate inventory and low-stock reports

- Actor: Finance officer
- Trace: PFR-022, US-022
- Trigger: Actor requests generate inventory and low-stock reports.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Report shows stock and reorder threshold for each product.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-023 — Generate procurement reports

- Actor: Finance officer
- Trace: PFR-023, US-023
- Trigger: Actor requests generate procurement reports.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Report shows order counts and statuses for selected dates.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-024 — Display operational KPIs

- Actor: Store manager
- Trace: PFR-024, US-024
- Trigger: Actor requests display operational kpis.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Dashboard totals reconcile with underlying records.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-025 — Generate reports on demand

- Actor: Finance officer
- Trace: PFR-025, US-025
- Trigger: Actor requests generate reports on demand.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Authorized user selects report and date range and receives results.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-026 — Authenticate individual users

- Actor: Employee
- Trace: PFR-026, US-026
- Trigger: Actor requests authenticate individual users.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Valid credentials permit login; invalid credentials do not.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-027 — Manage user accounts

- Actor: IT administrator
- Trace: PFR-027, US-027
- Trigger: Actor requests manage user accounts.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Authorized administrator creates or disables account; disabled account cannot log in.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-028 — Assign roles and permissions

- Actor: IT administrator
- Trace: PFR-028, US-028
- Trigger: Actor requests assign roles and permissions.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Administrator assigns permitted role; changes logged.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-029 — Restrict sensitive information

- Actor: IT administrator
- Trace: PFR-029, US-029
- Trigger: Actor requests restrict sensitive information.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Unauthorized request for sensitive report is denied server-side.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.

## UC-030 — Log critical activities

- Actor: IT administrator
- Trace: PFR-030, US-030
- Trigger: Actor requests log critical activities.
- Main flow: Actor submits request; system validates inputs and permissions; system performs the requested operation and returns the result.
- Success condition: Log actor, timestamp, action and reference for adjustments, approvals and permission changes.
- Exception: Invalid input or unauthorized request is rejected; no unintended changes are committed.


