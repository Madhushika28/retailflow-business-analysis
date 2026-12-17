# Non-Functional Requirements Specification

**Project:** RetailFlow | **Organization:** RetailMart (fictional)  
**Document ID:** RF-NFR-001 | **Version:** 1.0 | **Status:** Draft  
**Prepared by:** Madhushika Ireshamali | **Role:** Business Analyst

## Proposed measurable requirements
| ID | Category | Proposed acceptance criterion | Source |
| --- | --- | --- | --- |
| PNFR-001 | Security | Credentials stored using salted adaptive hashes; HTTPS for authenticated traffic | SR-031, SR-035 |
| PNFR-002 | Performance | 95% of common requests complete within 2 seconds with 20 concurrent users on agreed test environment | SR-035 |
| PNFR-003 | Usability | At least 4 of 5 representative users complete a sale without assistance in 2 minutes | SR-020 |
| PNFR-004 | Reliability | Failed sale or receipt rolls back all related stock and transaction changes | SR-035 |
| PNFR-005 | Recoverability | Daily backup; proposed RPO 24 hours and RTO 4 hours; restore test succeeds | SR-033 |
| PNFR-006 | Maintainability | Document module interfaces and run regression tests after changes | SR-047 |
| PNFR-007 | Data integrity | Reject invalid references, nonpositive transaction quantities and negative stock | SR-045 |
| PNFR-008 | Auditability | All adjustments, approvals and permission changes retain actor, time and action; ordinary users cannot edit logs | SR-034 |

Performance, usability and recovery thresholds are proposed assumptions, not measured results. Backup retention remains open.
## Limitations
All sources and requirements are simulated. No actual stakeholder approval or implementation testing has occurred. Proposed thresholds and priorities require validation.
