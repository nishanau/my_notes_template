---
title: Folders encode content type; domain lives in frontmatter
type: adr
domain: [meta]
org: personal
status: active
created: 2026-09-09
updated: 2026-11-26
sensitivity: internal
tags: [taxonomy, knowledge-management]
related: ["[[conventions]]", "[[taxonomy]]", "[[0017-automated-note-checks-run-by-claude-code-hooks]]"]
supersedes: []
superseded_by: []
---

# 0001. Folders encode content type; domain lives in frontmatter

## Context

A personal knowledge base needs a filing rule that produces the same answer every time,
for both a human and an AI assistant. The failure mode of most vaults is encoding two axes
in the directory tree — `azure/runbooks/` versus `runbooks/azure/` — so every new note
triggers a filing decision with no correct answer, and the tree drifts.

Drivers:

- Notes must be retrievable years later, after the technology stack has changed.
- An AI assistant must be able to file a new note deterministically, with no judgement call.
- Mobile Obsidian and AI traversal both degrade badly with deep trees.

## Options considered

| Option | Basis | Pros | Cons |
|---|---|---|---|
| A. Content type | Diataxis (Canonical, Django, Cloudflare) | Stable across career change; maps to retrieval intent; tells an AI the contract of the file | Requires discipline about type vs domain |
| B. Technology domain | Ad hoc convention | Intuitive at first | Most notes span domains; tree churns as the stack shifts |
| C. Actionability (PARA) | Forte | Good for task capture | Notes migrate between folders constantly; poor for a long-lived reference library |

## Decision

We chose **A — content-type folders**, with technology domain as a required frontmatter field
(`domain:`) drawn from a controlled vocabulary. `projects/` and `archive/` are borrowed from PARA.

## Rationale

Content type is the axis that stays true. A runbook is a runbook whether it targets Windows Server
or Azure; the domain label can change without the note moving. It is also the axis that encodes
*how the document should be treated* — a runbook is executable steps, an ADR is a frozen decision,
a reference is lookup data — which is exactly what an AI assistant needs to know before acting.

The same principle already governs Azure resource groups (lifecycle as the hard axis, tags for
everything else) and Kubernetes namespaces versus labels.

## Consequences

- Positive: filing is deterministic. The rule is mechanical enough that a human, an AI assistant
  or a future script all reach the same destination for the same note.
- Positive: because the rule is mechanical, it stays checkable — if this vault ever outgrows
  manual discipline, a validator can be added without changing the structure or migrating notes.
- Positive: domain, system, site and status become queryable rather than structural.
- Negative: browsing "everything about Azure" requires a search or a Map of Content, not a folder click. Accepted — search is the primary retrieval path anyway.
- Negative: the controlled vocabulary in `_meta/taxonomy.md` must be maintained deliberately.
- Security: `sensitivity:` as a required field forces a conscious classification call on every note.
- Revisit when: the vault exceeds roughly 300 notes and lexical search recall degrades, at which point a semantic index over the same files should be reconsidered.
