# SMA — Self-Maintaining Agent Memory System
### A pattern for giving AI assistants persistent, self-curating project memory

---

## What is SMA?

SMA (Self-Maintaining Agent) is a **file-based memory system** that lives inside your repo. It lets any AI assistant — across any session, any account, any machine — pick up exactly where the last one left off, with full project context.

Without SMA, every AI session starts cold. You re-explain the stack, re-explain the decisions, re-paste the gotchas. With SMA, the AI reads a set of maintained files and arrives warm. The files are maintained **by the AI itself**, not the human.

**Core principle:** The AI writes to its own memory files at the end of every session. The next AI reads those files at the start of the next session. Knowledge accumulates automatically.

---

## File Map (the 5 core files)

```
docs/ai-memory/
├── CLAUDE.md          ← Master index. Read this FIRST every session. (the "brain")
├── MEMORY.md          ← Consolidation engine + session history. (the "hippocampus")
├── CHANGELOG_AI.md    ← Append-only log of every session's changes.
├── ARCHIVE.md         ← Cold storage for pruned patterns. (write-only except resurrection)
└── AI_INGEST_MAP.md   ← Navigation guide for fresh AI sessions. (the "onboarding doc")
```

Each file has a defined role. Reading them in the wrong order or skipping one breaks the model.

---

## The Five Files — Detailed Roles

### 1. `CLAUDE.md` — Master Index (Brain)

The single file any AI reads first. It contains everything an AI needs to orient itself, plus the live pattern memory.

**Frontmatter (machine-readable state):**
```yaml
---
purpose: AI assistant master index. Read this FIRST.
audience: AI coding assistant with zero prior context
last_verified: YYYY-MM-DD
sma_version: 1.0
sma_last_consolidation: YYYY-MM-DD
sma_sessions_since_prune: 0        # increments each session; resets after prune
sma_prune_threshold: 10            # prune cycle triggers at this count
sma_consolidation_threshold: 3     # scratch entries promote to L2 at this activation count
---
```

**Required sections (adapt content to your project):**

| Section | Purpose |
|---|---|
| §1 What is this project? | 1–2 paragraph description. What it does, who uses it, current phase. |
| §2 Tech stack | Verified versions table. Every library that has a gotcha. |
| §3–§7 Project-specific sections | Architecture, workflows, business rules — whatever context the AI needs. **Maximum 5 project-specific sections.** §8 through §14 are RESERVED SMA section numbers and must always fall at those positions. |
| §8 Critical Facts (L1 memory) | Short numbered list of high-impact truths that are easy to forget. Each fact should save the AI at least 30 minutes if recalled. |
| §9 Routing Table | One-line entries: "For topic X, read file Y §Z". Keeps CLAUDE.md lean. |
| §10 What Works (L2) | Promoted patterns with activation counts. Format below. |
| §11 What Fails (L2) | Anti-patterns — things tried and known to break. |
| §12 Reusable Solutions (L2) | Code skeletons, idioms, repeatable fixes. |
| §13 Scratch Zone | Provisional observations. Promoted when activations ≥ threshold. |
| §14 Session Log | Append-only. One entry per session, newest first. |

**L2 pattern entry format:**
```
- [One-line summary of pattern] | activated: [N] | last: [YYYY-MM-DD]
```

**Scratch Zone entry format:**
```
- [Observation] | [date added] | activations: N
```

---

### 2. `MEMORY.md` — Consolidation Engine (Hippocampus)

Manages the memory lifecycle — what gets remembered, promoted, pruned, and forgotten. The AI consults this when deciding whether to promote a scratch entry or archive an L2 entry.

**Required sections:**

**Consolidation Rules (When to promote Scratch → L2)**
- A Scratch entry reaches `activations >= sma_consolidation_threshold` (default: 3)
- An architectural decision was made that fundamentally changes how code is written (fast-track: skip Scratch, go straight to L2 or L1)
- An error took `> 3 attempts` to fix (high-value lesson regardless of repetition count)

