---
title: Workflow flow notes anchored to code and checked for drift against the live branch
type: adr
domain: [meta, devops]
org: personal
systems: [claude-code, git]
status: draft
created: 2026-11-27
updated: 2026-11-27
sensitivity: internal
tags: [knowledge-management, workflow, drift, documentation, automation]
related: ["[[0011-one-home-per-fact-partitioned-by-org]]", "[[0017-automated-note-checks-run-by-claude-code-hooks]]"]
supersedes: []
superseded_by: []
---

# 0018. Workflow flow notes anchored to code and checked for drift against the live branch

Status and date live in the frontmatter above — do not restate them here.

> **Template note:** the flow-note spec, drift-check script and hook this decision names live in
> the original author's global `~/.claude` configuration and are not included in this template.
> The decision is kept for the `flow-<system>-<what>.md` naming in `CLAUDE.md` section 4 and the
> reasoning behind it.

## Context

On 2026-11-26/27 a map of every app and script that uses one data source (ten workflows across
about a dozen repos, plus external exports and shared files) took a full read of every repo to
build. Nothing kept that understanding, so the next question across apps would need the same read.

What I want: Claude checks a written map of the workflow first, before reading code, and the map
stays current because it is updated with each change to the apps.

Constraints that shape the choice:

- One developer, many small repos, some with no remote.
- A written map drifts from the code. A map read as current when it isn't is worse than no map,
  because it sends the reader to the wrong place with confidence.
- Much of a workflow lives outside git: exported files, shared spreadsheets, `.env` flags,
  scheduled tasks, vendor systems.
- Commits happen when I say "commit" or "commit and push"
  (`~/.claude/commands/commit.md`). "Commit and push" on the live branch almost always means I'm
  about to deploy.
- Employer-specific facts must stay separable from my own notes
  ([[0011-one-home-per-fact-partitioned-by-org]]), and `~/.claude` tooling must name no employer.

## Options considered

| Option | Pros | Cons | Cost / effort |
|---|---|---|---|
| A. No maps; read the code each time | Never stale | Repeats a multi-repo read for every cross-app question; can't see systems outside git | None |
| B. Generate maps from code | Always matches code | Can't see external systems or business intent, which is most of what the map holds | High |
| C. One hand-written flows file for everything | One place to look | Mixes one-repo and cross-repo facts; goes stale as a whole; nothing says which part drifted | Low |
| D. One note per workflow, anchored to the files it depends on, checked by a script against the live branch, updated on "commit and push" | Drift is reported per flow, with the commits that caused it; the update happens at the moment the change is known | Hand-written, so a change in a file nobody anchored goes unseen; external systems are checked only by date | Medium |

## Decision

We chose **D**. The format is `~/.claude/flow-note-spec.md`; the checker is
`~/.claude/reusable-scripts-tools/flow_drift.py`.

| Part | Choice |
|---|---|
| A flow in one repo | `docs/flows/<name>.md` in that repo, committed with the code |
| A flow across repos | Vault `reference/<domain>/flow-<system>-<what>.md`, scoped by `org:` |
| What a flow describes | The live branch |
| Anchors | Repo, branch, and the files and folders the flow depends on (code and config); never line numbers |
| Base for an in-repo flow | The last commit that touched the flow file |
| Base for a vault flow | A stored `checked:` commit per repo |
| Compared against | `origin/<live branch>` on read; `HEAD` at commit time, so unpushed commits are read too |
| Update trigger | "Commit and push" on a live branch declared in the repo's CLAUDE.md; a commit, for repos with no remote |
| Vault flows | Updated after the app push succeeds, as a separate vault commit with only the flow notes |
| How flows are found | The script finds them; no index note and no list of flows in the repo CLAUDE.md |
| Outside-git dependencies | Listed with a `confirmed:` date; a warning after 90 days |
| Push outside `/commit` | A record-only hook warns when anchors changed ([[0017-automated-note-checks-run-by-claude-code-hooks]] pattern) |

Also rejected:

- **A hand-kept index of flows**, and a list of flows in each repo's CLAUDE.md. Both are second
  copies of what the script finds by glob and from anchors. A vault flow left off a repo's list
  would never be updated by a commit in that repo.
- **A hook that rewrites flows.** A hook can tell which files changed, not whether the behaviour a
  flow describes changed. That needs judgement, so the hook only warns.
- **Line-number anchors.** Stale on every edit, so "stale" would stop meaning anything.

## Rationale

- **"Fresh" has to be proven, never assumed.** Any git error, a base commit that no longer exists,
  a base that is no longer on the live branch (after a rebase or force-push), or a failed fetch
  reports broken, stale or unconfirmed. The dangerous mistake is a stale map read as fresh; a
  fresh map reported stale only costs a code read.
- **Comparing against origin catches changes made outside Claude.** A merge in the GitHub web UI
  or a commit from VS Code skips the update step, but the next drift check sees it.
- **The update fires on a moment I already mark.** "Commit and push" on the live branch is when the
  change is final and its diff is in front of Claude, so the flow can be checked against what
  actually changed.
- **The flow is a map, not evidence.** Claude still reads the code it changes; the flow only cuts
  the search from every repo to the right files.

## Consequences

- **A behaviour change in a file no flow anchors goes unseen** until someone notices. The commit
  step asks whether the diff changes a flow's behaviour outside its anchors, and adds the anchor if
  so; that is judgement, not a check.
- **Changes outside git** (an export stops, a spreadsheet changes columns, a vendor upgrade) are
  caught only by the 90-day confirmation warning, by review, or by failure.
- **Editing an in-repo flow resets its base**, so drift must be cleared before any edit to one.
- **Per-commit flow updates are exempt from journaling.** Git history of the flow file or the
  vault note records them; a journal line per commit would bury the journal.
- **Vault flows depend on the vault being writable at commit time.** If the vault pull fails, the
  app push has already happened and `checked:` stays where it was, so the next drift check reports
  the flow stale. That failure heals itself.
- **Repo paths in anchors repeat the project list.** Accepted for one machine: a missing path
  reports broken, and a `remote:` check stops a different repo at the same path being trusted.
- **Leave test:** cross-repo flows carry the employer's `org:` and leave with its notes. The spec,
  script and hook name no employer and stay.

Rollout: `~/.claude/docs/plans/2026-11-27-workflow-flow-notes.md`. This ADR moves to `active` after
the first three "commit and push" runs that update a flow work as intended.
