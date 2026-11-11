# Database Health Checks

Use this page for routine reliability checks and rapid incident diagnostics.

## Health check cadence

| Cadence | Checks |
| --- | --- |
| Daily | Blocking sessions, deadlocks, failed jobs, backup completion |
| Weekly | Index fragmentation hotspots, storage growth, high-cost query drift |
| Monthly | Capacity trend review, failover test evidence, restore drill score |

## Decision flow

```mermaid
flowchart LR
    A[Collect metrics] --> B{Inside threshold?}
    B -->|Yes| C[Record healthy status]
    B -->|No| D[Create incident or task]
    D --> E[Run targeted SQL diagnostics]
    E --> F[Mitigate or escalate]
    F --> G[Document evidence and closure notes]
```

## Alert thresholds sample

| Signal | Warning | Critical |
| --- | --- | --- |
| P95 query latency | > 250 ms for 10 minutes | > 500 ms for 5 minutes |
| Deadlocks | 3 per 15 minutes | 10 per 15 minutes |
| Failed SQL Agent jobs | 1 failed run | 2 consecutive failed runs |
| Data file free space | < 15% | < 8% |

## Triage SQL pack

```sql
-- Active blockers
SELECT
    er.session_id,
    er.blocking_session_id,
    er.wait_type,
    er.wait_time,
    DB_NAME(er.database_id) AS database_name
FROM sys.dm_exec_requests er
WHERE er.blocking_session_id <> 0;

-- Top waits since startup
SELECT TOP (10)
    wait_type,
    wait_time_ms,
    signal_wait_time_ms
FROM sys.dm_os_wait_stats
ORDER BY wait_time_ms DESC;
```