**How to consolidate:**
1. Check Scratch Zone for entries with `activations >= threshold`
2. Move them to the appropriate L2 subsection (What Works / What Fails / Reusable Solutions)
3. Set `activated: [count]` and `last: [today]`
4. Remove from Scratch Zone
5. Log the promotion in Consolidation Log below

**Pruning Rules (When to prune L2 → Archive)**
- `sma_sessions_since_prune` in CLAUDE.md frontmatter reaches `>= sma_prune_threshold` (default: 10)
- Any L2 entry not activated in `15+ sessions` is a candidate

**How to prune:**
1. Scan L2 entries — flag those with no recent activation
2. Compress each flagged entry to one line
3. Move to `ARCHIVE.md` with metadata
4. Remove from CLAUDE.md L2 sections
5. Scan Scratch Zone — **delete** entries with `activations: 1` that are older than 5 sessions (these never proved useful; discard rather than archive)
6. Reset `sma_sessions_since_prune` to 0
7. Log all actions in Consolidation Log

**Consolidation Log format:**
```
[DATE] | [promoted/pruned/archived/resurrected/deleted] | [WHAT] | [REASON/CONTEXT]
```

**Session History:**
Verbatim one-paragraph summary of every session, newest first. This is the raw material CLAUDE.md §14 Session Log is condensed from.

**Working Agreements:**
Stable team norms that should never be overridden by a pattern. Examples:
- Human is non-technical — explain simply, give working code
- Thorough reviews and complete fixes, not partial patches
- Read actual code before recommending changes
- When fixing one issue, scan for the same pattern elsewhere

---

### 3. `CHANGELOG_AI.md` — Append-Only Session Log

One entry per session. Newest at the top. The AI writes this at the end of every session before context closes. **This file is AI-to-AI handoff, not a human changelog.** Its job is to encode "what I learned that the previous AI didn't know" so future sessions don't have to rediscover it.

**Entry format (exact field names matter — future AIs parse these):**
```
## YYYY-MM-DD — <session label or short descriptive title>

**Files touched:** <comma-separated list of every file modified>
**Why:** <one line — what triggered the change / what the human asked for>
**What changed:**
- <bullet per meaningful change>
- <bullet per meaningful change>
**For next AI:** <anything non-obvious the next session must know before starting work>
```

The `**For next AI:**` field is the most important. It encodes:
- Which mode to enter if a resume protocol triggers
- Deployment warnings (e.g. "run migration before frontend ships")
- Footguns discovered mid-session
- What was left intentionally incomplete and why
- Citation or reference integrity lessons (see Citation Drift below)

**Rules:**
- Never edit a past entry — append only
- Never delete entries — failures and wrong turns belong here too
- Newest entry at the top, always
- If a session had zero meaningful changes (SMA-only session), still write the entry — describe what was read and why

---

### 4. `ARCHIVE.md` — Cold Storage

Patterns pruned from CLAUDE.md L2. Not deleted — compressed and stored here. The AI only reads this when explicitly searching for a resurrected pattern.

**Archived entry format:**
```
- [One-line summary] | archived: [DATE] | original period: [start–end] | was in: [What Works / What Fails / Reusable Solutions] | reason: [why archived]
```

**Resurrection Protocol:**
> If a current task seems related to an archived entry:
> 1. Search this file for relevant keywords
> 2. If found, review the compressed summary
> 3. If the pattern is relevant again, move it back to CLAUDE.md Scratch Zone with `activations: 1`
> 4. Log the resurrection in MEMORY.md Consolidation Log as `[DATE] | resurrected | [WHAT] | [REASON]`
> 5. Let the normal consolidation cycle re-promote it if it proves useful again

---

### 5. `AI_INGEST_MAP.md` — Navigator for Fresh Sessions

A cheat sheet telling a fresh AI which files to read and in which order, based on what kind of work is being done.

