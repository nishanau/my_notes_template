---
title: Split the vault contract by when each rule is needed — an always-loaded core plus path-scoped rules
type: adr
domain: [meta]
org: personal
status: active
created: 2026-09-28
updated: 2026-09-28
sensitivity: internal
tags: [vault-contract, claude-code, context-budget]
related: ["[[0011-one-home-per-fact-partitioned-by-org]]", "[[0012-settled-facts-move-to-reference-on-verification]]"]
supersedes: []
superseded_by: []
---

# 0013. Split the vault contract by when each rule is needed

## Context

`CLAUDE.md` is the vault's only enforcement layer. There is no CI, validator or hook, so how
reliably its rules are followed *is* the vault's integrity. Claude Code loads the whole file into
every session.

What stood against that on 2026-09-28:

- The file was **323 lines**. Anthropic's Claude Code memory docs: *"target under 200 lines per
  CLAUDE.md file. Longer files consume more context and reduce adherence."*
- Every rule loaded with equal weight in every session. Rules for rare situations — editing a frozen
  record, bannering an overtaken hub section, drawing a runbook's flow diagram — sat among the
  rules every write needs, and the rare ones are the ones that get missed.
- The file was growing: sections 2 and 8 gained 16 lines that day. Every new rule defaulted to it.
- Section 5 mixed two kinds of rule under one heading: **prohibitions** (ADRs are append-only),
  needed before anything is touched, and **edit procedures** (which frontmatter changes count as
  envelope), needed only while changing a frozen note.

Claude Code offers **path-scoped rules**: files in `.claude/rules/` whose `paths:` globs make them
load only when Claude reads a matching file. The load trigger was measured before this decision
(probe results from the original vault's contract-split project, 2026-09-28):

| Access path | Loads a path-scoped rule? |
|---|---|
| Read tool, file in the glob (including two folders deep) | Yes |
| Read tool, file outside the glob | No |
| Bash (`head`) on a file in the glob | **No** |
| Grep inside the glob | **No** |

## Options considered

| Option | Pros | Cons | Cost / effort |
|---|---|---|---|
| A. Leave as is | No work | Dilution stays, and nothing stops the file growing | None |
| B. Compress in place | One file, no new mechanism | A one-off cut, to about 290 lines; the next rule is appended again | Low |
| C. Split into `@import`ed files | Tidier source | Imported files still load at launch — no context saved, dilution unchanged | Low |
| D. Move situational rules into skills | Load only when relevant | A skill loads when invoked, or when Claude judges it relevant to the prompt. A rule that must be obeyed cannot depend on that judgement | Medium |
| E. Always-loaded core + path-scoped rule files + a placement test | Situational rules load when the file they govern is read; the placement test gives future rules a criterion | The trigger is the Read tool only, so new files, shell access and edits after `/compact` miss the rule files | Medium, one-off |

## Decision

We chose **E**:

- **Core (`CLAUDE.md`)** keeps every rule that every write needs, and every rule that must hold
  before any matching file has been read: anything that **creates a file** (a new ADR's
  `supersedes:`, a re-baselined assessment) or **fires on work elsewhere** (the remediation tracker
  trigger; marking an overtaken hub section or journal line). All prohibitions stay in the core.
- **Three rule files** carry the edit procedures:

  | File | Loads on reading | Carries |
  |---|---|---|
  | `contract-frozen-records.md` | `decisions/`, `incidents/`, `archive/`, `reference/security/` | Envelope edits; the dated-assessment explanation; permitted assessment edits |
  | `contract-overtaken-content.md` | `projects/`, `runbooks/`, `guides/`, `journal/` | Supersession banner format; journal append-and-annotate |
  | `contract-flow-diagrams.md` | `runbooks/`, `guides/` | When and how a runbook or guide opens with a flow diagram |

- **Section 1** gains:
  - a **placement test** — a rule that must hold before any file is read goes in the core; a rule
    about changing existing notes in particular folders goes in `.claude/rules/`;
  - a **Read-before-change** rule — read a note with the Read tool, change it with Edit or Write,
    never run shell commands on notes, and Read again after `/compact`;
  - an exemption: dot-folders are tool configuration, outside the folder rule and sections 3-4.
- **Section numbers and the section 2 subsection names do not change.**

## Rationale

**Sort by when a rule is needed, not by topic.** Section 5's prohibitions and its edit procedures
share a topic but not a moment. Splitting along the moment lets each rule arrive when it applies,
next to the file it governs, instead of sitting in every session's opening context.

**Path-scoped rules over skills (D), because they are passive.** The harness loads a rule on a
mechanical trigger. A skill depends on Claude deciding it is relevant — the same attention failure
this decision exists to reduce.

**The Read trigger is enough for edits.** The Edit tool refuses to change a file it has not read, so
a folder's rule has loaded before any Edit lands (measured: P2, P3). The same trigger fails for new
files, shell access (P5, P6) and after compaction. So the prohibitions stay in the core, and a missed
rule file only ever costs *procedure detail*. That is the safe failure direction: without the
envelope rule, Claude declines an edit it was allowed to make, rather than making one it was not.

**Shell commands on notes are banned** because P5 showed a `head` on an ADR arrives without the ADR's
rules. Claude Code's auto mode prefers shell reads and `sed` edits for small changes, so without
the ban the most convenient path would also be the unguarded one.

**The placement test is the lasting gain.** Option B trims once; the file regrows because each new
rule defaults to it. The test turns placement into a decision with a checkable criterion.

**Section numbers stay stable** because frozen notes cite them. A dated security assessment
and two journals cite "CLAUDE.md section 5", and none of them may be edited. Renumbering would
silently break every such citation.

**About 265 lines, not under 200.** Reaching 200 would mean moving rules that every write or every
new file needs — trading dilution for rules that never load.

## Consequences

- Positive: rules for frozen records, overtaken content and flow diagrams load when a note they
  govern is read, not in every session.
- Positive: a new rule has a placement criterion instead of a default.
- Negative / accepted: notes can no longer be read or edited with shell commands. Doing so bypasses
  the folder's rules.
- Negative / accepted: after `/compact`, a rule file stays unloaded until the next Read of a matching
  note — covered by the re-read rule, which is a discipline rather than a guarantee.
- Negative / accepted: the contract is now four files, and Obsidian hides `.claude/`, so the rule
  files are invisible in the vault UI. `CLAUDE.md` names each one.
- Negative / accepted: the core stays above Anthropic's 200-line guidance.
- Revisit when:
  - Claude Code changes how rules load — re-run the probe in the table above (Read, Bash
    and Grep on a file inside and outside a rule's glob) after an upgrade that mentions rules or memory;
  - a moved rule is found to have been missed in practice;
  - the core grows past 300 lines again despite the placement test.
