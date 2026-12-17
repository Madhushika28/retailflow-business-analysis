# Acceptance Criteria

**Project:** RetailFlow | **Organization:** RetailMart (fictional)  
**Document ID:** RF-AC-001 | **Version:** 1.0 | **Status:** Draft  
**Prepared by:** Madhushika Ireshamali | **Role:** Business Analyst

## Traceable acceptance criteria
| Backlog item | Requirement | Acceptance criterion from Phase 06 |
| --- | --- | --- |
| US-001 | PFR-001 | Authorized user saves a unique SKU; duplicate SKU is rejected. |
| US-002 | PFR-002 | Display recorded quantity for selected SKU after committed movements. |
| US-003 | PFR-003 | Record positive quantity, direction, actor and timestamp; reject negative resulting stock. |
| US-004 | PFR-004 | Show alert when quantity is at or below reorder level. |
| US-005 | PFR-005 | Require reason and authorized actor; record before/after quantity. |
| US-006 | PFR-006 | Filter movements by SKU and date; show actor and quantity. |
| US-007 | PFR-007 | Save sale with product, quantity, price and date; reject insufficient stock. |
| US-008 | PFR-008 | Total equals sum of quantity multiplied by unit price. |
| US-009 | PFR-009 | Completed sale deducts quantity exactly once; failed sale leaves stock unchanged. |
| US-010 | PFR-010 | Search by SKU or name; show matching products. |
| US-011 | PFR-011 | Retrieve saved transactions by date and reference. |
| US-012 | PFR-012 | Save supplier name and contact details with unique ID. |
| US-013 | PFR-013 | Link existing supplier and product; reject duplicate link. |
| US-014 | PFR-014 | Show orders linked to selected supplier. |
| US-015 | PFR-015 | Save draft and submit with supplier and positive line quantities. |
| US-016 | PFR-016 | Authorized approver records approval or rejection; unauthorized attempt denied. |
| US-017 | PFR-017 | Show current status and valid transition history. |
| US-018 | PFR-018 | Only approved orders can be issued; output includes reference, items, quantities and delivery date. |
| US-019 | PFR-019 | Reject receipt against unissued order or quantity exceeding outstanding balance. |
| US-020 | PFR-020 | Accepted receipt increments stock once; partial receipt leaves outstanding quantity. |
| US-021 | PFR-021 | Date-filtered totals reconcile to completed sales. |
| US-022 | PFR-022 | Report shows stock and reorder threshold for each product. |
| US-023 | PFR-023 | Report shows order counts and statuses for selected dates. |
| US-024 | PFR-024 | Dashboard totals reconcile with underlying records. |
| US-025 | PFR-025 | Authorized user selects report and date range and receives results. |
| US-026 | PFR-026 | Valid credentials permit login; invalid credentials do not. |
| US-027 | PFR-027 | Authorized administrator creates or disables account; disabled account cannot log in. |
| US-028 | PFR-028 | Administrator assigns permitted role; changes logged. |
| US-029 | PFR-029 | Unauthorized request for sensitive report is denied server-side. |
| US-030 | PFR-030 | Log actor, timestamp, action and reference for adjustments, approvals and permission changes. |
| EN-001 | PNFR-001 | Credentials stored using salted adaptive hashes; HTTPS for authenticated traffic |
| EN-002 | PNFR-002 | 95% of common requests complete within 2 seconds with 20 concurrent users on agreed test environment |
| EN-003 | PNFR-003 | At least 4 of 5 representative users complete a sale without assistance in 2 minutes |
| EN-004 | PNFR-004 | Failed sale or receipt rolls back all related stock and transaction changes |
| EN-005 | PNFR-005 | Daily backup; proposed RPO 24 hours and RTO 4 hours; restore test succeeds |
| EN-006 | PNFR-006 | Document module interfaces and run regression tests after changes |
| EN-007 | PNFR-007 | Reject invalid references, nonpositive transaction quantities and negative stock |
| EN-008 | PNFR-008 | All adjustments, approvals and permission changes retain actor, time and action; ordinary users cannot edit logs |

## Given–When–Then examples

### US-009
- Given a sale with sufficient stock, when it completes, then stock is deducted exactly once.
- Given a failed sale, when processing ends, then stock remains unchanged.

### US-016
- Given a submitted order and authorized approver, when approval or rejection is recorded, then the decision is saved.
- Given an unauthorized user, when approval is attempted, then access is denied.

### US-019
- Given an issued order, when receipt quantity exceeds outstanding balance, then receipt is rejected.

### US-020
- Given an accepted partial receipt, when committed, then stock increases once and outstanding quantity remains.

### US-029
- Given an unauthorized user, when a sensitive report is requested, then the server denies access.

Remaining criteria are testable statements, not fully expanded Gherkin scenarios.
## Limitations
Simulated planning only. No actual team estimates, stakeholder approval, sprint execution or implementation.
