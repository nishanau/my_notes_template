---
title: LAPS passwords not written to AD for machines in a new OU
type: incident
domain: [windows, security]
org: employer
systems: [windows-laps, active-directory]
sites: [branch-north]
status: verified
created: 2026-10-08
updated: 2026-10-09
sensitivity: internal
tags: [example, laps, delegation]
related: ["[[windows-laps-rollout]]", "[[deploy-windows-laps-to-an-ou]]", "[[windows-laps]]", "[[2026-10-08]]"]
---

# 2026-10-08 — LAPS passwords not written to AD for machines in a new OU

> **Example note.** Dummy data. An **incident** records something that broke. It is frozen once
> `status: verified`: a later correction goes in a new note. Because the fix was reusable, it also
> spawned a runbook step (see the last section), which is the "rule 2 beats rule 3" case in
> `CLAUDE.md` section 2.

| Field | Value |
|---|---|
| Detected | 2026-10-08 09:40 |
| Resolved | 2026-10-08 14:15 |
| Duration | 4.5 hours (no user impact) |
| Severity | Low |
| Services affected | LAPS password backup |
| Sites affected | branch-north |

## Symptom

`Get-LapsADPassword` returned nothing for the 6 machines in `OU=Pilot-Branch`. The 8 machines in
`OU=Pilot` worked. The `Microsoft-Windows-LAPS/Operational` event log on an affected machine
showed an "access denied" error when the machine tried to write to its own computer object.

## Timeline

| Time | Event |
|---|---|
| 09:40 | Helpdesk reports no password for `WS-BN-004` |
| 10:15 | "Access denied" error found in the LAPS event log on `WS-BN-004` |
| 11:30 | `OU=Pilot-Branch` found to have inheritance **blocked** on its ACL |
| 14:00 | `Set-LapsADComputerSelfPermission` run on `OU=Pilot-Branch` |
| 14:15 | `Invoke-LapsPolicyProcessing` on `WS-BN-004`; password readable |

## Root cause

LAPS needs each machine to write its own password attribute (the `SELF` permission). That was
granted on `OU=Workstations` and inherited by child OUs. `OU=Pilot-Branch` had been created years
earlier with ACL inheritance blocked, so the grant never reached it.

## Resolution

Granted the `SELF` permission directly on `OU=Pilot-Branch`.

## Known error

None. Any OU with blocked inheritance needs its own grant; the runbook now checks for this.

## Follow-up actions

| # | Action | Owner | Status |
|---|---|---|---|
| 1 | Add an inheritance check to the runbook | infra | Done 2026-10-09 |
| 2 | List every OU under `OU=Computers` with blocked inheritance | infra | Done 2026-10-09: none other |

## Runbook spawned

[[deploy-windows-laps-to-an-ou]], step 2.
