# Backup and Restore Guide

Use this page to standardize backup verification and restore drills.

## Recovery objectives sample

| Database | Tier | RPO | RTO |
| --- | --- | --- | --- |
| OrdersDB | Tier 0 | 5 minutes | 30 minutes |
| LedgerDB | Tier 0 | 1 minute | 20 minutes |
| SupportOpsDB | Tier 1 | 15 minutes | 45 minutes |

## Backup schedule sample

| Type | Schedule | Retention | Storage |
| --- | --- | --- | --- |
| Full | Daily at 01:00 PT | 30 days | `az://prod-sql-backups/full` |
| Differential | Every 6 hours | 14 days | `az://prod-sql-backups/diff` |
| Log | Every 5 minutes | 7 days | `az://prod-sql-backups/log` |

## Restore drill workflow

```mermaid
flowchart TD
    A[Start monthly drill] --> B[Select target backup set]
    B --> C[Restore to isolated environment]
    C --> D[Run integrity checks]
    D --> E[Run application smoke tests]
    E --> F{RPO and RTO met?}
    F -->|Yes| G[Publish drill report]
    F -->|No| H[Create remediation tasks]
```

## Restore validation checklist

1. Confirm database comes online without recovery errors.
2. Run `DBCC CHECKDB` on restored database.
3. Validate top business transactions with smoke tests.
4. Compare row counts for critical tables against source baseline.
5. Record actual restore duration and data loss window.
