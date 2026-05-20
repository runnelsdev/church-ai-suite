# Church AI Suite

AI-assisted operational systems for modern churches and multi-campus organizations.

> **Positioning:** This repository demonstrates operational modernization concepts for churches — reducing friction across staff, campuses, volunteers, communication, compliance, and training while keeping humans in the loop.
---

## Overview

The Church AI Suite is a collection of operational system concepts, workflow designs, and AI-assisted tooling that helps ministries modernize day-to-day operations without adding technical or organizational overhead.

## Problem

Modern churches operate with increasing organizational complexity across staff, campuses, systems, volunteers, compliance, communication, and training. Many teams run across disconnected platforms with fragmented workflows and high operational overhead.

## Operational Challenges

- Disconnected platforms (RMS, payroll, communication, scheduling)
- Manual, repetitive HR and onboarding tasks
- Inconsistent staff and volunteer communication
- Limited operational visibility across campuses
- Compliance and documentation tracked ad hoc

## Solution

The Church AI Suite explores practical AI-assisted operational systems designed to reduce friction while preserving organizational clarity and human oversight.

## Features

- HR & onboarding workflows
- Staff communication systems
- Operational dashboards
- Compliance assistance
- AI-assisted reporting
- Ministry workflow support
- AI-assisted intake
- Workflow orchestration

## Architecture

See [`docs/architecture.md`](docs/architecture.md) for detailed system, onboarding, and compliance diagrams.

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
```

## Workflow Example

1. New staff member submits onboarding form.
2. Workflow orchestration creates records across RMS and payroll.
3. AI assists in drafting role-specific onboarding checklists.
4. Compliance items are tracked and surfaced to leadership.
5. Reporting dashboard reflects completion status across campuses.

## Tech Stack

- Rock RMS
- Planning Center
- Netchex
- Slack
- OpenAI APIs
- Google Workspace

## Screenshots

Operational visualizations are maintained as diagrams in [`docs/architecture.md`](docs/architecture.md). Example: the human-in-the-loop review pattern.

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

## Lessons Learned

Operational complexity scales faster than most organizations realize. The highest-leverage work is usually connecting systems that already exist — not introducing new ones.
