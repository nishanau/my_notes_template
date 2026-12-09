# Contract for AI assistants working in this repository

Read this file before any read or write in this repo.

There is no CI and no pre-commit hook: the phone client commits and pushes unattended, so neither
would see its writes. [[0017-automated-note-checks-run-by-claude-code-hooks]] describes Claude Code
hooks that check section 9 items 1-4 after each note write; those hooks are **not part of this
repository**. Unless the owner of this vault has installed equivalent hooks, nothing checks a
write automatically, so **you are the enforcement layer.**
A rule broken here stays broken until a human notices, so treat section 9 as mandatory rather
than advisory.

To orient yourself in the vault, list the tree and read frontmatter directly, for example:

```bash
grep -r --include='*.md' -m1 -A9 '^---$' . | grep -E 'title:|type:|domain:|status:'
```

---

## 1. What this repo is

A personal professional knowledge hub. Obsidian vault, versioned in git.
Folders encode **one axis only: content type**. Technology domain lives in frontmatter (`domain:`), never in a top-level folder.

Never create a top-level folder. The set below is fixed.

`_inbox/` `_meta/` `archive/` `attachments/` `concepts/` `decisions/` `guides/` `incidents/`
`journal/` `projects/` `reference/` `runbooks/`

Dot-folders (`.obsidian/`, `.claude/`) hold tool configuration, not notes. They sit outside the
folder rule, and sections 3 and 4 do not apply to them.

### Where rules live

- **This file loads in every session; a `.claude/rules/` file loads only when a note it covers is
  read** ([[0013-split-vault-contract-by-when-rules-are-needed]]). A new rule that must hold before
  any file is read — for a new note, or triggered by work elsewhere — goes here. A rule about
  changing existing notes in particular folders goes in `.claude/rules/`, with `paths:` globs.
- **Read before you change a note.** Only the Read tool loads a folder's rules; `cat`, `head` and
  Grep hits do not. Read the note, then change it with Edit or Write — never with a shell write.
  Searching with shell commands is fine.
- **After `/compact`, or when working here from another project,** those rules may not be loaded:
  Read the note again, or the matching `.claude/rules/` file, before changing anything.

---

## 2. Filing rules — apply in order, first match wins

This is the decision procedure. Do not improvise, do not blend rules, do not stop at "close enough".

| Rule | Condition | Destination | `type:` |
|---|---|---|---|
| 1 | The note records a **choice between options** with a tradeoff | `decisions/` | `adr` |
| 2 | The note describes **something that broke** | `incidents/` | `incident` |
| 3a | **Repeatable steps**, verified end to end | `runbooks/<domain>/` | `runbook` |
| 3b | **Steps for a one-off** build or implementation | `guides/` | `guide` |
| 4 | **Facts to look up** — inventories, IP plans, cheatsheets, tables | `reference/<domain>/` | `reference` |
| 5 | **Understanding** — mechanism, theory, exam study | `concepts/` | `concept` |
| 6 | A **hub** tracking in-flight work, linking to other notes | `projects/` | `project` |
| 7 | A **dated work log** entry | `journal/` | `journal` |

**If no rule matches cleanly, write to `_inbox/` and say so explicitly in your reply.**
Never guess a folder to avoid asking. A misfiled note is worse than an unfiled one.

### Disambiguation

- Rule 1 beats rule 3. "We chose Entra Application Proxy over Cloudflare Tunnel, here is how to set it up" is **two notes**: an ADR for the choice, a guide for the build. Split it and cross-link with `related:`.
- Rule 2 beats rule 3. A fix discovered during an outage is an `incident`. If the fix is reusable, write the incident **and** a runbook, and link them.
- Rule 3a vs 3b: ask "will this be run again?" Yes and proven = runbook. No, it was a build = guide.
- Rule 4 vs 5: reference answers *what*, concept answers *why*.

### Where each fact lives

Every fact has **one home**. Every other note links to that home and never restates it — a
restated fact is a second copy, and the copy that drifts is the one someone reads at 2am.

| Fact | Its one home | Every other note |
|---|---|---|
| What the environment **is** — as-built | `reference/<domain>/` | Links to it |
| What we are **doing** — progress, rollout state | The `projects/` hub, in its rollout log | Links to the hub; carries no status line of its own |
| A security finding's current state | The organisation's remediation tracker — a `projects/` hub such as `security-baseline-remediation` | Cites the finding ID |
| What **happened**, and when | `journal/YYYY/MM/YYYY-MM-DD.md` | — |
| **Why** a choice was made | `decisions/` | Cites the ADR number |
| **How** to do it | `runbooks/`, `guides/` | — |
| **What a mechanism means** | `concepts/`, always `org: none` | — |

A plan inside a hub records **intent**; its rollout log records **what happened**. When they
diverge the log wins, and the overtaken plan sections get supersession banners (section 5).

