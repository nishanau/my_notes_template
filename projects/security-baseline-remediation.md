---
title: Security baseline remediation tracker
type: project
domain: [security]
org: employer
systems: [active-directory, windows-laps, backup]
sites: [all-sites]
status: active
created: 2026-09-16
updated: 2026-11-03
sensitivity: internal
tags: [example, nist-csf, remediation]
related: ["[[security-baseline-review-2026-09]]", "[[windows-laps-rollout]]", "[[windows-laps]]"]
---

# Security baseline remediation tracker

> **Example note.** Dummy data. The **live layer over a frozen document.** The dated assessment
> [[security-baseline-review-2026-09]] never changes; this tracker carries current state, joined by
> finding ID. It is a **delta**: a finding not listed here is unchanged since the assessment, so go
> read it there. Copying every row here would create a second copy that drifts.

```
security-baseline-review-2026-09   FROZEN
  what was true on 2026-09-15
        |
        | finding ID is the join key
        v
THIS NOTE                          LIVE
  only findings that have moved,
  plus gaps found later (NEW-nn)
```

## Status vocabulary

| Status | Meaning |
|---|---|
| `Closed` | Remediated **and verified**, with evidence |
| `Partial` | Materially reduced; the residual is named |
| `In progress` | Started, not complete |
| `Regressed` | Was closed, no longer is |

## Findings that have moved

| Finding | Baseline | Now | Changed | Evidence / residual |
|---|---|---|---|---|
| PR.AA-05 | High | `Partial` | 2026-11-03 | 226 workstations under LAPS, verified ([[windows-laps]] section 3). **Residual:** servers still share one password (Phase 3 of [[windows-laps-rollout]]) |
| DE.CM-01 | Medium | `Closed` | 2026-10-14 | Directory Service Access and Changes auditing on in `Default Domain Controllers Policy`; `auditpol /get /category:"DS Access"` on both DCs shows Success and Failure (2026-10-14) |

## Gaps found after the assessment

| ID | Found | Gap | Status |
|---|---|---|---|
| NEW-01 | 2026-10-08 | Legacy group `GG-Old-Helpdesk` holds full control on `OU=Computers`, found while checking LAPS delegation | `In progress`: owner confirming whether anything still uses it |
