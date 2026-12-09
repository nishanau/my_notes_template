---
title: Settled facts move from project hubs to reference notes when their component is verified
type: adr
domain: [meta]
org: personal
status: active
created: 2026-09-28
updated: 2026-09-28
sensitivity: internal
tags: [knowledge-management, single-source-of-truth, lifecycle, reference]
related: ["[[0011-one-home-per-fact-partitioned-by-org]]", "[[conventions]]"]
supersedes: []
superseded_by: []
---

# 0012. Settled facts move from project hubs to reference notes when their component is verified

## Context

[[0011-one-home-per-fact-partitioned-by-org]] gave each fact type one home. As-built facts live in
`reference/`, and work in progress lives in the project hub's rollout log. It did not say what
happens to a fact that is **both**. "This GPO applies to these six workstations" is progress while
the rollout runs and plain configuration once it finishes.

What that gap had produced by 2026-09-28:

- `reference/` held exactly one live as-built note. Every other settled fact about the directory,
  local admin passwords, service accounts and Group Policy lived in hubs and runbooks.
- A runbook's settings table doubled as the only record of what a GPO holds. A change made in GPMC
  had no obvious note to update.
- A hub's "verified environment facts" table was a pre-change snapshot that still read as current
  weeks after the values in it had changed.
- No note owned the question "which GPO sets this logon right", which is how a possible deny-list
  collision went unnoticed.

## Options considered

| Option | Pros | Cons | Cost / effort |
|---|---|---|---|
| A. The hub holds everything; migrate to `reference/` when the project closes | One migration per project | Projects do not reliably close — one project's final phase is deferred indefinitely, so its facts would never arrive | Low, but deferred forever |
| B. `reference/` holds progress too | Always one note per system | `reference/` turns into a change log, and "what is configured" is buried under "what happened" | Low |
| C. Hand each fact over **per component, on verification** | Facts arrive as soon as they are settled; the hub keeps only what is still moving | One extra write each time a component is verified | Small and continuous |

## Decision

We chose **C**. Five rules go with it, recorded in the vault contract (CLAUDE.md section 2, check 10):
- the tie-break test;
- verification as the trigger;
- a close gate on archiving a hub;
- one reference note per system;
- runbooks link to the settings they apply rather than copying them.

## Rationale

The trigger is an **event** — a component being verified — not a judgement about whether a fact
has become "worth moving". This vault is enforced by discipline alone, and rules that fire on
judgement erode first, while an event rule can be checked. It also costs least at that moment,
because the facts are in hand and freshly verified.

Option A was rejected on the evidence of this vault: its longest-running project has a deferred
phase with no end date. Option B was rejected because a reference note's value is answering "what
is true now" at a glance. Mixing in progress makes it a second rollout log.

**One note per system rather than per project** keeps the home stable. Several projects change the
same system — two separate projects may both edit Group Policy. A per-project note would scatter one
system's facts across every project that touched it.

**Runbooks link to settings.** The cost is one extra click while executing, against two copies of
the same value drifting apart. The command syntax and the traps stay in the runbook, where the
failures they prevent occur.

## Consequences

- Positive: one note answers "what is configured right now" per system, and each row says when it
  was last confirmed.
- Positive: the one hub and reference pair that already worked is now the rule rather than the
  exception.
- Negative / accepted: a runbook no longer shows its settings inline.
- Negative / accepted: reference notes built from project records start with gaps — link targets,
  filters and names nobody recorded. They say so explicitly rather than guessing, and stay
  `draft` until the gaps are filled from a real export.
- Applied 2026-09-28: four reference notes were created from existing notes, and the restated
  values in the related runbooks and hubs were replaced with links.
- Revisit when: reference notes keep drifting from live configuration — an argument for
  generating them from exports instead of writing them by hand — or a hub is archived with facts
  still stranded in it.
