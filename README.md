# hulu-db-orchestrator-workflow

## HULU – DB Orchestrator Agent Workflow

```mermaid
flowchart TD
    A[Gmail Alias<br/>Incoming Emails<br/>(Requests / Revisions / Closures)]

    B[AI DB Orchestrator Agent<br/><br/>• NLP Parsing<br/>• Field Extraction<br/>• Task Classification<br/>• Region Mapping<br/>• TAT Calculation]

    C{Is there an EXISTING ACTIVE task<br/>with same Task Name + Order ID?<br/>(Status ≠ Completed)}

    D[Update Existing DASL Row]

    E[Create NEW DASL Row<br/><br/>• Same Task Name & Order ID<br/>• Status = Yet to Pick<br/>• New Ticket Received Date]

    F[DASL Master Dashboard<br/><br/>Single Source of Truth<br/>Planner-Owned Status Updates]

    G[Internal QA & Error Tracker<br/><br/>Automated Push]

    H[Utilization Engine<br/><br/>• Task-Level UT<br/>• Non-Task UT<br/>• Planner & Pod Metrics]

    I[KPI & Scorecard Dashboards<br/><br/>SLA • Productivity • Quality]

    A --> B
    B --> C

    C -- Yes --> D
    C -- No --> E

    D --> F
    E --> F

    F -- Status = Pending for QA --> G
    G -- Real-time Sync --> F

    F -- Status = Completed --> H
    H --> I
