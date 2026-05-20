# Church AI Suite — Architecture

## System Overview

```mermaid
flowchart LR
    A[Intake / Forms] --> B[Workflow Orchestration]
    B --> C[Rock RMS]
    B --> D[Planning Center]
    B --> E[Netchex Payroll]
    B --> F[Slack Notifications]
    C --> G[AI-Assisted Reporting]
    D --> G
    E --> G
    G --> H[Operational Dashboards]
    H --> I[Leadership Visibility]
```

## Onboarding & HR Workflow

```mermaid
flowchart TD
    Start([New Staff / Volunteer]) --> Form[Onboarding Form Submitted]
    Form --> Orchestrator{Workflow Orchestrator}
    Orchestrator --> RMS[Create Rock RMS Record]
    Orchestrator --> Payroll[Create Netchex Record]
    Orchestrator --> PCO[Add to Planning Center Team]
    Orchestrator --> AI[AI Generates Role Checklist]
    AI --> Slack[Notify Manager in Slack]
    RMS --> Compliance[Compliance Tracker]
    Payroll --> Compliance
    Compliance --> Dashboard[Leadership Dashboard]
```

## Compliance & Training Loop

```mermaid
sequenceDiagram
    participant Staff
    participant System as Compliance System
    participant AI as AI Assistant
    participant Leader as Leadership

    Staff->>System: Completes onboarding
    System->>AI: Request training plan
    AI-->>Staff: Personalized training modules
    Staff->>System: Submit completions
    System->>Leader: Compliance status update
    Leader-->>Staff: Recognition / next steps
```

## Human-in-the-Loop Principle

```mermaid
flowchart LR
    A[AI Suggestion] --> B{Human Review}
    B -->|Approve| C[Action Taken]
    B -->|Edit| D[Refined Action]
    B -->|Reject| E[Manual Path]
    C --> F[Audit Log]
    D --> F
    E --> F
```
