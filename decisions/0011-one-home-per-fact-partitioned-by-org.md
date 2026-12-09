---
title: Every fact has one home per organisation; every other note links to it
type: adr
domain: [meta]
org: personal
status: active
created: 2026-09-28
updated: 2026-11-26
sensitivity: internal
tags: [knowledge-management, single-source-of-truth, portability, drift]
related: ["[[0001-content-type-folder-taxonomy]]", "[[0002-org-scope-frontmatter-field]]", "[[conventions]]", "[[taxonomy]]", "[[0017-automated-note-checks-run-by-claude-code-hooks]]"]
supersedes: []
superseded_by: []
---

# 0011. Every fact has one home per organisation; every other note links to it

## Context

A consistency audit of the vault on 2026-09-28 — prompted by a plan that had quietly gone out of
date while three projects ran in parallel — found the same small set of causes behind almost every
contradiction:

| Cause | Example found |
|---|---|
| The same status restated in several notes | One tool's removal state appeared in five notes with three different values |
| A plan describing intent, never reconciled with what was built | An OU design described as built in four notes; it never was |
| A supersession recorded in one place while the old content ran through many | "Sections 3–4 superseded" — the superseded design ran through twelve sections |
| A journal written mid-day and never finished | The afternoon's work missing, and its "blocked" items contradicted by other notes |
| One project borrowing another's ID with a different meaning | A decision ID reused for a different control on a different credential |
| `updated:` bumped by link fixes | Stale content looking freshly maintained |

Separately, the vault must survive a change of employer — the reason `org:` exists
([[0002-org-scope-frontmatter-field]]). Any accuracy scheme has to keep working when a second
organisation's notes arrive, and when the first organisation's notes are removed.

Nothing in the vault is enforced automatically, by design ([[0001-content-type-folder-taxonomy]]).

## Options considered

| Option | Pros | Cons | Cost / effort |
|---|---|---|---|
| A. Periodic audit only | No change to how notes are written | Finds drift only after someone has read the wrong copy and acted on it | Recurring, token-heavy |
| B. One home per fact type, per organisation; everything else links; write-time checks; supersession banners; dated status lines | Removes the second copy instead of chasing it; `org:` partitions it cleanly; portable knowledge gets an explicit home | More link-hopping to read status; relies on discipline at every write | One-off contract change, small per-write cost |
| C. Automated validator or CI | Mechanical enforcement | Contradicts the no-automation design of the vault; cannot detect semantic contradictions anyway | High |
| D. Keep writing as before | Nothing to learn | The audit shows where that leads | None now, compounding later |

## Decision

We chose **B**, recorded as the "Where each fact lives" section of the vault contract (CLAUDE.md
section 2), with supporting rules in sections 3, 5, 7 and 9.

## Rationale

The model is DNS rather than hosts files. One authoritative zone per name, with every resolver
pointing at it, can only be wrong in one place. Hand-edited copies on every machine drift
independently, and the copy that is wrong is whichever one you happened to read. A restated status
line is a hosts-file entry.

Auditing alone (A) was rejected because it detects drift after the damage — at 2am during an
outage, the wrong copy is the one being read. Removing the second copy prevents the drift from
existing. An audit remains useful as a backstop, not as the mechanism.

Partitioning by `org:` answers the portability requirement directly. Each organisation gets its own
homes, so no organisation's facts leak into another's notes. **Mechanisms get exactly one home —
`concepts/` with `org: none`** — because anything scoped to an employer stays behind on departure.
The audit found hard-won understanding living only in journals, hubs and runbooks, all of which
would have been lost. The one-way link rule and the leave test make that boundary checkable rather
than a matter of judgement.

## Consequences

- Positive: status has one place to update and one place to read. Contradictions become visible as
  broken or missing links rather than as silently diverging text.
- Positive: the portable layer becomes structural. What travels with me is exactly
  `org: none`, and the leave test can confirm it stands alone.
- Negative / accepted: reading status now means following a link. That is the price of there being
  only one copy that can be wrong.
- Negative / accepted: `updated:` no longer signals freshness, so status lines carry their own
  `as of` date.
- Negative: identical homes per organisation make the filename collision that
  [[0002-org-scope-frontmatter-field]] deferred a certainty rather than a possibility — a second
  employer will want its own remediation tracker. That ADR's revisit trigger (c) now fires on the
  arrival of the second organisation, not on the first accidental collision.
- Security: none directly. It does make the set of notes that must stay behind with an employer
  explicit.
- Revisit when: a second organisation's notes arrive; the leave test fails; or a later audit shows
  drift persisting despite these rules — which would argue for a periodic `/vault-audit` routine as
  well.
