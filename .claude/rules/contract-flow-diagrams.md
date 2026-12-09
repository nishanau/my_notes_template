---
paths:
  - "runbooks/**"
  - "guides/**"
---

# Flow diagrams — when a runbook or guide opens with one

Loaded because you read a note in `runbooks/` or `guides/`. Before writing a *new* runbook or
guide, Read this file directly — nothing loads it for a note that does not exist yet. Why the
contract is split this way: [[0013-split-vault-contract-by-when-rules-are-needed]].

### Flow diagrams in runbooks and multi-step guides

- **Open with a flow diagram** when the procedure has branches, gates, or more than ~6 steps.
  Place it directly under the frontmatter, before **Prerequisites**.
- **The diagram carries structure; the procedure carries steps.** Show gates, decision points,
  irreversible boundaries and rollback exits. Never restate the steps themselves - that
  creates a second source of truth, and the copy that drifts is the one being read under
  pressure at 2am.
- Mark which steps are **irreversible** and where **rollback** is still possible. This is the
  single most useful thing the diagram does: it answers "where am I, and can I still back out?"
  without reading the document.
- Below the threshold - short, linear, no branches - **skip it**. A diagram that restates four
  sequential commands is maintenance cost with no reader benefit.
- Use `mermaid` fenced blocks; Obsidian renders them.
  **Surface note:** a global CLAUDE.md may ban mermaid because the *terminal* cannot render it
  and box-drawing glyphs collapse there. Such a rule governs chat output. This rule governs vault
  notes, which are read in Obsidian. Different surfaces, not a contradiction - use mermaid in
  notes, plain ASCII in terminal replies.
- A diagram helps *refresh* a procedure already run once. It does not replace reading the note
  on a first run, or before an irreversible step - the details that cause failures (exact
  parameter forms, qualified names, which server to target) live in the procedure, not the
  shape.
