---
title: Back up Windows LAPS passwords to Entra ID
type: adr
domain: [windows, m365, security]
org: employer
systems: [windows-laps, entra-id, intune]
status: deprecated
created: 2026-09-22
updated: 2026-09-30
sensitivity: internal
tags: [example, laps]
related: ["[[windows-laps-rollout]]", "[[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]"]
supersedes: []
superseded_by: ["[[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]"]
---

# 0019. Back up Windows LAPS passwords to Entra ID

Status and date live in the frontmatter above — do not restate them here.

> **Example note.** Dummy data. This ADR shows what a **superseded decision** looks like. Its body
> was never rewritten when the decision changed: instead, [[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]]
> was written, and this note only gained `status: deprecated` and `superseded_by:` (the
> "envelope", see `.claude/rules/contract-frozen-records.md`). A reader can still see what was
> believed on 2026-09-22 and why.

## Context

Finding PR.AA-05 in [[security-baseline-review-2026-09]]: every workstation shares one local admin
password. Windows LAPS is built into supported Windows versions and can back passwords up to
either Entra ID or on-prem Active Directory.

## Options considered

| Option | Pros | Cons | Cost / effort |
|---|---|---|---|
| A. Entra ID backup | No schema change; readable from the Entra portal anywhere | Only works for Entra-joined or hybrid-joined devices | Low |
| B. On-prem AD backup | Works for every domain-joined machine | Schema extension; readers need AD tooling | Medium |

## Decision

We chose **A, Entra ID backup**.

## Rationale

The asset list showed all workstations as hybrid-joined, so Entra covered the estate with no
schema change.

## Consequences

- Positive: no change to AD.
- Negative / accepted risk: depends on the asset list being right about join state.
- Security implications: password reads are logged in Entra audit logs.
- Revisit when: a device turns out not to be Entra-joined.