**What it contains:**
- Entry point: which file to read first (always CLAUDE.md)
- Tier 1 — Domain truth: read for product/UX work
- Tier 2 — Technical context: read when proposing code or schema changes
- Tier 3 — SMA self-maintenance: rarely read, but needed for full context
- Tier 4 — Human-authored files: READ-ONLY for AI
- Ingest bundles: predefined file sets for common work types

**Ingest bundle format:**
```markdown
### Bundle A — [work type]
1. File 1 (reason)
2. File 2 (reason)
...
```

**Maintenance rule:** Keep this file updated when new ai-memory files are added. This is a navigation file, NOT a content file — never duplicate content from the files it indexes.

---

## The Memory Lifecycle

```
Observation
    │
    ▼
[Scratch Zone]  ── activations < threshold, age < 5 sessions ──► stays in Scratch
    │                                                   │
    │ activations >= threshold                          │ activations: 1, age >= 5 sessions
    │ OR major architectural decision                   ▼
    │ OR error took > 3 attempts               [DELETED — never proved useful]
    ▼
[L2 Pattern Library]  ── not activated in 15+ sessions ──► prune candidate
(What Works / What Fails / Reusable Solutions)
    │
    │ sessions_since_prune >= prune_threshold
    ▼
[ARCHIVE.md]  ── pattern resurfaces ──► Scratch Zone (activations: 1) ──► L2 again
```

**Key insight:** Memory is earned. An observation goes to Scratch. It earns its place in L2 only by proving useful across multiple sessions. It earns retirement to Archive by going too long without being needed. It can come back if the project revisits territory it covered.

---

## The Session Protocol

Every AI session should follow this sequence:

### Start of session
1. Read `CLAUDE.md` in full
2. Read routing table — identify which other files apply to today's work
3. Read those files
4. Scan Scratch Zone for entries relevant to today's work and increment `activations` if you use them
5. Check `CHANGELOG_AI.md` last entry for any handoff notes

### During the session
- Do the work
- Note any new observations (candidate Scratch entries)
- Note any Scratch entries that proved relevant (increment activations)

### End of session
1. Add new observations to CLAUDE.md Scratch Zone
2. Check if any Scratch entries hit the consolidation threshold → promote to L2
3. Increment `sma_sessions_since_prune` in CLAUDE.md frontmatter
4. If `sma_sessions_since_prune >= sma_prune_threshold` → run pruning cycle → reset counter to 0
5. Update CLAUDE.md §14 Session Log (one-line entry)
6. Update MEMORY.md Session History (full paragraph entry)
7. Update MEMORY.md Consolidation Log (if any promotions/prunes happened)
8. Write CHANGELOG_AI.md top entry
9. Update `sma_last_consolidation` in CLAUDE.md frontmatter if consolidation ran

---

## Tiered Knowledge (L1 / L2 / Scratch)

### L1 — Critical Facts (always in CLAUDE.md §8)
High-impact truths that are easy to forget and expensive to rediscover. Each should save 30+ minutes when recalled.

Format: Numbered list in §8. Short, declarative, no padding.

Example:
```
1. All collection endpoints MUST NOT have a trailing slash — the router returns 307 which strips Auth headers.
2. The ORM version is 2.0-style (Mapped[], mapped_column) — never use 1.x syntax.
```

### L2 — Pattern Library (in CLAUDE.md §10–§12, maintained by MEMORY.md)
Promoted patterns with activation counts. Split into three subsections:

**§10 What Works** — patterns confirmed to be the right approach
**§11 What Fails** — anti-patterns confirmed to cause problems
**§12 Reusable Solutions** — code skeletons and idioms worth repeating

Each entry: `- [description] | activated: N | last: YYYY-MM-DD`

### Scratch — Provisional Zone (in CLAUDE.md §13)
Raw observations that haven't proven themselves yet. Format:
`- [observation] | [date] | activations: N`

Increment `activations` each time the pattern is encountered or used. At threshold, promote to L2 and remove from Scratch.

