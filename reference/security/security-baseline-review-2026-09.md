---
title: Security baseline review, September 2026 (NIST CSF 2.0)
type: reference
domain: [security]
org: employer
systems: [active-directory, windows-laps, m365, backup]
sites: [all-sites]
status: active
created: 2026-09-15
updated: 2026-09-15
sensitivity: confidential
tags: [example, nist-csf, assessment, dated-assessment]
related: ["[[security-baseline-remediation]]", "[[windows-laps-rollout]]"]
---

# Security baseline review, September 2026

> **Example note.** Dummy data. A **dated assessment** is point-in-time evidence: what was true on
> 2026-09-15. Its findings are **never edited** as fixes land, even when they become wrong. Current
> state lives in [[security-baseline-remediation]], joined to this note by finding ID. Next year's
> review goes in a new file, and this one gets `status: deprecated` and `superseded_by:`. Rules:
> `CLAUDE.md` section 5 and `.claude/rules/contract-frozen-records.md`.

**Assessed:** 2026-09-15, against NIST CSF 2.0, by desk review and read-only queries.

| ID | CSF | Current state (2026-09-15) | Gap | Risk | Recommendation |
|---|---|---|---|---|---|
| PR.AA-05 | PR.AA | All workstations share one local admin password | Compromise of one machine gives admin on all | High | Deploy Windows LAPS |
| PR.AA-01 | PR.AA | 9 accounts in Domain Admins, 4 used daily | Excess standing privilege | High | Reduce to named admin accounts used only for admin work |
| DE.CM-01 | DE.CM | DC audit policy logs logons only | Directory changes are not logged | Medium | Enable Directory Service Access and Changes auditing |
| PR.DS-11 | PR.DS | Backups run nightly; no restore test on record | Restore not proven | Medium | Quarterly restore test, recorded |
| GV.PO-01 | GV.PO | No written incident response plan | Response depends on who is on shift | Medium | Write and test an IR plan |
