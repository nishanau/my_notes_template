---
title: Back up Windows LAPS passwords to on-prem AD, encrypted to one reader group
type: adr
domain: [windows, security]
org: employer
systems: [windows-laps, active-directory]
status: active
created: 2026-09-30
updated: 2026-09-30
sensitivity: internal
tags: [example, laps]
related: ["[[windows-laps-rollout]]", "[[windows-laps]]", "[[laps-encrypted-passwords-are-bound-to-a-group-sid]]"]
supersedes: ["[[0019-back-up-laps-passwords-to-entra-id]]"]
superseded_by: []
---

# 0020. Back up Windows LAPS passwords to on-prem AD, encrypted to one reader group

Status and date live in the frontmatter above — do not restate them here.

> **Example note.** Dummy data. This is the ADR that **supersedes** 0019. Note the `supersedes:`
> key above and the matching `superseded_by:` on 0019. ADRs record *why*; the resulting settings
> live in [[windows-laps]], and the steps in [[deploy-windows-laps-to-an-ou]].

## Context

The Phase 1 pilot in [[windows-laps-rollout]] found 2 of 5 laptops were not in Entra at all. The
asset list had them as hybrid-joined, but their sync had been broken for months. A read of all
devices showed about half the estate is domain-joined only.
[[0019-back-up-laps-passwords-to-entra-id]] rested on that asset list.

## Options considered

| Option | Pros | Cons | Cost / effort |
|---|---|---|---|
| A. Entra ID, after fixing hybrid join everywhere | One portal | Blocks LAPS on a separate, larger project | High |
| B. On-prem AD, plain text attribute | Simple | Anyone with "read all properties" on the computer object can read it | Medium |
| C. On-prem AD, encrypted to one group | Only the named group can decrypt; covers every domain-joined machine | Encryption needs a 2016+ domain functional level; the group must never be deleted and recreated | Medium |

## Decision

We chose **C, on-prem AD with encryption**, decryptable only by `GG-LAPS-Readers`.

## Rationale

It covers the whole estate now, without waiting on hybrid join. Encryption narrows who can read a
password from "anyone with broad read on computer objects" to one group. The domain functional
level was already 2016.

## Consequences

- Positive: one control covers every domain-joined machine.
- Negative / accepted risk: deleting and recreating `GG-LAPS-Readers` makes every stored password
  unreadable. Why: [[laps-encrypted-passwords-are-bound-to-a-group-sid]]. The group is protected
  from accidental deletion.
- Security implications: password reads must be audited in AD (SACL plus DC audit policy).
- Revisit when: hybrid join is healthy across the estate, if a single cloud portal is wanted.