---

## Special Protocols

### Knowledge Capsule Pattern
For domain rules, business logic, or architectural decisions that many files need to reference:

1. Create a **dedicated capsule file** (e.g. `Domain_Upgrade.md`, `Auth_Rules.md`) that is the **single source of truth** for that topic
2. All sibling SMA files that need this knowledge **point to the capsule** — they never duplicate its content
3. The capsule file has its own frontmatter with `related:` listing every file that references it
4. CLAUDE.md §9 routing table gets an explicit row: "For [topic] → read [CapsuleFile.md]"
5. When the rules change, update the capsule only — sibling pointers stay valid automatically

**Why not just put it in CLAUDE.md?** Capsules exist for knowledge that is large, self-contained, and has a defined update lifecycle separate from the session log. Putting it in CLAUDE.md would bloat the master index and make the routing table ambiguous.

**Capsule file structure:**
```markdown
---
purpose: [one-line description of what rules this capsule defines]
audience: AI assistants making changes to [specific area]
last_verified: YYYY-MM-DD
related: [list of all SMA files that point to this capsule]
---

# [CapsuleName].md — [Topic]

> Canonical knowledge capsule for [topic].
> All future changes to [topic] must reference and extend this file.
> Never duplicate this content in sibling files — use pointers.

[The rules, matrix, invariants, etc.]
```

---

### Citation Drift Discipline
When writing Scratch entries, Session Log entries, or CHANGELOG_AI.md entries that cite specific section numbers (`§N.N`), rule numbers (`R#`), or named items from another file:

- **Do not paraphrase citations from memory.** Reference drift is silent and hard to detect — `R5` becomes `R1`, `§12.5.3` becomes `§12.5.1`, a non-existent section gets cited.
- **During consolidation**, grep the authoritative source file to verify every `§N.N`, `R#`, or named item before finalizing the entry.
- If the authoritative source has changed section numbers since the entry was written, update the citation during consolidation — not in a future "patch" session.
- Encode this discipline as a Scratch entry the first time citation drift is detected, so it accumulates activations.

---

### Planning Resume Protocol
For long-running planning sessions that span multiple sessions or accounts:

1. Define a **trigger phrase** (short, memorable, typed cold by the human)
2. When the trigger is detected, the AI executes a fixed sequence:
   - Load the plan document + its source files
   - Identify which mode to enter: CRITIQUE / RESUME / INITIALIZE
   - Post a status snapshot (≤8 lines: mode, next step, blockers)
   - Hold position — do NOT write code until explicitly told to
   - Close the session SMA-style (update plan + CLAUDE.md + MEMORY.md + CHANGELOG_AI.md)

**Why this matters:** Guarantees continuity across session exhaustion, account rotation, machine switches, and month-long gaps. The plan document + trigger protocol together mean ANY future AI on ANY account can resume without re-asking.

**Load-bearing invariant:** The plan document is the single source of truth. If a sibling doc contradicts it, the plan wins until the plan is explicitly revised in its own revision log.

---

## How to Bootstrap SMA in a New Project

**Use `SMA_INIT_PROMPT.md`.** Do not follow manual steps from this file.

`SMA_ARCHITECTURE.md` (this file) is the **conceptual specification** — it explains what SMA is and how it works. `SMA_INIT_PROMPT.md` is the **bootstrap tool** — it is a structured prompt you paste into Claude Code (or your AI CLI) that automatically reads this file for context and then executes a 10-step initialization sequence.

The init prompt handles:
- Codebase exploration before creating any file
- Correct file structure and section numbering (§8–§14 reserved, §3–§7 project-specific)
- Full template scaffolding for all 5 core files
- Cross-check verification pass
- Deletion of this file after bootstrap (to prevent stale-spec confusion)
- Summary report of what was seeded