**Homes are per organisation.** `org:` partitions the table: each organisation has its own hubs,
tracker and reference notes, and a fact about one never lives in another's note. The exception is
a mechanism — its only home is `concepts/` with `org: none`, never an org-scoped note, because
everything scoped to an employer stays behind when you move on. Understanding written only into a
journal, hub or runbook leaves with it.

**Links point one way.** An org-scoped note may link to a concept freely. A concept may link back
to an org-scoped note as an example, but must be fully understandable without it — those links
break when the vault is split.

**The leave test.** Remove every note scoped to one organisation. Nothing left behind may depend on
a removed note for its meaning.

Rationale and rejected alternatives: [[0011-one-home-per-fact-partitioned-by-org]].

### When a fact moves to `reference/`

```
plan (intent)  -->  hub rollout log (what was done, dated)  -->  reference/ (what IS)
                    while that component is being built           once it is verified and settled
```

- **Tie-break.** Still true, and still mattering, after the project closes? Its home is
  `reference/`. Only matters while the work is open (bake results, open items)? It stays in the hub.
- **Trigger.** The write that marks a component verified also writes its settled configuration
  into `reference/`; the hub row keeps only the date and a link. Fire on that event, never a judgement.
- **Close gate.** A hub is not archived while settled facts still live only in it.
- **One reference note per system, not per project**, and every row in it carries the date it was
  last confirmed.
- **Runbooks keep the commands and their traps; reference keeps the values.** A runbook links to
  the settings table it applies, never copies it.
- **Exception:** a dated assessment is `type: reference` but is point-in-time evidence, never
  current state (section 5).

Rationale: [[0012-settled-facts-move-to-reference-on-verification]].

**Changes to a recorded fact** — made outside a conversation, or mentioned during one — run this
section's rules as a procedure: find the home, classify the change, find every dependent, then
update, journal and verify.

---

## 3. Frontmatter — mandatory on every note

```yaml
---
title: Human readable title
type: runbook            # runbook|guide|reference|concept|adr|incident|project|journal
domain: [m365, windows]  # from _meta/taxonomy.md ONLY
org: employer            # employer|personal|none - whose environment this describes
systems: [exchange-online]
sites: [head-office]
status: draft            # draft|active|verified|deprecated
created: 2026-09-09
updated: 2026-09-09
review_by: 2027-03-09    # runbooks only
sensitivity: internal    # public|internal|confidential
tags: []
related: []
---
```

Required keys: `title`, `type`, `domain`, `org`, `status`, `created`, `updated`, `sensitivity`.
`review_by` is additionally required for `type: runbook`.

- `domain`, `org`, `status`, `type` and `sensitivity` values must come from `_meta/taxonomy.md`. If the right value is not there, **ask before inventing one** — adding to the vocabulary is a deliberate act, not a side effect.
- `org:` is **scope, not provenance** — whose environment the note describes, not where you
  learned it. A note explaining how FSMO roles work is `none` even if written at work;
  a note naming the employer's servers is `employer`. When unsure, ask: *would this still be true and
  useful at a different employer?* Yes = `none`. This field is what separates knowledge you
  keep from context you leave behind.
- **Always bump `updated:` when you edit a note.** Never touch `created:`.
- `updated:` records that the file changed, not that its content is current — a link fix bumps
  it too. So any status statement in a note's body carries its own date:
  `**Status (as of YYYY-MM-DD):**`. An undated status line cannot be trusted as current.
- New notes start at `status: draft`. Only promote to `verified` when the user confirms the procedure was executed successfully.

Notes in `_inbox/` are exempt: frontmatter and naming rules do not apply there. That folder
exists so capture is never blocked. Apply the full rules when filing the note out of it.

---

## 4. Naming

| Type | Pattern | Example |
|---|---|---|
| Default | `kebab-case.md` | `rotate-mfp-smtp-auth.md` |
| ADR | `NNNN-kebab-case.md` (next free number) | `0004-keep-notes-out-of-rag.md` |
| Incident | `YYYY-MM-DD-kebab-case.md` | `2026-08-14-branch-nvr-connect-lost.md` |
| Journal | `journal/YYYY/MM/YYYY-MM-DD.md` | `journal/2026/09/2026-09-09.md` |
| Workflow (a `reference` note across systems) | `flow-<system>-<what>.md` | `flow-erp-order-sync.md` |

The system name keeps a workflow's filename unique to one employer without an org prefix on
every note; [[0002-org-scope-frontmatter-field]] leaves prefixes until a second employer exists.

Journal entries sit in year and month subfolders, but the filename keeps the full date so it stays
globally unique and `[[2026-09-09]]` resolves without a path.

No spaces, no uppercase, no underscores. Filenames must be **globally unique** across the
vault so `[[wikilinks]]` resolve without paths. Check before creating a file — `archive/`
counts, so when superseding a note, rename the archived copy rather than reusing the name.

---

## 5. Immutability

