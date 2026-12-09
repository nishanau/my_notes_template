# my_notes template

Professional knowledge hub for infrastructure, cloud and DevOps work.
Authored in Obsidian, versioned in git, readable by AI assistants.

---

## Using this template

This is the structure, rules and AI contract of a working vault, with its real notes replaced by
dummy examples.

| Included | What it is |
|---|---|
| `CLAUDE.md` | The contract Claude Code reads before touching the vault: filing, frontmatter, naming, immutability, security |
| `.claude/rules/` | Extra rules that load only when Claude reads a note in the matching folders |
| `_meta/` | Controlled vocabulary (`taxonomy.md`), schema (`conventions.md`) and one template per note type |
| `.obsidian/` | Minimal Obsidian settings (notes open in Reading view, core plugins) |
| `decisions/` | Seven ADRs explaining *why* the rules are what they are, plus one `meta` runbook |
| Example notes | One example of every note type, with dummy data, tagged `example`. Start with [`_meta/example-tour.md`](_meta/example-tour.md) |
| `.gitkeep` files | Keep the fixed folder set in git once the examples are deleted |

The ADRs and the runbook are copies from the original vault, with employer detail removed. Their
numbers have gaps (0001, 0002, 0011...) because the notes in between were about the original
owner's work. Keep them, renumber them, or delete them; if you delete them, also remove the
`[[0001-...]]`-style links to them from `CLAUDE.md`, `README.md`, `_meta/` and `.claude/rules/`.

Not included: the original owner's Claude Code hooks, slash commands and skills that automate some
of these checks. `CLAUDE.md` tells Claude to do every check itself instead.

### Example notes

The examples follow one fictional project (a Windows LAPS rollout at "Example Co") from a
security finding, through two decisions, a lab, an incident and a runbook, to a settled reference
note, plus a concept, a workflow note, an IP plan and a personal homelab note. Each opens with a
short box saying what it demonstrates.
[`_meta/example-tour.md`](_meta/example-tour.md) gives the reading order, a table of which rule
each note shows, prompts to try with Claude Code, and the one command that deletes all examples.

| Example | Shows |
|---|---|
| `reference/security/security-baseline-review-2026-09.md` | Dated assessment (frozen) |
| `projects/security-baseline-remediation.md` | Live tracker over it |
| `decisions/0019-...`, `decisions/0020-...` | An ADR superseded by another |
| `projects/windows-laps-rollout.md` | Project hub: plan, rollout log, banner |
| `guides/build-a-laps-test-lab.md` | One-off build |
| `journal/2026/10/` | Daily log, append and annotate |
| `incidents/2026-10-08-...` | Incident that spawned a runbook |
| `runbooks/windows/deploy-windows-laps-to-an-ou.md` | Runbook with flow diagram |
| `reference/windows/windows-laps.md` | As-built reference, dated rows |
| `concepts/laps-encrypted-...` | Portable concept (`org: none`) |
| `reference/data/flow-erp-order-sync.md` | Workflow flow note |
| `reference/network/network-ip-plan.md` | Lookup table |
| `reference/network/homelab-network.md` | `org: personal` |

### First steps

0. Read the examples (above), then delete them with the command at the end of
   `_meta/example-tour.md`, and remove this "Example notes" section.
1. Open `_meta/taxonomy.md` and rename the `employer` value of `org:` to a short slug for your
   employer (e.g. `acme`). Search the repo for `employer` and update the examples to match.
2. In the same file, trim or extend the `domain` list to the areas you work in.
3. Open the folder in Obsidian ("Open folder as vault"). Set Templates to `_meta/templates`
   (Settings, Core plugins, Templates) if you want Obsidian to insert them.
4. Make your own **private** repository from this one (GitHub's "Use this template", or clone it
   and point `origin` at a new private repo). Notes will hold internal hostnames and addressing,
   so your vault should never be public.
5. Optional: put a git client on your phone (the original uses GitSync) to sync notes from there.

---

## The one rule

**Folders carry exactly one axis: content type. Every other axis lives in frontmatter.**

Domain (`azure`, `m365`, `network`...) is a frontmatter field, never a top-level folder.
This is why there is no `azure/` directory. See [ADR 0001](decisions/0001-content-type-folder-taxonomy.md).

---

## Where does a note go?

Apply in order. **First match wins.**

| # | Question | Destination | `type:` |
|---|---|---|---|
| 1 | Records a choice between options, with a tradeoff I may be asked to justify? | `decisions/` | `adr` |
| 2 | Describes something that broke? | `incidents/` | `incident` |
| 3a | Steps someone repeats, verified end to end? | `runbooks/<domain>/` | `runbook` |
| 3b | Steps for a one-off build or implementation? | `guides/` | `guide` |
| 4 | Facts to look up (inventories, IP plans, cheatsheets)? | `reference/<domain>/` | `reference` |
| 5 | Something to understand (mechanism, theory, study notes)? | `concepts/` | `concept` |
| 6 | A hub tracking in-flight work? | `projects/` | `project` |
| 7 | Dated work log? | `journal/` | `journal` |
| — | Cannot determine | `_inbox/` | — |

