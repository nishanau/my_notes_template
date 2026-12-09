---
title: Deploy Windows LAPS to an OU
type: runbook
domain: [windows, security]
org: employer
systems: [windows-laps, active-directory]
sites: [all-sites]
status: verified
created: 2026-10-09
updated: 2026-10-20
review_by: 2027-04-20
sensitivity: internal
tags: [example, laps, gpo, delegation]
related: ["[[windows-laps]]", "[[windows-laps-rollout]]", "[[2026-10-08-laps-password-not-written-for-new-ou]]", "[[laps-encrypted-passwords-are-bound-to-a-group-sid]]"]
---

# Deploy Windows LAPS to an OU

> **Example note.** Dummy data. A **runbook** is a procedure you will run again, proven end to end
> (`status: verified` only after a real run). It must have Prerequisites, a numbered Procedure,
> Verification and Rollback, and a `review_by` date. It opens with a flow diagram because it has a
> branch (see `.claude/rules/contract-flow-diagrams.md`). It holds the **commands and their
> traps**; the **values** (group names, GPO settings) live in [[windows-laps]] and are linked, not
> copied.

**Purpose:** bring one more OU of computers under Windows LAPS. Run once per OU.

```mermaid
flowchart TD
  A[Check prerequisites] --> B{OU inheritance blocked?}
  B -->|Yes| C[Grant SELF permission on this OU directly]
  B -->|No| D[Confirm inherited SELF and reader rights]
  C --> E[Link GPO-LAPS-Computers to the OU]
  D --> E
  E --> F[Force policy on one machine and read its password]
  F -->|fails| R[Rollback: remove the GPO link]
  F -->|works| G[Wait one refresh cycle, verify every machine]
  G --> H[Record the OU in windows-laps section 3]
```

Every step is reversible: unlinking the GPO stops LAPS managing the machines, and the old local
account is untouched until the managed account is in use.

## Prerequisites

| # | Requirement | Check |
|---|---|---|
| 1 | Rights to link GPOs and edit ACLs on the target OU | You can open the OU's Security tab in ADUC with Advanced Features on |
| 2 | LAPS PowerShell module (built into Windows 11 and Server 2019+ with current updates) | `Get-Command -Module LAPS` lists `Get-LapsADPassword` |
| 3 | Schema already extended and reader group exists | [[windows-laps]] section 2 |
| 4 | Change window agreed for branch sites | Wednesday 18:00 (see [[windows-laps-rollout]] constraints) |

> Credentials: none needed beyond your own admin account. If a break-glass account is used, it is a
> pointer only: `Example Co/AD break-glass` in the password manager. Never inline.

## Procedure

1. Note the OU's distinguished name, e.g. `OU=Branch-South,OU=Workstations,OU=Computers,DC=corp,DC=example,DC=com`.
2. **Check whether the OU blocks inheritance.** This is the trap from
   [[2026-10-08-laps-password-not-written-for-new-ou]]:
   ```powershell
   (Get-Acl "AD:OU=Branch-South,OU=Workstations,OU=Computers,DC=corp,DC=example,DC=com").AreAccessRulesProtected
   ```
   - `True`: inheritance is blocked. Run step 3.
   - `False`: skip to step 4.
3. Grant the machines permission to write their own passwords on this OU:
   ```powershell
   Set-LapsADComputerSelfPermission -Identity "OU=Branch-South,OU=Workstations,OU=Computers,DC=corp,DC=example,DC=com"
   Set-LapsADReadPasswordPermission -Identity "OU=Branch-South,OU=Workstations,OU=Computers,DC=corp,DC=example,DC=com" -AllowedPrincipals "CORP\GG-LAPS-Readers"
   ```
4. Confirm the reader group has the extended rights:
   ```powershell
   Find-LapsADExtendedRights -Identity "OU=Branch-South,OU=Workstations,OU=Computers,DC=corp,DC=example,DC=com"
   ```
   The reader group from [[windows-laps]] section 2 must be listed.
5. Link `GPO-LAPS-Computers` to the OU (Group Policy Management, right-click the OU, *Link an
   Existing GPO*). Do not set it Enforced.
6. On one machine in the OU, force processing:
   ```powershell
   gpupdate /force
   Invoke-LapsPolicyProcessing
   ```
7. From an admin workstation, as a member of the reader group:
   ```powershell
   Get-LapsADPassword -Identity WS-BS-001 -AsPlainText
   ```

## Verification

| # | Test | Pass criteria |
|---|---|---|
| 1 | Step 7 on the test machine | Returns a password and an expiry date |
| 2 | After one GPO refresh cycle (about 90 minutes), list machines with no password | `Get-ADComputer -SearchBase "<OU DN>" -Filter * -Properties msLAPS-PasswordExpirationTime \| Where-Object { -not $_.'msLAPS-PasswordExpirationTime' }` returns nothing (offline machines excepted) |
| 3 | A non-member tries step 7 | Access denied |

## Rollback

1. Remove the GPO link from the OU. LAPS stops rotating on the next refresh.
2. The last password stays valid and readable. Reset it with `Reset-LapsPassword` on the machine if
   it should not be known.

## Notes

- Known failure modes: blocked inheritance (step 2); machine offline during the window (it picks
  the policy up at next start).
- Which OUs are done is **not** recorded here: that is rollout state, and its one home is the
  rollout log in [[windows-laps-rollout]] (and, once settled, [[windows-laps]] section 3).
