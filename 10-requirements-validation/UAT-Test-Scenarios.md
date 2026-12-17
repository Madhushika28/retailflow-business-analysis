# UAT Test Scenarios

**RetailFlow | RF-UAT-001 | Draft v1.0 | Madhushika Ireshamali | Business Analyst**

Simulated RetailMart case study. No implementation, stakeholder sign-off or executed UAT.

## Planned functional scenarios
Precondition: implemented test environment, seeded fictional records and authorized test accounts. Each scenario may require multiple test executions.

| Test ID | Requirement | Role | Action | Expected result | Status |
| --- | --- | --- | --- | --- | --- |
| TC-PFR-001 | PFR-001 | Inventory staff | Save new SKU, then repeat SKU | Authorized user saves a unique SKU; duplicate SKU is rejected. | Not run |
| TC-PFR-002 | PFR-002 | Inventory staff | Commit stock movement; reopen product | Display recorded quantity for selected SKU after committed movements. | Not run |
| TC-PFR-003 | PFR-003 | Inventory staff | Record inbound and outbound movements; attempt excessive outbound | Record positive quantity, direction, actor and timestamp; reject negative resulting stock. | Not run |
| TC-PFR-004 | PFR-004 | Inventory staff | Set quantity above, equal to and below threshold | Show alert when quantity is at or below reorder level. | Not run |
| TC-PFR-005 | PFR-005 | Inventory staff | Submit adjustment without reason, then with reason | Require reason and authorized actor; record before/after quantity. | Not run |
| TC-PFR-006 | PFR-006 | Inventory staff | Filter history by SKU and date | Filter movements by SKU and date; show actor and quantity. | Not run |
| TC-PFR-007 | PFR-007 | Sales staff | Submit valid sale, then sale exceeding stock | Save sale with product, quantity, price and date; reject insufficient stock. | Not run |
| TC-PFR-008 | PFR-008 | Sales staff | Enter two units at 100 and three at 50 | Total equals sum of quantity multiplied by unit price. | Not run |
| TC-PFR-009 | PFR-009 | Sales staff | Complete sale; retry same transaction; simulate failure | Completed sale deducts quantity exactly once; failed sale leaves stock unchanged. | Not run |
| TC-PFR-010 | PFR-010 | Sales staff | Search known SKU and partial name | Search by SKU or name; show matching products. | Not run |
| TC-PFR-011 | PFR-011 | Sales staff | Retrieve saved sale by date and reference | Retrieve saved transactions by date and reference. | Not run |
| TC-PFR-012 | PFR-012 | Procurement officer | Create supplier with name and contact | Save supplier name and contact details with unique ID. | Not run |
| TC-PFR-013 | PFR-013 | Procurement officer | Link supplier to product twice | Link existing supplier and product; reject duplicate link. | Not run |
| TC-PFR-014 | PFR-014 | Procurement officer | Select supplier with known orders | Show orders linked to selected supplier. | Not run |
| TC-PFR-015 | PFR-015 | Procurement officer | Save draft, submit valid lines, attempt zero quantity | Save draft and submit with supplier and positive line quantities. | Not run |
| TC-PFR-016 | PFR-016 | Store manager | Approve and reject separate submitted orders; retry as unauthorized user | Authorized approver records approval or rejection; unauthorized attempt denied. | Not run |
| TC-PFR-017 | PFR-017 | Procurement officer | Move order through permitted states; attempt invalid transition | Show current status and valid transition history. | Not run |
| TC-PFR-018 | PFR-018 | Procurement officer | Issue approved order; attempt issue of draft | Only approved orders can be issued; output includes reference, items, quantities and delivery date. | Not run |
| TC-PFR-019 | PFR-019 | Procurement officer | Receive against unissued order and exceed outstanding quantity | Reject receipt against unissued order or quantity exceeding outstanding balance. | Not run |
| TC-PFR-020 | PFR-020 | Procurement officer | Receive 4 of 10 units; retry receipt | Accepted receipt increments stock once; partial receipt leaves outstanding quantity. | Not run |
| TC-PFR-021 | PFR-021 | Finance officer | Generate daily and monthly report from known sales | Date-filtered totals reconcile to completed sales. | Not run |
| TC-PFR-022 | PFR-022 | Finance officer | Generate inventory report for known reorder levels | Report shows stock and reorder threshold for each product. | Not run |
| TC-PFR-023 | PFR-023 | Finance officer | Filter orders by date and compare counts by status | Report shows order counts and statuses for selected dates. | Not run |
| TC-PFR-024 | PFR-024 | Store manager | Compare dashboard values against source records | Dashboard totals reconcile with underlying records. | Not run |
| TC-PFR-025 | PFR-025 | Finance officer | Select report and date range as authorized user | Authorized user selects report and date range and receives results. | Not run |
| TC-PFR-026 | PFR-026 | Registered user | Try valid and invalid credentials | Valid credentials permit login; invalid credentials do not. | Not run |
| TC-PFR-027 | PFR-027 | IT administrator | Create account, disable it, attempt login | Authorized administrator creates or disables account; disabled account cannot log in. | Not run |
| TC-PFR-028 | PFR-028 | IT administrator | Assign role as administrator and inspect audit log | Administrator assigns permitted role; changes logged. | Not run |
| TC-PFR-029 | PFR-029 | Unauthorized user | Request sensitive report as unauthorized user directly via API | Unauthorized request for sensitive report is denied server-side. | Not run |
| TC-PFR-030 | PFR-030 | IT administrator | Perform adjustment, approval and permission change; inspect logs | Log actor, timestamp, action and reference for adjustments, approvals and permission changes. | Not run |

## Specialist verification (not business UAT)
| Test ID | Category | Method | Expected result | Status |
| --- | --- | --- | --- | --- |
| TC-PNFR-001 | Security | Inspect credential storage and TLS configuration | Credentials stored using salted adaptive hashes; HTTPS for authenticated traffic | Not run |
| TC-PNFR-002 | Performance | Load test agreed environment with 20 users | 95% of common requests complete within 2 seconds with 20 concurrent users on agreed test environment | Not run |
| TC-PNFR-003 | Usability | Observe five representative users completing a sale | At least 4 of 5 representative users complete a sale without assistance in 2 minutes | Not run |
| TC-PNFR-004 | Reliability | Inject transaction failure and inspect records | Failed sale or receipt rolls back all related stock and transaction changes | Not run |
| TC-PNFR-005 | Recoverability | Restore daily backup in isolated environment and measure recovery | Daily backup; proposed RPO 24 hours and RTO 4 hours; restore test succeeds | Not run |
| TC-PNFR-006 | Maintainability | Review interfaces and regression evidence | Document module interfaces and run regression tests after changes | Not run |
| TC-PNFR-007 | Data integrity | Attempt invalid references and quantities | Reject invalid references, nonpositive transaction quantities and negative stock | Not run |
| TC-PNFR-008 | Auditability | Inspect audit records and attempt ordinary-user modification | All adjustments, approvals and permission changes retain actor, time and action; ordinary users cannot edit logs | Not run |

