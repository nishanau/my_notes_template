---
paths:
  - "decisions/**"
  - "incidents/**"
  - "archive/**"
  - "reference/security/**"
---

# Frozen records — how to change one

Loaded because you read a note in `decisions/`, `incidents/`, `archive/` or `reference/security/`.
*What* is frozen is in `CLAUDE.md` section 5. This file says how to change a frozen note without
breaking it. Why the contract is split this way: [[0013-split-vault-contract-by-when-rules-are-needed]].

### The envelope rule

**Immutable means the argument, not the envelope.** Frontmatter on these notes may be
migrated — adding a newly-required key, fixing a broken link after a rename, or setting
`superseded_by:` as `CLAUDE.md` section 5 already requires. Bump `updated:` when you do. What must
never change is what the note *says*: an ADR's Decision, Rationale, Options or
Consequences; an incident's Root cause or Resolution. The test — would a reader conclude
something different about what was decided, or why? If yes, write a new note.

### Dated assessments — the detail

`reference/security/nist-csf-baseline-review-YYYY-MM.md`, and any future dated assessment, is
**point-in-time evidence**. Its `Current State`, `Gap`, `Risk Rating` and `Recommendation`
columns record what was true on the assessment date and **must not be edited as remediation
lands**. The question an auditor or regulator asks is always *"what did you know, and when?"* —
a continuously-updated document cannot answer it, and cannot demonstrate improvement either,
because improvement needs two dated snapshots rather than one perpetual present tense.

Permitted edits to a frozen assessment are envelope-only, exactly as the envelope rule above
defines: frontmatter, `related:` links, adding a mapping column that changes no finding, and
dating a status snapshot that was added after the assessment date — with a pointer to the tracker
— so it cannot be read as current.
Anything that would make a reader conclude something different about *what was assessed, or how
severely*, is a new assessment.
