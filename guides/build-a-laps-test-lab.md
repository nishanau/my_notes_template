---
title: Build a two-VM test lab for Windows LAPS
type: guide
domain: [windows, security]
org: employer
systems: [windows-laps, active-directory, hyper-v]
sites: [head-office]
status: active
created: 2026-10-02
updated: 2026-10-06
sensitivity: internal
tags: [example, laps, lab]
related: ["[[windows-laps-rollout]]", "[[deploy-windows-laps-to-an-ou]]"]
---

# Build a two-VM test lab for Windows LAPS

> **Example note.** Dummy data. A **guide** records a one-off build so you could reproduce it. It
> differs from a runbook in one question: "will this be run again?" This lab was built once, to
> rehearse Phase 2 of [[windows-laps-rollout]], so it is a guide. Guides freeze when done; if the
> lab is rebuilt differently, write a new guide.

**Context:** before extending the production schema, rehearse the whole LAPS setup on a throwaway
domain, including the blocked-inheritance case.

## Architecture

```mermaid
flowchart LR
  subgraph Hyper-V host LAB-HV01
    DC[LAB-DC01<br/>Server 2025<br/>lab.example.test]
    WS[LAB-WS01<br/>Windows 11]
  end
  WS -- domain join --> DC
  NET[Internal switch 192.168.250.0/24] --- DC
  NET --- WS
```

## Prerequisites

| # | Requirement | Check |
|---|---|---|
| 1 | Hyper-V on a workstation with 16 GB RAM | `Get-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V` shows Enabled |
| 2 | Evaluation ISOs for Server 2025 and Windows 11 | Downloaded from the Microsoft Evaluation Center |

## Implementation

### 1. Network

Created an **internal** switch (no route to production) and gave `LAB-DC01` the static address
`192.168.250.10`.

### 2. Domain

Promoted `LAB-DC01` to a new forest `lab.example.test`. Using a reserved `.test` name means the lab
can never collide with a real domain.

### 3. Client

Joined `LAB-WS01`, moved it into `OU=Lab-Blocked`, and blocked inheritance on that OU to reproduce
the case that later bit production.

### 4. LAPS

Ran the production runbook against the lab: [[deploy-windows-laps-to-an-ou]].

## Verification

| # | Test | Pass criteria |
|---|---|---|
| 1 | `Get-LapsADPassword -Identity LAB-WS01 -AsPlainText` as a reader | Password returned |
| 2 | Same command as a non-reader | Access denied |

## What I would do differently

- Block inheritance on a *second* OU too. The lab caught the problem on the OU I expected, and
  production then hit it on one I did not know about
  ([[2026-10-08-laps-password-not-written-for-new-ou]]).

## Outcome

- Result: the procedure worked first time in the lab.
- Follow-ups: lab VMs deleted 2026-10-06.