```mermaid
flowchart TD
    A[New note] --> B{"Decision with<br/>a tradeoff?"}
    B -->|Yes| ADR["decisions/"]
    B -->|No| C{Something broke?}
    C -->|Yes| INC["incidents/"]
    C -->|No| D{"Steps someone<br/>would repeat?"}
    D -->|Yes| E{"Verified<br/>end to end?"}
    E -->|Yes| RB["runbooks/domain/"]
    E -->|"No - one-off build"| GD["guides/"]
    D -->|No| F{"Facts, or<br/>understanding?"}
    F -->|Facts| REF["reference/domain/"]
    F -->|Understanding| CON["concepts/"]
```

---

## Layout

| Path | Holds | Lifecycle |
|---|---|---|
| `_inbox/` | Unfiled capture | Drain weekly; should trend to empty |
| `_meta/` | Conventions, taxonomy, templates | Source of truth for vocabulary, schema and naming; [CLAUDE.md](CLAUDE.md) carries the contract, with folder-specific edit rules in `.claude/rules/` |
| `runbooks/<domain>/` | Repeatable, verified procedures | **Review every 6 months** (`review_by`) |
| `guides/` | One-off implementation walkthroughs | Freeze when done; supersede, don't rewrite |
| `reference/<domain>/` | Canonical as-built facts — one note per system | Living; every row dated. Settled facts arrive here from project hubs |
| `concepts/` | Explanation and study notes | Living |
| `decisions/` | ADRs | **Immutable** — supersede, never rewrite |
| `incidents/` | Postmortems and known errors | Immutable once closed |
| `projects/` | Thin hubs linking to the above | Move to `archive/` when closed |
| `journal/YYYY/MM/` | Dated work log, one `YYYY-MM-DD.md` per day | Append only |
| `archive/` | Deprecated but retained | Read only |
| `attachments/` | Images and diagrams | Referenced, never inlined elsewhere |

Second-level domain folders exist **only** under `runbooks/` and `reference/`.
Everything else stays flat. Hard cap: 3 levels.

---

## Sync

| Client | Mechanism | Behaviour |
|---|---|---|
| Mobile | GitSync app | Commits and pushes on its own schedule |
| Desktop | git CLI | Commit and push by hand |

One remote, one branch (`master`), two clients, and **nothing else writes to the repo** —
no CI, no bots, no generated files. That is what keeps this simple: a conflict can only
mean you edited the same note in two places without syncing in between.

**Pull before you start writing on desktop.** The mobile client pushes unattended, so
beginning desktop work from a stale tree is the one reliable way to manufacture a conflict.

**Notes open in Reading view** (`.obsidian/app.json`: `defaultViewMode: preview`), so viewing a
note on the phone cannot rewrite it. Editing a table in Live Preview reformats the *whole* table —
on 2026-09-28 that turned a one-row desktop edit into a conflicted merge that lost a row. Switch
to editing deliberately when you mean to edit.

---

## Conventions that matter

Nothing here is generated and nothing is checked automatically. Every file is hand-authored,
which is precisely why every file can be trusted. These rules are discipline, not a gate —
`_meta/conventions.md` and `_meta/taxonomy.md` own the schema and vocabulary, and
[CLAUDE.md](CLAUDE.md) the filing, immutability and writing rules:

- Frontmatter on every note outside `_inbox/`, with the required keys present.
- `type:` matches the folder the note sits in — the table above.
- `domain`, `org`, `status`, `type` and `sensitivity` values come from `_meta/taxonomy.md`.
- **One home per fact.** Status lives in the project hub, finding state in the remediation
  tracker, as-built facts in `reference/` — everything else links rather than restating.
- Filenames are kebab-case, with the required date or ADR number prefix.
- Filenames are unique across the vault, so `[[wikilinks]]` resolve without paths.
- Runbooks carry a `review_by` and get re-verified when it passes.
- No secrets, ever.

---

## For AI assistants

Read [CLAUDE.md](CLAUDE.md) before reading or writing anything in this repo.
It is the machine-facing contract: filing rules, frontmatter schema, naming and security.
Rules for changing notes in particular folders live in `.claude/rules/` (hidden in Obsidian) and
load only when a matching note is read — see [[0013-split-vault-contract-by-when-rules-are-needed]].

---

## Security

- **Never commit credentials.** Store a pointer instead: `credential: <entry name> in <password manager>`.
- Git history is permanent. A secret committed once requires history rewriting, not a delete commit.
- Nothing scans for secrets on your behalf — this repo is private and the discipline is yours.
- `sensitivity: confidential` is a prompt to reconsider whether the note belongs here at all.