- `decisions/` is **append-only**. Never rewrite an ADR to reflect a new decision. Write a new ADR, set `supersedes:` on it and `superseded_by:` on the old one, and change the old one's `status` to `deprecated`.
- `incidents/` is immutable once `status: verified`. Corrections go in a new note.
- `archive/` is read-only. Do not edit files there.
- A **dated assessment** — a point-in-time review such as `nist-csf-baseline-review-YYYY-MM`,
  wherever it is filed — is evidence of what was true on its date. Its findings are never edited
  as remediation lands.

Which edits to these notes are still permitted — the envelope rule — and the detail on dated
assessments are in `.claude/rules/contract-frozen-records.md`. It loads when you Read a note in
`decisions/`, `incidents/`, `archive/` or `reference/security/`; Read it directly before changing
a frozen note filed anywhere else.

### Dated assessments are frozen; a tracker carries current state

**When work changes a finding's real-world state, update the organisation's remediation tracker
instead** (a `projects/` hub, e.g. `security-baseline-remediation`) — the live delta tracker, joined to the assessment by finding ID. Fire on an
observable event, never on a judgement call about whether something was "relevant":

| Event | Action |
|---|---|
| Work closes, partially closes, or regresses a finding | Update or add its row in the tracker, with evidence and a date |
| A gap is found that has no finding ID | Add it to the tracker as `NEW-nn` — **not** to the dated register |
| A new legal or contractual obligation is identified | Add it to the tracker as `CO-nn` |

`Closed` in that tracker means remediated **and verified**. Without a verification statement it
is `In progress`. A `Partial` with no named residual is worthless twelve months later.

Re-baseline an assessment annually into a new dated file and deprecate the
old one with `superseded_by:` — never overwrite it.

### Overtaken content

When a decision or later work overtakes part of a hub, plan, runbook or guide, or a line in a
journal, mark it where it stands — never leave it reading as current. How to mark it is in
`.claude/rules/contract-overtaken-content.md`, which loads when you Read the note.

---

## 6. Security — non-negotiable

- **Never write a credential, key, token, connection string, password or PII into any file.**
- Write a pointer instead: `credential: Work/MFP-SMTP in <password manager>`.
- Internal hostnames and addressing are expected in a private repo; secrets are not.
- If asked to record a secret, refuse and offer the pointer form.
- Nothing scans for secrets here. Once pushed, a secret is in permanent history and removing
  it means rewriting history, not deleting a line. Get it right before the write, not after.

---

## 7. Writing style for notes

- Lead with the table, diagram or command. Prose explains *why*, never carries the structure.
- Runbooks must have: **Prerequisites**, numbered **Procedure**, **Verification**, **Rollback**.
- Before writing a **new** runbook or multi-step guide, Read `.claude/rules/contract-flow-diagrams.md`
  — it says when the note must open with a flow diagram. It loads by itself when you Read an
  existing runbook or guide.
- Use `mermaid` fenced blocks for graphs, markdown tables for per-item facts.
- Cross-link with `[[wikilinks]]` and populate `related:`.
- Images go in `attachments/`, referenced by relative path.
- Write "section 5", never "§5". The section sign is not universally familiar and reads as
  corrupted text.

---

## 8. Commits

Conventional Commits, scope = folder:

```
docs(runbooks): add MFP SMTP auth rotation procedure
docs(decisions): supersede 0002 with 0005
fix(reference): correct branch office VLAN allocation
```

One logical change per commit. Do not bundle unrelated notes.

The mobile client (GitSync) commits and pushes unattended, so the remote may have moved since you
last looked.

- **Fetch before writing:** `GIT_TERMINAL_PROMPT=0 timeout 30 git fetch -q`, then `git status`.
  Without the fetch, `git status` cannot see the phone's commits.
- **After a pull that merges, run `git show --cc HEAD`** and check every line it lists — each one
  was chosen by hand. Why: a merge resolved by hand once silently dropped a table row, and only
  this check shows every line that was resolved by hand.
- Never rewrite pushed history.

---

## 9. Before you finish a write

Verify each of these yourself. Items 1-4 are mechanical and could be checked by hooks (see
[[0017-automated-note-checks-run-by-claude-code-hooks]]); items 6-10 need judgment and stay yours
alone:

1. Does `type:` match the folder, per section 2?
2. Are all required frontmatter keys present, with values from `_meta/taxonomy.md`?
3. Is the filename kebab-case with the right prefix, and unique across the vault (`archive/` included)?
4. Did I bump `updated:`?
5. Does the note contain any secret? (If unsure, it does. Remove it.)
6. Did I add `related:` links both ways where relevant?
7. Did this write change a finding's real-world state? If so, is it recorded in the
   organisation's remediation tracker — and did I leave the dated assessment untouched?
8. Did this write change a fact that another note restates? Grep the entities it touched — group,
   OU, GPO, tool and host names — and update every restatement, or replace it with a link to the
   fact's one home (section 2).
9. Did this work produce understanding that would still be true at a different employer? If so,
   is it in a `concept` with `org: none` — not only in org-scoped notes?
10. Did this write mark a component verified or settled? If so, did its configuration go into that
    system's `reference/` note in the same write (section 2)?

If you had to reason around any of these rather than satisfy it, stop and ask.
