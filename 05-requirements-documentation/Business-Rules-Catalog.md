# Business Rules Catalog

**Project:** RetailFlow | **Organization:** RetailMart (fictional)  
**Document ID:** RF-BRC-001 | **Version:** 1.0 | **Status:** Draft  
**Prepared by:** Madhushika Ireshamali | **Role:** Business Analyst

## Rules
| ID | Rule | Related functional requirements |
| --- | --- | --- |
| PBR-001 | Sales must not exceed available stock. | PFR-007,009 |
| PBR-002 | Purchase orders require approval before issue. | PFR-016,018 |
| PBR-003 | Only authorized users may approve orders. | PFR-016,028 |
| PBR-004 | Inventory adjustments require a reason. | PFR-005,030 |
| PBR-005 | Low-stock alerts trigger at or below reorder level. | PFR-004 |
| PBR-006 | Goods receipts require an approved and issued order; accepted quantity cannot exceed outstanding quantity. | PFR-019,020 |
| PBR-007 | Sensitive reports require appropriate permissions. | PFR-029 |
| PBR-008 | Critical transactions and permission changes must be auditable. | PFR-030 |

## Transition requirements
PTR-001 migrate product and stock records; PTR-002 migrate suppliers; PTR-003 validate migrated records; PTR-004 train employees; PTR-005 establish backup and recovery procedures. All are pending hypothetical implementation.
## Limitations
All sources and requirements are simulated. No actual stakeholder approval or implementation testing has occurred. Proposed thresholds and priorities require validation.
