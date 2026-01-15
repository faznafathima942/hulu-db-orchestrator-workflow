flowchart TD
    A["Gmail Alias
Incoming Emails
(Requests / Revisions / Closures)"]

    B["AI DB Orchestrator Agent

• NLP Parsing
• Field Extraction
• Task Classification
• Region Mapping
• TAT Calculation"]

    C{"Is there an EXISTING ACTIVE task
with same Task Name + Order ID?
(Status ≠ Completed)"}

    D["Update Existing DASL Row"]

    E["Create NEW DASL Row
• Same Task Name & Order ID
• Status = Yet to Pick
• New Ticket Received Date"]

    F["DASL Master Dashboard
Single Source of Truth
Planner-Owned Status Updates"]

    G["Internal QA & Error Tracker
Automated Push
(Status = Pending for QA)"]

    H["Utilization Engine
• Task-Level UT
• Non-Task UT
(Status = Completed)"]

    I["KPI & Scorecard Dashboards
SLA • Productivity • Quality"]

    A --> B
    B --> C

    C -- Yes --> D
    C -- No --> E

    D --> F
    E --> F

    F -->|Status = Pending for QA| G
    G -->|Real-time Sync| F

    F -->|Status = Completed| H
    H --> I
