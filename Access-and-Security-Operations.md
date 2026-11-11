# Access and Security Operations

Use this page to manage database access, protect secrets, and complete recurring audits.

## Access request workflow

```mermaid
flowchart LR
    A[Access request submitted] --> B[Manager approval]
    B --> C[DBA review of least privilege role]
    C --> D[Security approval for production]
    D --> E[Provision access with expiration date]
    E --> F[Log change in audit register]
```

## Role matrix sample

| Persona | Environments | Permission level | Expiration |
| --- | --- | --- | --- |
| App developer | Dev, Test | `db_datareader`, limited execute | 90 days |
| Analyst | Reporting replica only | `db_datareader` | 180 days |
| On-call engineer | Prod emergency path | Time-boxed execute role | 8 hours |
| DBA | All | Managed role set by policy | Annual recertification |

## Secret handling rules

1. Never place passwords, tokens, or keys in SQL scripts or wiki pages.
2. Use secret managers for connection strings and rotate on schedule.
3. Log each secret rotation with owner and expiry date.
4. Disable dormant logins older than 45 days.

## Monthly security checklist

| Check | Target |
| --- | --- |
| Dormant logins disabled | 100% of stale accounts |
| Privileged role review completed | 100% of prod grants reviewed |
| Secret rotation compliance | 100% for high-risk systems |
| Audit log export | Delivered by day 3 of new month |
