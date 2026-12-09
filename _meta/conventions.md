---
title: Conventions
type: reference
domain: [meta]
org: personal
status: active
created: 2026-09-09
updated: 2026-09-28
sensitivity: internal
tags: [meta, conventions]
related: ["[[taxonomy]]", "[[0001-content-type-folder-taxonomy]]", "[[0002-org-scope-frontmatter-field]]", "[[0011-one-home-per-fact-partitioned-by-org]]"]
---

# Conventions

Source of truth for how notes in this vault are named and structured. `CLAUDE.md` restates the
schema and naming rules below, and carries the rest of the contract — filing, where each fact
lives, immutability, writing style. Keep the overlap in sync.

Nothing in this repository validates these rules automatically. They hold because they are
applied on every write, by whoever or whatever is writing.

## Frontmatter schema

| Key | Required | Type | Values | Purpose |
|---|---|---|---|---|
| `title` | yes | string | — | Display name, independent of filename |
| `type` | yes | enum | `runbook` `guide` `reference` `concept` `adr` `incident` `project` `journal` | Contract of the document; determines folder |
| `domain` | yes | list | see `taxonomy.md` | The axis folders deliberately do not encode |
| `org` | yes | enum | `employer` `personal` `none` | Whose environment this describes; what stays behind if I move on |
| `systems` | no | list | see `taxonomy.md` | Note to asset mapping (NIST CSF ID.AM) |
| `sites` | no | list | site codes | Which sites this applies to |
| `status` | yes | enum | `draft` `active` `verified` `deprecated` | Stale-document guard |
| `created` | yes | date | ISO 8601 | Never modified after creation |
| `updated` | yes | date | ISO 8601 | Bumped on every edit. Records a change, not freshness — a status line in the body carries its own `as of` date |
| `review_by` | runbooks | date | ISO 8601 | When the procedure must be re-verified |
| `sensitivity` | yes | enum | `public` `internal` `confidential` | Forces a conscious call |
| `tags` | no | list | free form | Escape hatch |
| `related` | no | list | `[[wikilinks]]` | Graph edges |
| `supersedes` / `superseded_by` | ADRs | list | `[[wikilinks]]` | ADR lineage |

## Naming

| Type | Pattern |
|---|---|
| Default | `kebab-case.md` |
| ADR | `NNNN-kebab-case.md` |
| Incident | `YYYY-MM-DD-kebab-case.md` |
| Journal | `YYYY-MM-DD.md`, filed at `journal/YYYY/MM/` |

Filenames must be globally unique so `[[wikilinks]]` resolve without paths. `archive/` is
part of the vault for this purpose — rename on archive rather than reusing a name.

## Where each fact lives

One home per fact, partitioned by `org:` — status in the project hub, finding state in the
organisation's remediation tracker, as-built facts in `reference/`, mechanisms only in
`concepts/` with `org: none`. Everything else links. The table, the one-way link rule and the
leave test are in `CLAUDE.md` section 2; the reasoning is
[[0011-one-home-per-fact-partitioned-by-org]].

A fact starts in a project hub and **moves to `reference/` when its component is verified** — one
reference note per system, every row dated, runbooks linking to its settings rather than copying
them. Rules in `CLAUDE.md` section 2; reasoning in
[[0012-settled-facts-move-to-reference-on-verification]].

## Depth

Three levels maximum. Second-level domain folders exist only under `runbooks/` and `reference/`.

## Storage layer vs view layer

Frontmatter is plain YAML so that Obsidian Properties, `grep`, GitHub search and AI assistants can all read it.
Dataview queries are permitted as a **view** inside a note. They must never be the only place a fact lives.

## Review cadence

| Type | Cadence |
|---|---|
| `runbook` | 6 months (`review_by`) |
| `reference` | On change |
| `guide` | None — freeze and supersede |
| `adr` / `incident` | Never — immutable |

Overdue runbooks surface by reading `review_by`, not by an alert:

```bash
grep -r --include='*.md' 'review_by:' runbooks/
```

## Secrets

Never stored. Record a pointer: `credential: <entry> in <password manager>`.
