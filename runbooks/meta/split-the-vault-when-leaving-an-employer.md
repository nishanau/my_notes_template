---
title: Split the vault when leaving an employer
type: runbook
domain: [meta]
org: personal
systems: [git, github, obsidian, claude-code]
status: draft
created: 2026-11-27
updated: 2026-11-27
review_by: 2027-05-27
sensitivity: internal
tags: [leave-test, org-scope, vault-split, confidentiality]
related: ["[[0002-org-scope-frontmatter-field]]", "[[0011-one-home-per-fact-partitioned-by-org]]"]
---

# Split the vault when leaving an employer

Take the notes that stay with me (`org: none` and `org: personal`) into a **fresh repository**
with no history, and leave the employer's notes behind. Written 2026-11-27, before any leave, so
the procedure is ready and the leave test (`CLAUDE.md` section 2) can be run against it at any
time. Not yet executed: `status: draft` until it has been.

```mermaid
flowchart TD
  A[Freeze: phone sync off, pull, commit] --> B[Run the leave test]
  B -->|findings| C[Fix: restate or re-scope notes]
  C --> B
  B -->|clean| D[Build keep set into a NEW repo]
  D --> E[Scan new repo for employer detail]
  E -->|hits| C
  E -->|clean| F[Clean ~/.claude of employer items]
  F --> G[Repoint phone and remotes]
  G --> H{Employer requires return or deletion?}
  H -->|delete| I[IRREVERSIBLE: delete old repo, clones, remote]
  H -->|return| J[Hand over old repo; then delete own copies]
  D -. rollback possible up to here: old repo untouched .-> G
```

## Why a fresh repository, not a history rewrite

- `git filter-repo` (a tool that rewrites every commit to drop chosen paths) filters by path.
  Notes that were renamed or moved keep their old paths in older commits, so a filter built from
  today's paths leaves those versions in history. A fresh repository has nothing to miss.
- What is lost is the history of the kept notes. Most history worth reading is in `journal/`,
  and journals are employer-scoped anyway.
- Rejected: splitting into two vaults now. That is the org-folder design
  [[0002-org-scope-frontmatter-field]] rejected; `org:` already marks the split.

## Prerequisites

- The employer's requirements on leaving: return, deletion, or a confidentiality term covering
  notes. **Read these first; they decide step 9.**
- Git, Obsidian, Claude Code on the machine holding the vault.
- The phone's git client (GitSync) reachable, so it can be stopped and repointed.
- About half a day.

## Procedure

1. **Freeze.** Stop GitSync on the phone. In the vault: fetch, pull, check `git status` is clean,
   push. From here, only this machine writes.
2. **Run the leave test** (`CLAUDE.md` section 2): for every kept note, check that no link to an
   employer note carries meaning the kept note cannot stand without.
   For each finding, either restate the kept note so it stands alone (an example link can stay)
   or change its `org:` to the employer if it really describes their environment. Repeat until
   clean.
3. **Decide the root files**, which have no frontmatter:

   | File | Action |
   |---|---|
   | `todo.md` | Keep, after removing employer items |
   | `current-projects.md` | Leave behind (employer project map); start a new empty one |
   | `CLAUDE.md`, `_meta/`, `.claude/`, `.obsidian/` | Keep; remove employer examples from them |

4. **Build the keep set in a new folder.** Copy every note whose frontmatter has `org: none` or
   `org: personal`, keeping its folder path. Copy each attachment only if a kept note links to it.
   Copy no `journal/` entries unless one is `org: personal`.
5. **Start the new repository.** `git init` in the new folder, then one commit of everything. Do
   not copy `.git` from the old vault.
6. **Scan the new repository for employer detail.** Search for each employer org name, the
   employer's host-name patterns, internal domains and IP ranges, and every `systems:` and
   `sites:` value that appears only in employer notes. Each hit goes back to step 2.
7. **Clean `~/.claude`.** It is its own git repository, and its history holds what its files held.
   Employer items as of 2026-11-27:

   | Where | What |
   |---|---|
   | `projects/` | Session transcripts and per-project memory: full employer working detail |
   | `file-history/` | Copies of files edited in sessions |
   | Employer-specific skills (for example a brand or design-system skill) | Employer design system and logo copies |
   | Skills that hold employer project lists or config | Project maps and mentions in `SKILL.md` |
   | Skills with employer examples or test data | Employer examples and test data |
   | `*-spec.md`, `CLAUDE.md`, `rules/`, `hooks/` | Employer examples in generic rules |
   | `reviews/`, `state/`, `learning-queue.md`, `skill-map.md` | Reports and evidence citing employer work |
   | Credential folders in your home directory | Employer API credentials (outside `~/.claude`) |

   Delete the employer-only folders. Rewrite employer examples in generic files as neutral ones.
   For history, apply the same fresh-repository approach as steps 4 and 5 if the employer's terms
   require it. Re-run the step 6 search over `~/.claude`.
8. **Repoint.** Create the new remote, push the new repository, point GitSync on the phone at it,
   and open the new folder in Obsidian.
9. **Dispose of the old vault as the employer requires. Irreversible.** Delete, or hand over and
   then delete: the old local repository, every clone (the phone included) and the old remote.

## Verification

- The step 6 search over the new repository and over `~/.claude` returns no employer hits.
- Obsidian opens the new vault. Unresolved links exist only where a kept note linked to an
  employer note as an example, and each such sentence still makes sense.
- GitSync pushes a test edit from the phone to the new remote.

## Rollback

Until step 9 the old vault is untouched. To back out, delete the new folder and its remote,
repoint GitSync at the old remote, and restart it. After step 9 there is no rollback.
