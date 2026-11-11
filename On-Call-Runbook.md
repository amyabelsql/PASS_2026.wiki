# On-Call Runbook

Use this page during active incidents. It is tuned for the first hour of response.

## Severity matrix

| Severity | Impact | Target response | Escalate to |
| --- | --- | --- | --- |
| Sev 1 | Complete outage or data integrity risk | 5 minutes | Incident Commander immediately |
| Sev 2 | Major feature degraded, customers blocked | 10 minutes | App owner and SRE lead |
| Sev 3 | Partial degradation, workaround exists | 30 minutes | Service team channel |
| Sev 4 | Low urgency issue or false positive | Next business cycle | Backlog review |

## First 15 minutes checklist

1. Acknowledge the alert and open an incident ticket.
2. Identify impacted databases, services, and user paths.
3. Capture baseline evidence:
   - Blocking session snapshot
   - Top waits snapshot
   - Error count from app logs
4. Classify severity with the matrix above.
5. Post first status update in `#incident-bridge`.

## Response flow

```mermaid
sequenceDiagram
    autonumber
    participant M as Monitoring
    participant D as DBA On Call
    participant A as App Owner
    participant I as Incident Commander
    participant S as SRE

    M->>D: Alert: lock waits on OrdersDB
    D->>D: Validate and open INC ticket
    D->>A: Confirm customer impact
    D->>S: Request API and pod health snapshot
    alt Sev 1 or data risk
        D->>I: Escalate and open live bridge
    end
    D->>D: Run triage SQL pack
    D->>A: Share mitigation and ETA
    D->>I: Post 30 minute updates until stable
```

## Escalation contacts sample

| Function | Name | Channel | Backup |
| --- | --- | --- | --- |
| DBA On Call | Ava Patel | `#dba-oncall` | Noah Chen |
| Incident Commander | Maya Singh | `#incident-bridge` | Owen Price |
| SRE Lead | Sofia Nguyen | `#platform-ops` | Liam Torres |
| Security On Call | Jordan Bell | `#security-ops` | Rina Shah |
