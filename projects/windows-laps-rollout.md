---
title: Windows LAPS rollout
type: project
domain: [windows, security]
org: employer
systems: [windows-laps, active-directory]
sites: [all-sites]
status: active
created: 2026-09-20
updated: 2026-11-03
sensitivity: internal
tags: [example, laps, local-admin]
related: ["[[0019-back-up-laps-passwords-to-entra-id]]", "[[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]", "[[windows-laps]]", "[[deploy-windows-laps-to-an-ou]]", "[[build-a-laps-test-lab]]", "[[2026-10-08-laps-password-not-written-for-new-ou]]", "[[security-baseline-remediation]]", "[[security-baseline-review-2026-09]]", "[[laps-encrypted-passwords-are-bound-to-a-group-sid]]", "[[2026-10-07]]", "[[2026-10-08]]"]
---

# Windows LAPS rollout

> **Example note.** Dummy data for a fictional company, "Example Co". It shows a **project hub**:
> a thin note that tracks in-flight work and links to everything else. Notice what it does *not*
> hold: the settled configuration (that moved to [[windows-laps]]), the reasons for choices (those
> are ADRs), and the steps (those are a runbook). Delete it when you start your own vault.

**Goal:** every Windows machine has a unique, rotated local admin password, readable only by one
named group.
**Status (as of 2026-11-03):** all workstation OUs covered and verified. Servers not started.

This hub answers **finding PR.AA-05** in [[security-baseline-review-2026-09]] (shared local admin
password). The finding's current state lives in [[security-baseline-remediation]], not here.

## Constraints

| Constraint | Impact |
|---|---|
| Machines are domain-joined, about half also hybrid-joined to Entra | A cloud-only backup target would miss half the estate |
| Helpdesk staff must read passwords without being Domain Admins | Needs a delegated reader group |
| Branch sites have one change window a week (Wednesday 18:00) | Phases at branches wait for that window |

## Decisions made

| ADR | Decision |
|---|---|
| [[0019-back-up-laps-passwords-to-entra-id]] | Back up to Entra ID. **Deprecated**, superseded by 0020 |
| [[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]] | Back up to on-prem AD, encrypted to one group |

## Plan

### Phase 1 — Entra ID backup pilot

> **Superseded 2026-09-30** — the pilot found half the machines are not Entra-joined, so the
> backup target changed to on-prem AD. See [[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]
> and Phase 2.

1. Enable the Entra device setting for LAPS.
2. Create an Intune policy targeting a pilot group of 5 laptops.

### Phase 2 — On-prem AD, encrypted

1. Build a lab first: [[build-a-laps-test-lab]].
2. Extend the schema, create the reader group, delegate on `OU=Workstations`.
3. Link `GPO-LAPS-Computers` to one pilot OU (`OU=Pilot`), then each workstation OU in turn using
   [[deploy-windows-laps-to-an-ou]].

### Phase 3 — Servers

1. Same runbook, `OU=Servers`, in a change window with the server owner present.

## Rollout log

The log records **what happened**. When it disagrees with the plan above, the log wins.

| Date | What happened | Evidence |
|---|---|---|
| 2026-09-22 | Chose Entra ID backup | [[0019-back-up-laps-passwords-to-entra-id]] |
| 2026-09-26 | Phase 1 pilot: 2 of 5 laptops reported "device not found" in Entra | [[2026-10-07]] has the follow-up |
| 2026-09-30 | Backup target changed to on-prem AD | [[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]] |
| 2026-10-07 | Schema extended, reader group created, GPO linked to `OU=Pilot` | [[2026-10-07]] |
| 2026-10-08 | `OU=Pilot-Branch` machines did not write passwords; fixed the same day | [[2026-10-08-laps-password-not-written-for-new-ou]] |
| 2026-10-20 | All pilot machines verified; settled config written to [[windows-laps]] | [[windows-laps]] change log |
| 2026-11-03 | `OU=Workstations` (all sites) covered and verified, 212 machines | [[windows-laps]] section 3 |

## Open items

- [ ] Phase 3: servers. Owner: infra team. Needs a change window.
- [ ] NEW-01 in [[security-baseline-remediation]]: a legacy group holds full control on
      `OU=Computers`.

## Material

| Note | Type |
|---|---|
| [[windows-laps]] | reference (as-built) |
| [[deploy-windows-laps-to-an-ou]] | runbook |
| [[build-a-laps-test-lab]] | guide |
| [[2026-10-08-laps-password-not-written-for-new-ou]] | incident |
| [[laps-encrypted-passwords-are-bound-to-a-group-sid]] | concept |
