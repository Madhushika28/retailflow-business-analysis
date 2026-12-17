# Software Requirements Specification

**Project:** RetailFlow | **Organization:** RetailMart (fictional)  
**Document ID:** RF-SRS-001 | **Version:** 1.0 | **Status:** Draft  
**Prepared by:** Madhushika Ireshamali | **Role:** Business Analyst

## System overview
Proposed modular web application with centralized database and role-based access.

## Actors and interfaces
Sales staff record sales; inventory staff record movements; procurement officer creates orders; store manager approves orders; finance officer reviews reports; IT administrator manages access. Suppliers receive standardized issued orders; no supplier portal is assumed.

## Data and behavior
Core entities: Product, StockMovement, Sale, SaleLine, Supplier, PurchaseOrder, PurchaseOrderLine, GoodsReceipt, User, Role and AuditLog. Transactions must be atomic. Order states: Draft, Pending Approval, Approved, Rejected, Issued, Partially Received, Received, Cancelled. Rejected orders may be revised and resubmitted; cancellation after receipt is not assumed.

## Requirements
The following linked specifications form the detailed requirements baseline candidate.
- [Functional-Requirements-Specification](./Functional-Requirements-Specification.md)
- [Non-Functional-Requirements-Specification](./Non-Functional-Requirements-Specification.md)
- [Business-Rules-Catalog](./Business-Rules-Catalog.md)
- [Requirements-Traceability-Matrix](./Requirements-Traceability-Matrix.md)
- [MoSCoW-Prioritization](./MoSCoW-Prioritization.md)

## Verification
Use functional scenarios, permission tests, transaction rollback tests, performance tests and simulated UAT. All results pending.

## Open decisions
OQ-001 additional approval threshold; OQ-002 response time; OQ-003 backup retention; OQ-004 adjustment approval; OQ-005 partial receipts; OQ-006 migration history. Proposed defaults are not approved.

## Limitations
All sources and requirements are simulated. No actual stakeholder approval or implementation testing has occurred. Proposed thresholds and priorities require validation.
