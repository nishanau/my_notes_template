---
title: Windows LAPS — as-built configuration
type: reference
domain: [windows, security]
org: employer
systems: [windows-laps, active-directory]
sites: [all-sites]
status: active
created: 2026-10-20
updated: 2026-11-03
sensitivity: internal
tags: [example, laps, as-built]
related: ["[[windows-laps-rollout]]", "[[deploy-windows-laps-to-an-ou]]", "[[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]", "[[laps-encrypted-passwords-are-bound-to-a-group-sid]]", "[[security-baseline-remediation]]"]
---

# Windows LAPS — as-built configuration

> **Example note.** Dummy data. A **reference** note holds facts you look up: what the environment
> *is*. There is one per system (not per project), and every row says when it was last confirmed.
> This note was created on 2026-10-20, the day the pilot was verified, because that is the trigger
> for settled facts to move here from the project hub (`CLAUDE.md` section 2, "When a fact moves to
> `reference/`").

**Scope:** how LAPS is configured and which machines it covers. Not here: why (see
[[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]), how to extend it (see
[[deploy-windows-laps-to-an-ou]]), or rollout progress (see [[windows-laps-rollout]]).

## 1. Policy — `GPO-LAPS-Computers`

*Computer Configuration > Policies > Administrative Templates > System > LAPS*

| Setting | Value | Confirmed |
|---|---|---|
| Configure password backup directory | Active Directory | 2026-10-20, GPO report |
| Configure automatic account management | Enabled: new account `lapsadmin`, built-in Administrator not used | 2026-10-20 |
| Enable password encryption | Enabled | 2026-10-20 |
| Configure authorized password decryptor | `CORP\GG-LAPS-Readers` | 2026-10-20 |
| Password length | 20 | 2026-10-20 |
| Password age (days) | 30 | 2026-10-20 |
| Post-authentication actions | Reset password and log off the managed account, after 8 hours | 2026-10-20 |

## 2. Directory objects

| Object | Value | Confirmed |
|---|---|---|
| Reader and decryptor group | `GG-LAPS-Readers`, SID `S-1-5-21-1111111111-2222222222-3333333333-1105`, protected from accidental deletion | 2026-10-07 |
| Schema | Extended with `Update-LapsADSchema` | 2026-10-07 |
| SELF permission | Granted on `OU=Workstations` (inherited) and directly on `OU=Pilot-Branch` (inheritance blocked there) | 2026-10-08 |

**Why the group's SID is recorded:** every stored password is encrypted to it. Recreating the
group, even with the same name, makes every password unreadable. Mechanism:
[[laps-encrypted-passwords-are-bound-to-a-group-sid]].

## 3. Coverage

| OU | Machines | Confirmed |
|---|---|---|
| `OU=Pilot` | 8 | 2026-10-20 |
| `OU=Pilot-Branch` | 6 | 2026-10-20 |
| `OU=Workstations` (all sites) | 212 | 2026-11-03 |
| `OU=Servers` | Not covered | 2026-11-03 |

## Source of truth

The live GPO (Group Policy Management, `GPO-LAPS-Computers`, *Settings* tab) and the OU ACLs. If
this note and the live system disagree, the live system wins; correct this note and the change log.

## Change log

| Date | Change | By |
|---|---|---|
| 2026-10-20 | Created from the verified pilot config in [[windows-laps-rollout]] | infra |
| 2026-11-03 | `OU=Workstations` added to coverage | infra |
