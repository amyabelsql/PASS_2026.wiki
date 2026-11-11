# PASS 2026 DBA Operations Wiki

This wiki is a practical operations guide for a database team. Names, systems, and ticket IDs are sample data for demo use.

## DBA runbooks

| Page | Use it when |
| --- | --- |
| [On-Call Runbook](On-Call-Runbook) | An alert fires and you need to triage quickly |
| [Schema Change Playbook](Schema-Change-Playbook) | You are planning or deploying a schema change |
| [Database Health Checks](Database-Health-Checks) | You need daily, weekly, or incident health validation |
| [Backup and Restore Guide](Backup-and-Restore-Guide) | You are validating backups or running a restore drill |
| [Access and Security Operations](Access-and-Security-Operations) | You are handling access requests, audits, or secret rotation |
| [DBA Change Runbook](DBA-Change-Runbook) | You need a fast deployment checklist |

## Operational workflow

```mermaid
flowchart LR
    A[Monitoring Alert] --> B[On-Call Runbook]
    B --> C{Incident or Planned Work}
    C -->|Incident| D[Database Health Checks]
    D --> E[Backup and Restore Guide]
    C -->|Planned Work| F[Schema Change Playbook]
    F --> G[Access and Security Operations]
    G --> H[Post Change Validation]
```

## Sample on-call roster

| Role | Primary | Secondary | Channel |
| --- | --- | --- | --- |
| DBA On Call | Ava Patel | Noah Chen | `#dba-oncall` |
| Incident Commander | Maya Singh | Owen Price | `#incident-bridge` |
| App Owner | Lucas Reed | Elena Park | `#commerce-app` |

## Sample critical databases

| Database | Service | RPO target | RTO target | Owner |
| --- | --- | --- | --- | --- |
| `OrdersDB` | Checkout and order lifecycle | 5 minutes | 30 minutes | Commerce |
| `LedgerDB` | Financial postings | 1 minute | 20 minutes | Finance |
| `SupportOpsDB` | Case and workflow data | 15 minutes | 45 minutes | Support |
