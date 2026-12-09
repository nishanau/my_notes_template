---
paths:
  - "projects/**"
  - "runbooks/**"
  - "guides/**"
  - "journal/**"
---

# Overtaken content — how to mark it

Loaded because you read a note in `projects/`, `runbooks/`, `guides/` or `journal/`. *When* to mark
overtaken content is in `CLAUDE.md` section 5. This file says how. Why the contract is split this
way: [[0013-split-vault-contract-by-when-rules-are-needed]].

### Superseding part of a hub, plan or runbook

When a decision or later work overtakes part of a note that is not immutable, put a banner **on
every affected section**, not one note at the end — a reader who lands in section 7 never reads a
footnote in section 3:

```
> **Superseded YYYY-MM-DD** (or **As-built differs**) — what replaced it, with a link.
```

Rewrite or remove the section when the note is next substantially revised.

### Journals: append and annotate

A journal records what was true on its day. When later work overtakes an entry, **append** a dated
section (`## Later the same day`, or `*Added YYYY-MM-DD*`) and annotate each overtaken line in
place. Never rewrite what was written at the time, and never leave two contradicting statements
without a pointer between them.
