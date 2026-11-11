# Schema Change Playbook

Use this playbook for planned schema changes, indexes, and data backfills.

## Change lifecycle

```mermaid
flowchart TD
    A[Change Request Opened] --> B[Design and impact review]
    B --> C[Rollback script ready]
    C --> D[Staging validation complete]
    D --> E[Peer DBA approval]
    E --> F[Deployment window begins]
    F --> G[Execute migration]
    G --> H[Run validation SQL]
    H --> I{All checks pass?}
    I -->|Yes| J[Close ticket with evidence]
    I -->|No| K[Execute rollback]
    K --> L[Open incident and postmortem]
```

## Risk classification

| Risk | Examples | Required controls |
| --- | --- | --- |
| Low | Add nullable column, add nonclustered index | Peer review and staging evidence |
| Medium | Backfill under 5M rows, table split, new FK | Dry run timing and rollback test |
| High | Drop column, data type shrink, large update or delete | CAB approval, bridge, rollback rehearsal |

## Pre-deploy checklist

1. Confirm ticket has owner, scope, and execution window.
2. Confirm PR includes migration SQL, validation SQL, and rollback SQL.
3. Confirm lock impact estimate and expected runtime.
4. Confirm application compatibility for old and new schema.
5. Confirm communication draft is ready for `#dba-oncall`.

## Deployment checklist

1. Post start message with ticket ID and expected duration.
2. Enable query and lock monitoring dashboard.
3. Execute migration in smallest safe batch size.
4. Run validation SQL pack.
5. Post pass or rollback decision within 10 minutes of execution.
