# AS-IS Business Process Analysis

## Document Information

| Field | Details |
|---|---|
| Project Name | RetailFlow |
| Organization | RetailMart |
| Document ID | RF-ASIS-001 |
| Version | 1.0 |
| Prepared By | Madhushika Ireshamali |
| Role | Business Analyst |
| Status | Draft |

## 1. Purpose

This document describes the current-state business processes of RetailMart and identifies operational inefficiencies associated with manual workflows and spreadsheet-based records.

## 2. Inventory Management (PR-001)

Inventory staff manually count products, update spreadsheet records, and review stock quantities to identify replenishment requirements.

### Process Diagram

![AS-IS Inventory](./AS-IS/AS-IS-Inventory.png)

[Editable Diagram](./AS-IS/AS-IS-Inventory.drawio)

### Identified Issues

- Manual inventory updates.
- Delayed identification of stock shortages.
- Potential stock discrepancies.
- Limited inventory visibility.

## 3. Sales Transaction Processing (PR-002)

Sales staff manually verify product availability, record sales transactions, transfer information into spreadsheets, and update stock records.

### Process Diagram

![AS-IS Sales](./AS-IS/AS-IS-Sales.png)

[Editable Diagram](./AS-IS/AS-IS-Sales.drawio)

### Identified Issues

- Repeated data entry.
- Delayed stock updates.
- Potential transaction errors.
- Increased customer waiting time.

## 4. Purchase Order Processing (PR-004)

The procurement officer manually prepares purchase orders and submits them to management for approval before issuing approved orders to suppliers.

### Process Diagram

![AS-IS Purchase Order](./AS-IS/AS-IS-Purchase-Order.png)

[Editable Diagram](./AS-IS/AS-IS-Purchase-Order.drawio)

### Identified Issues

- Manual approval procedures.
- Limited order status visibility.
- Approval delays.
- Inconsistent order communication.

## 5. Goods Receipt Processing (PR-005)

Received goods are manually compared with issued purchase orders. Discrepancies require investigation before receipt records and inventory quantities are updated.

### Process Diagram

![AS-IS Goods Receipt](./AS-IS/AS-IS-Goods-Receipt.png)

[Editable Diagram](./AS-IS/AS-IS-Goods-Receipt.drawio)

### Identified Issues

- Manual goods verification.
- Delayed inventory updates.
- Potential quantity discrepancies.
- Limited receipt traceability.

## 6. Reporting and Analytics (PR-006)

The Finance Officer gathers information from separate spreadsheets, reconciles inconsistencies, prepares reports, and distributes them to management.

### Process Diagram

![AS-IS Reporting](./AS-IS/AS-IS-Reporting.png)

[Editable Diagram](./AS-IS/AS-IS-Reporting.drawio)

### Identified Issues

- Time-consuming data consolidation.
- Inconsistent information.
- Delayed report availability.
- Limited access to current business KPIs.

## 7. Current-State Analysis Summary

| Process | Main Inefficiency | Business Impact |
|---|---|---|
| Inventory | Manual stock monitoring | Stock discrepancies |
| Sales | Repeated data entry | Transaction delays |
| Purchase Orders | Manual approvals | Procurement delays |
| Goods Receipt | Manual verification | Inventory inaccuracies |
| Reporting | Manual consolidation | Delayed decision-making |

## 8. Assumptions and Limitations

- All workflows represent simulated business processes.
- Process steps are inferred from preliminary stakeholder responses.
- No actual workplace observations have been conducted.
- Process durations and operational baselines are unavailable.
- The diagrams are simplified flowcharts rather than formal BPMN models.

## 9. Related Documents

- RF-BPI-001 - Business Process Identification
- RF-REF-001 - Requirements Elicitation Findings
- RF-SSR-001 - Simulated Stakeholder Responses

## 10. Revision History

| Version | Description | Author |
|---|---|---|
| 1.0 | Initial draft | Madhushika Ireshamali |
