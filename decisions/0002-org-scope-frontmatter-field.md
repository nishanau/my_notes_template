---
title: Organisational scope is a required frontmatter field, not a folder
type: adr
domain: [meta]
org: personal
status: active
created: 2026-09-09
updated: 2026-09-09
sensitivity: internal
tags: [taxonomy, knowledge-management, portability]
related: ["[[0001-content-type-folder-taxonomy]]", "[[conventions]]", "[[taxonomy]]"]
supersedes: []
superseded_by: []
---

# 0002. Organisational scope is a required frontmatter field, not a folder

## Context

Every note in this vault so far describes one employer's environment. That will not stay true,
and the vault is explicitly built to outlive a change of employer — [[0001-content-type-folder-taxonomy]]
justifies content-type folders on exactly that basis.

Two questions need answering years from now, and neither is answerable from the current schema:

1. Which of these notes describe an employer's environment, and which are knowledge I can take
   anywhere? This governs what may go in a portfolio, what must be scrubbed, and what is simply
   not mine to keep.
2. When a site code or system name recurs under a different employer, whose is it?

Drivers:

- `sensitivity:` already exists but answers a different question — how secret is this, not whose
  context is it. An `internal` note may be portable knowledge; a `public` one may still be
  organisation-specific. The two axes are independent and conflating them loses both.
- `sites:` is meaningful only inside an organisation. Two employers can each have a `head-office` site.
- This vault will also hold personal-project notes, so a second live value exists immediately —
  the field is load-bearing at the current note count, not speculative.
- Retrofitting a required field is cheap at three notes and a migration at three hundred.

## Options considered

| Option | Pros | Cons |
|---|---|---|
| A. Organisation as a top-level folder | Obvious at a glance; physically separates employers | Reopens the two-axis tree that 0001 closed — `employer/runbooks/` vs `runbooks/employer/` are both defensible, so every note becomes a filing decision with no correct answer |
| B. `org:` frontmatter field, **scope** semantics | Consistent with 0001; queryable; scopes `sites`; answers the portability question directly | One more required key; provenance not directly encoded |
| C. `org:` frontmatter field, **provenance** semantics | Answers "which job was that" literally | Portable knowledge written at an employer would be tagged with them, which is the opposite of useful for the scrub-and-publish question |
| D. Use `tags:` and add nothing | No schema change | `tags` is documented as the free-form escape hatch; putting a structural axis there is precisely the drift this vault exists to prevent |

## Decision

We chose **B** — a required, single-value `org:` field drawn from a controlled vocabulary
(`employer`, `personal`, `none`), carrying **scope** semantics: whose environment the note
describes, not where it was learned.

## Rationale

Scope beats provenance because it is the reading with consequences. "Which job was that" is a
pleasant question; "what must I remove before publishing this, and what is not mine to take"
is a question with legal and professional weight, and only scope answers it.

Provenance is not lost. Each dated `journal/` entry carries the employer's `org` value and links
to everything produced that day through `related:`, so the origin of a portable note is one hop
away in the graph. That is the same thin-hub pattern `projects/` already uses — an edge rather
than a duplicated field, so there is nothing to keep in sync.

Folders were rejected on the reasoning already settled in 0001. This ADR does not amend that
decision; it is an instance of it. Folders carry content type, every other axis lives in
frontmatter, and organisation is simply another axis.

`none` is deliberately distinct from `personal`: vendor and protocol knowledge belongs to no one,
while this vault and its owner's side projects are an environment like any other.

## Consequences

- Positive: the portable layer becomes a query. `type: concept` plus `org: none` plus
  `sensitivity: public` is a portfolio, generated rather than curated.
- Positive: `sites:` is unambiguous once read together with `org:`, with no need to namespace
  site codes.
- Positive: `org:` and `sensitivity:` stay independent, so neither has to carry the other's meaning.
- Negative: one more required key on every note, and a judgement call on notes that mix portable
  mechanism with organisation-specific detail. The mitigation is to split such notes, which the
  filing rules already require.
- Negative: **filename uniqueness does not scope to organisation.** A second employer will want
  their own `dr-restore-test.md`, and the global-uniqueness rule that keeps `[[wikilinks]]`
  pathless will reject it. Left unresolved deliberately — the options (prefix filenames with the
  org, or relax uniqueness and qualify links with paths) both cost more to guess at now than to
  decide against real data.
- Security: `org: employer` marks the exact set of notes that must never reach a public
  repository, making the boundary explicit rather than a matter of reading each note.
- Revisit when: (a) a note belongs to a *client* rather than an employer, which would split this
  field into `org` plus `client`; (b) the first personal-project note needs `domain` values the
  infrastructure-only vocabulary does not have; (c) the first filename collision across employers.
