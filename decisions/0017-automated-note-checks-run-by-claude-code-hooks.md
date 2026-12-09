---
title: Mechanical note checks run as Claude Code hooks after a false "no validator by design" premise
type: adr
domain: [meta]
org: personal
systems: [claude-code]
status: active
created: 2026-11-26
updated: 2026-11-27
sensitivity: internal
tags: [knowledge-management, validation, automation, hooks]
related: ["[[0001-content-type-folder-taxonomy]]", "[[0011-one-home-per-fact-partitioned-by-org]]", "[[taxonomy]]", "[[0018-workflow-flow-notes-checked-for-drift]]"]
supersedes: []
superseded_by: []
---

# 0017. Mechanical note checks run as Claude Code hooks after a false "no validator by design" premise

Status and date live in the frontmatter above — do not restate them here.

> **Template note:** the hooks this decision describes live in the original author's global
> `~/.claude` configuration and are not included in this template. The decision is kept as the
> reasoning for which checks are worth automating if you build your own.

## Context

The vault contract opened with "There is no CI, no validator and no pre-commit hook — by design."
Traced back on 2026-11-26, no decision says that:

```mermaid
flowchart TD
    A["0001 (2026-09-09): if the vault outgrows manual discipline,<br/>a validator can be added"]
    B["0011 (2026-09-28): restates it as nothing enforced automatically, by design;<br/>rejects option C as contradicting the no-automation design,<br/>and because it cannot detect semantic contradictions"]
    C["CLAUDE.md intro: no CI, no validator, no pre-commit hook, by design"]
    A --> B --> C
```

0001 named the trigger for adding a validator; it never ruled one out. 0011's second reason is
true, but it covers only section 9 items 6-10 (links, restatements, findings, portability,
settled facts). Items 1-4 are mechanical: folder against `type:`, required keys and taxonomy
values, filename pattern and uniqueness, `updated:` bumped. A script decides those the same way
every time.

Constraints that shape the choice:

- Claude makes most writes, from this repo and from others (`/fact`, the daily journal).
- The phone client (GitSync) commits and pushes unattended.
- The contract's own evidence: the 0011 audit found drift that discipline alone let through, and
  section 9 is checked by the same agent that wrote the note.

## Options considered

| Option | Pros | Cons | Cost / effort |
|---|---|---|---|
| A. Keep self-checking (section 9 by Claude) | No tooling | The writer is the checker; a broken rule stays broken until a human notices | None |
| B. A checker script run by hand | Simple; no per-write cost | Runs only when remembered. `/retro`, the same kind of manual step, ran in 3 of about 120 sessions | Low |
| C. A checker run by a Claude Code hook after every note write, plus a few blockers before risky writes | Fires at the moment of the write, from any project; the finding reaches Claude while it can still fix it | Sees only Claude's writes, not Obsidian or phone edits; a small cost on every Edit/Write | Medium |
| D. Git pre-commit hook or CI | Catches every commit in principle | GitSync commits from the phone without running local hooks; CI reports after the push, when a secret is already in history | Medium, plus a runner |

## Decision

We chose **C**. Hooks registered in the global `~/.claude/settings.json`, guarded by the vault
path, so writes made from other projects are checked too:

- **After each note write** (feedback, live at once): section 9 items 1-4, a warning on secret
  patterns (token prefixes, private-key headers), new notes at `status: draft`, runbook headings,
  no section sign, dated status lines.
- **Before risky writes** (blockers, record-only for 14 days, then promoted on the log's
  evidence): edits under `archive/`, a new top-level folder, a filename that breaks the pattern or
  collides (including `archive/`), changes to a frozen record beyond the envelope rule, shell writes
  to notes, writing before a fetch, a commit message outside Conventional Commits.

`_inbox/`, `todo.md`, `current-projects.md`, `attachments/` and dot-folders are exempt, as the
contract already exempts them.

## Rationale

The checks a script can make are the ones a tired writer gets wrong most often, and they have one
right answer. That is the class of rule worth automating. Judgment stays with Claude: whether a
fact is restated, whether a note is in the right folder for its meaning, whether understanding
belongs in a concept. The split mirrors network change control: a syntax and policy check runs on
every config push, and a human still reviews the design.

C beats B because a check that depends on remembering behaves like `/retro`, which was rarely run.
C beats D because the phone commits unattended and would bypass a pre-commit hook, and CI reports
too late for secrets. Blockers start in record-only mode because a wrong blocker stops real work:
the SQL write hook made about 25 false blocks before its fix. Feedback checks never block, so a
false positive costs one line.

## Consequences

- Positive: the mechanical rules hold on every write Claude makes, from any project, and the
  contract stops claiming a design decision that was never made.
- Positive: blocker decisions are logged (rule id and an input hash, never note text) in
  `~/.claude/state/hook-log.jsonl`, so promotion after 14 days rests on evidence.
- Negative / accepted risk: edits made in Obsidian or on the phone are not checked. Section 9 still
  applies to anyone writing.
- Negative / accepted risk: the checker reads `_meta/taxonomy.md` at runtime so the vocabulary has
  one home, but a change to section 9's rules needs a matching change to the checker.
- 0011's decision B stands. Only its rejection of option C is overtaken, so 0011 is linked, not
  superseded. Its point about semantic contradictions stands: items 5-10 stay with Claude.
- Security implications: the secret warning is a backstop. Section 6 still governs, and a pattern
  match never proves a note is clean.
- Revisit when: the 14-day record shows a blocker misfiring; section 9 changes; or most writes stop
  coming through Claude.
