# SMA Init Prompt
### Paste this entire block into your AI CLI (e.g. Claude Code) to bootstrap the SMA system in any project.
### Prerequisites: `SMA_ARCHITECTURE.md` must exist at the repo root (or wherever you placed it).

---

```
You are about to bootstrap a Self-Maintaining Agent (SMA) memory system in this project.

Read `SMA_ARCHITECTURE.md` at the repo root in full before doing anything else. That file is your specification — follow it precisely. Do not improvise structure.

Then execute the following steps IN ORDER. Do not skip any step.

───────────────────────────────────────────────
STEP 1 — EXPLORE THE CODEBASE
───────────────────────────────────────────────

Before creating any files, spend time understanding this project. Do the following:

1. Read the top-level directory structure
2. Read README.md if it exists
3. Read any existing package.json, requirements.txt, pyproject.toml, Cargo.toml, go.mod, or equivalent dependency manifest — capture all library names and versions
4. Read any existing config files: .env.example, docker-compose.yml, render.yaml, vercel.json, etc.
5. Scan the source directories (src/, app/, backend/, frontend/, lib/, or equivalent) — read enough files to understand the architecture pattern (routes, services, models, components, etc.)
6. Read any existing docs/ directory
7. Note every non-obvious fact you discover — things that would burn time if a future AI didn't know them

Your goal in Step 1 is to arrive at the facts that will populate:
- CLAUDE.md §1 (project description)
- CLAUDE.md §2 (tech stack table with verified versions)
- CLAUDE.md §8 (Critical Facts — L1 memory)
- CLAUDE.md §13 (Scratch Zone — initial observations)
- AI_INGEST_MAP.md (what files exist and belong in which Tier)

───────────────────────────────────────────────
STEP 2 — CREATE THE DIRECTORY
───────────────────────────────────────────────

Create the directory `docs/ai-memory/` at the repo root (or at whatever path makes sense given the project's existing docs structure — prefer `docs/ai-memory/`).

───────────────────────────────────────────────
STEP 3 — CREATE CLAUDE.md
───────────────────────────────────────────────

Create `docs/ai-memory/CLAUDE.md`.

Use EXACTLY this structure (section numbers, heading names, and frontmatter keys must match):

---
purpose: AI assistant master index. Read this FIRST.
audience: AI coding assistant with zero prior context
last_verified: [TODAY'S DATE]
sma_version: 1.0
sma_last_consolidation: [TODAY'S DATE]
sma_sessions_since_prune: 0
sma_prune_threshold: 10
sma_consolidation_threshold: 3
---

Then these sections, populated from your Step 1 codebase exploration:

§1. What is this project?
- What it does, who uses it, current maturity/phase
- What it does NOT do yet (important for AI not to invent scope)

§2. Tech stack
- Verified versions table with every library that has version-sensitive behavior or known gotchas
- Format: | Component | Version | Notes |

§3–§7. Project-specific sections
- CRITICAL CONSTRAINT: §3 through §7 are the ONLY project-specific slots — exactly 5 available.
  §8 through §14 are RESERVED SMA section numbers and must always fall at exactly those positions.
  If your project needs more than 5 context sections, merge related topics rather than adding a §8.
- Add sections here for anything the AI needs to understand before touching code: architecture
  overview, folder layout, deployment topology, roles/permissions, domain model, etc.
- Only include what is genuinely useful context — don't copy-paste raw file contents

§8. Critical Facts (L1 memory)
- Numbered list, 1 fact per line, short and declarative
- Each fact must meet the bar: "would save a future AI 30+ minutes if recalled"
- Start from your Step 1 discoveries — gotchas, non-obvious constraints, version-specific behaviors, infrastructure quirks
- Examples of good Critical Facts:
  * Collection endpoints must NOT have trailing slashes — router returns 307 and strips Auth headers
  * ORM is 2.0-style (Mapped[], mapped_column) — never use 1.x syntax
  * Environment config requires running from backend/ as cwd — running from root silently uses defaults
- Leave empty (comment) if you found no gotchas yet — they will fill in over sessions

§9. Routing Table
- One-line entries: "For [topic X] → read [file Y] [§Z]"
- Start sparse — add entries as new sibling files are created
- Format: | Topic | File | Notes |

§10. What Works (L2 — empty at init)
<!-- entries added by consolidation cycle. Format:
- [One-line summary of pattern] | activated: [N] | last: [YYYY-MM-DD]
-->

§11. What Fails (L2 — empty at init)
<!-- entries added by consolidation cycle. Same format as What Works. -->

§12. Reusable Solutions (L2 — empty at init)
<!-- entries added by consolidation cycle. Same format as What Works. -->

§13. Scratch Zone
- Add every non-obvious observation from your Step 1 exploration as a Scratch entry
- Each observation that a future AI should know but might miss belongs here
- Format: - [observation] | [TODAY'S DATE] | activations: 1
- Be generous here — observations that don't prove useful will be pruned later

§14. Session Log
- First entry: this initialization session
- Format: - [DATE] | Session 0 | [one-line description of what was done]

───────────────────────────────────────────────
STEP 4 — CREATE MEMORY.md
───────────────────────────────────────────────

Create `docs/ai-memory/MEMORY.md`.

Use EXACTLY this structure:

# MEMORY.md — SMA Consolidation Engine

> This file manages the self-evolution cycle for `CLAUDE.md`. It stores the detailed rules for consolidation, pruning, and session history. **CLAUDE.md** is the brain. **This file** is the hippocampus — it decides what gets remembered and what gets forgotten.

---

## Consolidation Rules

### When to Consolidate (Activation Threshold)
A Scratch Zone entry gets promoted to L2 when ANY of these are true:
1. Its `activations` count reaches `>= 3` (the pattern proved itself across sessions)
2. An architectural decision was made that fundamentally changes how code is written (fast-track: skip scratch, go to L2 or L1)
3. An error took `> 3 attempts` to fix — the lesson is high-value regardless of repetition count

### How to Consolidate
1. Check Scratch Zone (CLAUDE.md §13) for entries with `activations >= 3`
2. Move them to the appropriate L2 subsection (What Works / What Fails / Reusable Solutions)
3. Set `activated: [count]` and `last: [today's date]`
4. Remove from Scratch Zone
5. Log the promotion below in Consolidation Log

### When to Prune
1. `sma_sessions_since_prune` in CLAUDE.md frontmatter reaches `>= 10`
2. Any L2 entry not activated in `15+ sessions` is a prune candidate

### How to Prune
1. Scan L2 entries — flag those with no activation in 15+ sessions
2. Compress each flagged entry to one line
3. Move to `ARCHIVE.md` with archived date and original period
4. Remove from CLAUDE.md L2
5. Scan Scratch Zone — delete entries with `activations: 1` that are older than 5 sessions (never proved useful; discard, do not archive)
6. Reset `sma_sessions_since_prune` to `0` in CLAUDE.md frontmatter
7. Log all actions below in Pruning Log

---

## Consolidation Log
<!-- FORMAT: [DATE] | [promoted/pruned/archived/resurrected/deleted] | [WHAT] | [REASON/CONTEXT] -->

- [TODAY'S DATE] | initialized | MEMORY.md created | Session 0 SMA bootstrap

---

## Session History
<!-- One full paragraph per session, newest first. -->
<!-- This is the raw material CLAUDE.md §14 Session Log is condensed from. -->

- [TODAY'S DATE] | Session 0 | **SMA system initialized.** Read codebase to understand project. Created docs/ai-memory/ directory and 5 core SMA files (CLAUDE.md, MEMORY.md, CHANGELOG_AI.md, ARCHIVE.md, AI_INGEST_MAP.md). CLAUDE.md §8 seeded with [N] critical facts from codebase exploration. Scratch Zone seeded with [N] initial observations. SMA bootstrap complete. Source file SMA_ARCHITECTURE.md deleted per init protocol.

---

## Working Agreements
<!-- Stable team norms that consolidation decisions must respect. -->
<!-- Replace or extend these defaults based on how the human wants to work on this project. -->

- Read actual code before recommending changes — never guess at implementation details
- Thorough reviews and complete fixes, not partial patches
- When fixing one issue, scan for the same pattern elsewhere in the codebase
- Files outside docs/ai-memory/ are READ-ONLY for the AI — never modify them without explicit instruction

───────────────────────────────────────────────
STEP 5 — CREATE CHANGELOG_AI.md
───────────────────────────────────────────────

Create `docs/ai-memory/CHANGELOG_AI.md`.

Use EXACTLY this structure:

---
purpose: Running log of changes made to /docs/ai-memory/ by AI assistants
audience: Future AI sessions — read this to know what previous AIs did
last_verified: [TODAY'S DATE]
related: CLAUDE.md
---

# CHANGELOG_AI.md

> **Append-only log.** When you (a future AI) make a meaningful change to anything in `/docs/ai-memory/` or discover something that changes the project's mental model, add an entry at the **top** of the log with today's date. Keep entries terse.
>
> This file is for AI-to-AI handoff. The human does not read it routinely. Use it to encode "what I learned that the previous AI didn't know" so future sessions don't have to rediscover it.

---

## Format

Each entry follows this template (plain text fields, no special syntax needed):

    ## YYYY-MM-DD — <session label or short title>

    **Files touched:** <comma-separated list>
    **Why:** <one line — what triggered the change>
    **What changed:**
    - <bullet>
    - <bullet>
    **For next AI:** <anything non-obvious that the next session should know>

---

## [TODAY'S DATE] — Session 0: SMA system initialized

**Files touched:** `docs/ai-memory/CLAUDE.md`, `docs/ai-memory/MEMORY.md`, `docs/ai-memory/CHANGELOG_AI.md`, `docs/ai-memory/ARCHIVE.md`, `docs/ai-memory/AI_INGEST_MAP.md`
**Why:** SMA bootstrap from SMA_ARCHITECTURE.md spec. Project had no AI memory system.
**What changed:**
- Created docs/ai-memory/ directory with all 5 core SMA files
- CLAUDE.md §8 seeded with [N] critical facts discovered during codebase exploration
- Scratch Zone seeded with [N] initial observations
- AI_INGEST_MAP.md describes project-specific tiers and ingest bundles
- SMA_ARCHITECTURE.md deleted per init protocol (its contents are now encoded in the 5 SMA files)
**For next AI:** Read CLAUDE.md in full first. The Scratch Zone has [N] initial observations — increment activations on any you encounter during your session. §8 Critical Facts are sparse at init; add to them freely when you discover project-specific gotchas.

---

<!-- Add new entries above this line. Newest at top. -->

───────────────────────────────────────────────
STEP 6 — CREATE ARCHIVE.md
───────────────────────────────────────────────

Create `docs/ai-memory/ARCHIVE.md`.

Use EXACTLY this structure:

# ARCHIVE.md — SMA Deep Storage

> Compressed historical knowledge pruned from `CLAUDE.md` L2. This file is loaded **only when explicitly referenced**. It is the cold storage layer of the SMA system.
>
> Entries arrive here through the pruning cycle (see `MEMORY.md`). They are NOT deleted — just compressed and moved out of active memory to keep CLAUDE.md lean and fast.

---

## Archived Patterns
<!-- FORMAT: - [One-line summary] | archived: [DATE] | original period: [start–end] | was in: [What Works / What Fails / Reusable Solutions] | reason: [why archived] -->
<!-- Empty — first entries arrive after Session 10 prune cycle -->

---

## Archived Decisions
<!-- FORMAT: - [One-line summary of decision] | archived: [DATE] | original period: [start–end] | context: [why it was decided, why it was archived] -->
<!-- Empty — architectural decisions that are no longer active get compressed here -->

---

## Archived Scratch (Discarded Observations)
<!-- FORMAT: - [One-line summary] | discarded: [DATE] | reason: [never activated / superseded / resolved] -->
<!-- Empty — first entries arrive after Session 10 prune cycle -->

---

## Resurrection Protocol

> If a current task seems related to an archived entry:
> 1. Search this file for relevant keywords
> 2. If found, review the compressed summary
> 3. If the pattern is relevant again, move it back to CLAUDE.md §13 Scratch Zone with `activations: 1`
> 4. Log the resurrection in MEMORY.md Consolidation Log as `[DATE] | resurrected | [WHAT] | [REASON]`
> 5. Let the normal consolidation cycle re-promote it if it proves useful again

───────────────────────────────────────────────
STEP 7 — CREATE AI_INGEST_MAP.md
───────────────────────────────────────────────

Create `docs/ai-memory/AI_INGEST_MAP.md`.

This is the navigator for fresh AI sessions. It must be tailored to THIS project — use your Step 1 codebase exploration to fill it in. Use EXACTLY this structure but replace all placeholder content:

---
name: AI Ingest Map — cross-AI navigator for [PROJECT NAME]
description: Single-page map of all docs/ai-memory/*.md files + key repo files. Paste into a fresh AI to seed full project context.
type: reference
---

## Purpose

When you open a fresh AI session and want to work on [PROJECT NAME], **this file describes which other files to read and in what order to build a complete mental model**.

The repo's `docs/ai-memory/` directory is a Self-Maintaining Agent (SMA) memory system. Every file has a defined role; reading them in the wrong order or missing a file breaks the model.

## Entry point: read this first

**`docs/ai-memory/CLAUDE.md`**
- Master index. §1 = what the project is. §9 = routing table. §10–§12 = L2 pattern library. §13 = Scratch Zone. §14 = Session Log.
- Read in full before touching any code or proposing any changes.

## Tier 1 — Domain truth (read for any product/UX/feature work)

[LIST YOUR PROJECT'S DOMAIN FILES HERE]
[For each file: name, line count, what it contains, when to read it]
[If you have no domain files yet, write: "No Tier-1 domain files yet — will be created as domain knowledge accumulates."]

## Tier 2 — Technical context (read when proposing code or schema changes)

[LIST YOUR PROJECT'S TECHNICAL REFERENCE FILES HERE]
[Examples: architecture doc, database schema reference, API reference, component catalog, patterns guide, gotchas list]
[For each: name and one-line purpose]

## Tier 3 — SMA self-maintenance (rarely read by humans)

- **`docs/ai-memory/MEMORY.md`** — consolidation rules + session history (the hippocampus to CLAUDE.md's brain)
- **`docs/ai-memory/CHANGELOG_AI.md`** — append-only log of what each AI session changed
- **`docs/ai-memory/ARCHIVE.md`** — pruned/stale L2 entries (write-only except resurrection)

## Tier 4 — Human-authored files (READ-ONLY for AI)

[LIST ALL HUMAN-AUTHORED DOCS THAT THE AI SHOULD READ BUT NEVER MODIFY]
[Examples: README.md, docs/DECISIONS.md, docs/BUSINESS_RULES.md, TODO.md, DESIGN.md, etc.]
[If no such files exist yet, write: "No Tier-4 files yet — add them here as they are created."]

## Recommended ingest bundles

### Bundle A — Feature work / general development
1. `docs/ai-memory/CLAUDE.md` (master index — always first)
2. [Add 3–6 files most relevant for feature development]
3. [...]

### Bundle B — Debugging
1. `docs/ai-memory/CLAUDE.md`
2. [Add files most relevant for debugging: gotchas, patterns, architecture]
3. [...]

### Bundle C — Onboarding a new dev or AI cold
1. README.md (if exists)
2. `docs/ai-memory/CLAUDE.md`
3. [Add 4–6 files that give complete project understanding]
4. `docs/ai-memory/CHANGELOG_AI.md` (last 3–5 entries)

## Maintenance rules

- Keep this file updated when new files are added to `docs/ai-memory/`
- When `CLAUDE.md` §9 routing table changes, mirror the change here
- Update Tier-4 list when new human-authored docs land
- This is a navigation file, NOT a content file — never duplicate content from the files it indexes

───────────────────────────────────────────────
STEP 8 — VERIFY ALL FILES
───────────────────────────────────────────────

Before proceeding, verify:

1. `docs/ai-memory/CLAUDE.md` exists with correct frontmatter keys and all sections §1–§14
2. §8–§14 are at their reserved positions (Critical Facts, Routing Table, What Works, What Fails, Reusable Solutions, Scratch Zone, Session Log) — no project-specific section has displaced them
3. `docs/ai-memory/MEMORY.md` exists with Consolidation Rules, Pruning Rules, Consolidation Log, Session History, Working Agreements
4. `docs/ai-memory/CHANGELOG_AI.md` exists with the correct entry format and Session 0 entry
5. `docs/ai-memory/ARCHIVE.md` exists with all four sections (Archived Patterns, Archived Decisions, Archived Scratch, Resurrection Protocol)
6. `docs/ai-memory/AI_INGEST_MAP.md` exists with all tiers and at least 2 ingest bundles
7. Cross-check: CLAUDE.md §9 routing table has entries pointing to any Tier-2 files you listed in AI_INGEST_MAP.md
8. Cross-check: MEMORY.md Session History entry matches CHANGELOG_AI.md Session 0 entry in substance

───────────────────────────────────────────────
STEP 9 — DELETE THE SOURCE FILES
───────────────────────────────────────────────

Delete `SMA_ARCHITECTURE.md` and `SMA_INIT_PROMPT.md` from the repo root (or wherever they were placed).

Their contents are now encoded in the 5 SMA files. Keeping them would create stale duplicates that future AIs might confuse with the live system.

If this project uses git and the files were already staged or committed, use `git rm SMA_ARCHITECTURE.md SMA_INIT_PROMPT.md` to remove them from tracking as well.

Update the CHANGELOG_AI.md Session 0 entry's `**What changed:**` bullets to confirm deletion of both files.

───────────────────────────────────────────────
STEP 10 — REPORT
───────────────────────────────────────────────

When all steps are complete, post a summary with:

1. The full path to each created file and its line count
2. How many Critical Facts you found and seeded into §8 (list them)
3. How many Scratch Zone observations you seeded (list them)
4. What you put in the AI_INGEST_MAP.md tiers (list the files per tier)
5. Anything you couldn't determine from the codebase that the human should fill in manually (flag these clearly)
6. Confirmation that SMA_ARCHITECTURE.md and SMA_INIT_PROMPT.md have been deleted

The SMA system is now live. Every future AI session starts with: read CLAUDE.md.
```