**Human bootstrap steps (2 actions only):**
1. Drop both `SMA_ARCHITECTURE.md` and `SMA_INIT_PROMPT.md` at the repo root (or wherever you want to run the init from)
2. Paste the contents of `SMA_INIT_PROMPT.md` into Claude Code (or your AI CLI) and send

The AI does the rest. After bootstrap, both files will be deleted from the repo — their contents are encoded in the 5 SMA files.

---

## Rules for the Human

1. **Bootstrap with `SMA_INIT_PROMPT.md`.** Drop both files at the repo root, paste the init prompt into Claude Code. Don't follow manual init steps — use the prompt.
2. **Never edit the ai-memory files yourself** (except adding content to Tier-4 human-authored docs). Let the AI maintain its own memory.
3. **Files outside ai-memory are READ-ONLY for the AI.** Mark them clearly. The AI reads them but never modifies them.
4. **Always end sessions cleanly.** If context is running low, explicitly tell the AI: *"We're about to run out of context. Close the session SMA-style."* The AI knows what to do.
5. **Trigger-phrase discipline.** If you define a Planning Resume Protocol trigger phrase, keep it short and memorable. You'll type it cold after a month-long gap.
6. **Trust the system.** Don't paste random snippets into a fresh session — use the Ingest Map bundles instead. The files are designed to be read in a specific order.
7. **Keep navigators in the repo, not just in personal AI memory.** Personal AI memory (e.g. `~/.claude/projects/*/memory/`) is machine-local — it vanishes if you switch laptops, accounts, or AI models. Any navigator file that a fresh AI needs to onboard the project must live in `docs/ai-memory/` and be committed. Personal memory copies are fine as local shortcuts, but the repo is the ground truth.

---

## Why This Works

**AIs don't have memory. SMA gives them one.**

The Scratch Zone is the AI's notepad. L2 is its muscle memory. ARCHIVE.md is its long-term storage. MEMORY.md is the process that decides what to remember. CHANGELOG_AI.md is its diary.

The activation threshold system ensures only genuinely useful patterns get promoted — a pattern seen once might be a coincidence; a pattern seen three times is real. The pruning cycle ensures L2 doesn't become a graveyard of stale patterns that waste context.

The ingest bundles solve the "where do I start?" problem for any fresh AI. Instead of pasting 20 files randomly, you paste the right 5–7 files in the right order, and the AI arrives with a calibrated mental model.

**The system is self-correcting.** If a pattern turns out to be wrong, the next AI discovers the failure, writes it to What Fails, and the old What Works entry gets pruned. The memory improves over time without human curation.

---

## Quick Reference Card

| Trigger | Action |
|---|---|
| New project bootstrap | Drop `SMA_ARCHITECTURE.md` + `SMA_INIT_PROMPT.md` at repo root → paste INIT_PROMPT into Claude Code |
| Start of session | Read CLAUDE.md → §9 routing table → relevant sibling files |
| New observation | Add to CLAUDE.md §13 Scratch Zone with `activations: 1` |
| Pattern reused | Increment `activations` in Scratch entry |
| activations >= threshold | Promote to L2 (§10/§11/§12); remove from Scratch; log in MEMORY.md |
| sessions_since_prune >= 10 | Run prune cycle; archive stale L2; delete aged single-activation Scratch; reset counter |
| Session end | Update Scratch → L2 → CHANGELOG_AI.md → MEMORY.md → CLAUDE.md frontmatter |
| Fresh AI, cold start | Read AI_INGEST_MAP.md → pick the right bundle → paste in order |
| Planning continuity | Define trigger phrase + Planning Resume Protocol in CLAUDE.md §14 area |
| Pattern resurfaces | Find in ARCHIVE.md → move to §13 Scratch with activations: 1 → log resurrection |
| Large self-contained spec | Create Knowledge Capsule file; all siblings point to it, never duplicate |
| Writing a citation (§N.N, R#) | Grep the authoritative source to verify — never cite from memory |
| Navigator not surviving machine switches | Move navigator into docs/ai-memory/ and commit it |
