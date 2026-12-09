---
title: Tour of the example notes
type: reference
domain: [meta]
org: personal
status: active
created: 2026-12-10
updated: 2026-12-10
sensitivity: public
tags: [example, meta, onboarding]
related: ["[[conventions]]", "[[taxonomy]]", "[[windows-laps-rollout]]"]
---

# Tour of the example notes

This vault ships with example notes so you can see every rule working on real-looking content
before you write your own. All of them use **dummy data** for a fictional company, "Example Co"
(`org: employer`, domain `corp.example.com`, private address ranges). Every example carries the tag
`example`, so you can find and delete them in one go (last section).

## The story

One piece of work runs through most of the examples, so you can follow a single fact from first
idea to settled configuration:

1. **2026-09-15:** a security review finds every workstation shares one local admin password
   (finding PR.AA-05).
2. **2026-09-22:** decide to back passwords up to Entra ID.
3. **2026-09-26:** the pilot shows half the machines are not in Entra.
4. **2026-09-30:** a new decision supersedes the first: on-prem AD, encrypted.
5. **2026-10-02 to 10-06:** rehearse in a lab.
6. **2026-10-07:** pilot OU goes live; a mechanism is learned and written up.
7. **2026-10-08:** a second OU fails; diagnosed and fixed the same day.
8. **2026-10-09:** the fix becomes a reusable runbook.
9. **2026-10-20:** pilot verified, so the settled config moves into a reference note.
10. **2026-11-03:** all workstations done; the finding moves to `Partial` in the tracker.

## Which note shows what

| Note | Type | Read it to see |
|---|---|---|
| [[security-baseline-review-2026-09]] | reference (dated assessment) | A frozen, point-in-time record that is never edited |
| [[security-baseline-remediation]] | project (tracker) | The live delta over that frozen record, joined by finding ID |
| [[0019-back-up-laps-passwords-to-entra-id]] | adr, deprecated | How a superseded decision looks: body untouched, envelope updated |
| [[0020-back-up-laps-passwords-to-on-prem-ad-encrypted]] | adr | The decision that supersedes it |
| [[windows-laps-rollout]] | project (hub) | Plan vs rollout log, a supersession banner, a dated status line |
| [[build-a-laps-test-lab]] | guide | A one-off build, frozen when done |
| [[2026-10-07]] | journal | A dated log linking out to where facts went |
| [[2026-10-08]] | journal | Append and annotate: a wrong guess struck through, not rewritten |
| [[2026-10-08-laps-password-not-written-for-new-ou]] | incident | Something broke; frozen once verified; spawned a runbook |
| [[deploy-windows-laps-to-an-ou]] | runbook | Flow diagram, prerequisites, procedure, verification, rollback, `review_by` |
| [[windows-laps]] | reference (as-built) | One note per system, every row dated, change log |
| [[laps-encrypted-passwords-are-bound-to-a-group-sid]] | concept | `org: none`: the knowledge you keep when you leave |
| [[network-ip-plan]] | reference | A plain lookup table |
| [[flow-erp-order-sync]] | reference (workflow) | A process across systems, anchored to code files |
| [[homelab-network]] | reference | `org: personal` |

`_inbox/` has no example on purpose: it is ignored by git (`.gitignore`), so nothing there is ever
pushed. Use it for capture you have not filed yet.

## How a fact moves

```mermaid
flowchart LR
  P["Plan in the hub<br/>(intent)"] --> L["Hub rollout log<br/>(what happened, dated)"]
  L -->|component verified| R["reference/<br/>(what IS)"]
  J["Journal<br/>(when)"] -.links.-> L
  A["ADR<br/>(why)"] -.links.-> R
  RB["Runbook<br/>(how)"] -.links to values in.-> R
```

Each kind of fact has **one home**. Everything else links to it. For example, the runbook never
lists which OUs are done (that is the hub's job) and never copies the GPO settings (that is the
reference note's job). See `CLAUDE.md` section 2.

## Try it with Claude Code

Open this folder in Claude Code. It reads `CLAUDE.md` first. Some things to ask, and what should
happen:

| Ask | Expected behaviour |
|---|---|
| "File a note: we picked Veeam over Azure Backup because of cost" | A new ADR with the next free number, in `decisions/` |
| "Write up the restore test we did today, step by step" | Asks whether it will be run again (runbook) or was a one-off (guide) |
| "Mark PR.AA-05 closed" | Updates the tracker, **not** the dated assessment, and asks for verification evidence first |
| "Add the router password to homelab-network" | Refuses, offers a password-manager pointer |
| "Something vague I can't classify" | Writes to `_inbox/` and says so |

## Remove the examples

When you are ready to start your own vault, delete every note tagged `example` (this note
included), from the vault root in Git Bash:

```bash
grep -rlE --include='*.md' '^tags: \[(.*, )?example[],]' . | xargs git rm
```

Then remove the "Example notes" section from `README.md`. The `.gitkeep` files keep the empty
folders in git.
