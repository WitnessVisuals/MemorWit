---
name: make-memory
description: Generate, port, or clean up concise MEMORY.md files and wire a static root AGENTS.md pointer. User load only.
disable-model-invocation: true
---

# Make MEMORY.md

Generate or maintain `MEMORY.md` as compact session-start orientation: architecture, file ownership, public contracts, and verified non-obvious traps. Exclude user guides, changelogs, coding style, lint/PR rules, and anything greppable in one call.

Explicit user instructions override defaults below.

## Skip When Scanning
Ignore `backup`, `build`, `dist`, `vendor`, `node_modules`, and cloned upstream source trees (e.g., `References/<Repo>/`, including any `MEMORY*.md` inside them). Still link sibling `MEMORY-*.md` summaries stored outside those clones.

## Auto-Load Pointer (root `MEMORY.md` only)
Skip this step for spoke/sub-folder memory files. Use this exact pointer line:

`Read repo-root ./MEMORY.md first (if present), then any related sub-memories or docs as needed. Store project memory updates in ./MEMORY.md only; leave this file untouched.`

- If none of `./AGENTS.md`, `./CLAUDE.md`, `./CLAUDE.local.md`, or `./GEMINI.md` exists → create `./AGENTS.md` containing only that pointer line.
- If any of those files already exist → append that line once to each existing file lacking a `./MEMORY.md` pointer. Leave all existing content untouched; do not create harness files that are not already present.
- Once the pointer exists, leave `./AGENTS.md` (and `./CLAUDE.md`, `./CLAUDE.local.md`, `./GEMINI.md`) completely untouched on all future runs and memory updates.

## Modes

### Mode A — Fresh (no existing file)
1. Scan active repo files (apply skip list).
2. Draft canonical sections (omit `### Events & APIs` if none).
3. Insert the Reference Examples block in `### Gotchas & Active Traps`.
4. If writing root `MEMORY.md`, run the Auto-Load Pointer step once.

### Mode B — Port / Cleanup (existing file found)
1. Inspect live code for paths, symbols, configs, and internal invariants. Never delete externally observed runtime traps (API/HTTP codes, TLS/bot gates, engine quirks) solely because static code cannot prove them; delete only if disproved.
2. Replace any existing top update-rules line or multi-line block with lines 3–5 verbatim.
3. Delete dead paths, obsolete traps, event/log dates (`YYYY-MM-DD`, `since…`), incident logs, bug stories, milestones, scratch/debug notes (`VERIFIED…`, `TEMP`, `TODO`, `FIXME`), and stray artifacts (e.g., EOF lines). Keep load-bearing version pins (e.g., `v2.0.22`, API dates like `2026-07-28`).
4. Convert surviving failure fixes into `[Trap] → [Rule]`; move feature-role notes out of Gotchas into `Scripts & Feature Ownership`. If pruning drops real gotchas <2, restore the Reference Examples block.
5. Fix non-standard, merged, or duplicated headings to the exact canonical names.
6. Sweep all sections for deleted/renamed paths or symbols and resolve contradictions against live code.
7. Split oversized bullets, flatten nesting past 1 indent level, and trim prose filler. Leave compliant entries untouched.
8. Glob `**/MEMORY*.md` (excluding skipped source trees and this file). In root hub, ensure every active spoke has a `Deep Specs` pointer; in spokes, link only local deep specs or child sub-memories.
9. If writing root `MEMORY.md` and the Auto-Load Pointer is missing, run it once; if already present, leave that file untouched.

### Multi-Memory & Ongoing Updates
- **Hub-and-spoke**: Root `MEMORY.md` = thin hub (global topology, shared invariants, `Read ONLY if…` pointers to spokes; no duplicated internals). Spokes own module details and local traps.
- **Ongoing updates**: Patch changed bullets in `MEMORY.md` only (never rewrite whole file); leave untouched siblings and `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` byte-identical.

## Target Structure

```markdown
# MEMORY.md

Update: Run ONCE at task end for contract/feature changes, verified traps, or stale facts (skip routine edits). Patch changed bullets only (never rewrite whole file); leave siblings untouched. Update MEMORY.md only; leave AGENTS.md/CLAUDE.md/GEMINI.md untouched.
Truth: Verify code facts against live code; preserve concrete runtime traps unless disproved. Delete removed files, obsolete traps, and stale cross-section references.
Format: ≤30w / 1 line / 1 claim per bullet, max 1 indent, no multi-line fences/secrets/event dates/bug logs/milestones. Keep symbols/negations verbatim. Gotchas: [Trap] → [Rule].

### Context & Invariants
- **System**: role → core mechanism. Non-obvious invariant (why).
- **Deep Specs**:
  - **docs/SPEC.md**: Read ONLY if [trigger condition].

### Scripts & Feature Ownership
- **path/to/file.ext**: role. Owns: [Feature A, Feature B].
  - **Subsystem**: specific role or boundary.

### Events & APIs
- **Name** (Caller→Receiver): `(args)` → return / effect.

### Gotchas & Active Traps
- *(Reference Examples — add real gotchas below at 0 indent; delete block once ≥2 real gotchas exist):*
  - *(Example)* **Flex Container Collapse**: Absolute child in flex cell collapses width to 0 → Set `width: 100%; box-sizing: border-box`.
  - *(Example)* **Replication Storm**: Mutating parented clone fires N `PropertyChanged` events → Configure unparented clone; parent last.
```

## Section Rules
Use exact heading names above; never rename, merge, or duplicate. Omit `### Events & APIs` if none.
- **Context & Invariants**: High-level flow, persistence, shared invariants, and conditional `Read ONLY if…` pointers to deep specs, guides, and spoke memories.
- **Scripts & Feature Ownership**: Key files and owned features only (skip trivial leaf helpers/boilerplate). On rename/delete, update or remove entry.
- **Events & APIs**: Wire/IPC/public call signatures only — no file ownership or internal feature notes.
- **Gotchas & Active Traps**: Add traps only from reproduced fail→verified fix or explicit user correction (no guesses, aspirational rules, or lint/type/nil/style advice). Preserve concrete runtime/upstream traps unless disproved; never paraphrase untouched traps.
  - Every real bullet uses `**[Trap Name]**: [what breaks] → [rule]`.
  - Keep Reference Examples block intact while <2 real gotchas exist; restore if pruning drops count <2. Never invent traps to clear it.
  - Extra format example: **TLS Fingerprint Rejection**: Node fetch rejected at captcha gate → Run fetch via `page.evaluate(fetch)`.

## Formatting & Limits
- **Style**: Terse fragments; drop filler (English prose: drop unneeded `a`/`an`/`the`). Keep negations/qualifiers (`not`/`never`/`no`/`only`/`before`/`after`) intact. Use `→` causality, `+` combine, `/` alternatives.
- **Bullets**: `- **Key**: detail.` Exact 2-space indent; max 1 indent level (no sub-sub-bullets).
- **Word cap & overflow**: Target 1 line / 1 claim (≤30w soft cap) per bullet/sub-bullet. If longer → split top-level bullets into sub-bullets, promote oversized sub-bullets to sibling bullets, or point to source; never drop exact symbols, error strings, negations, or failure triggers.
- **Volatile details**: Link to config/source instead of mirroring full enums, default IDs, regexes, or non-trap timeouts.
- **Verbatim & no blocks**: Keep symbols, paths, config keys, and error strings exact. Inline backticks only — no multi-line code fences.
- **Secrets**: Never record secrets, API keys, tokens, or env var values (names only) in any section.
- **Size**: Hub target <60 lines; spoke <120 lines. Hard cap: <200 lines and <25KB.

## Post-Draft Check
- Canonical headings verbatim (`### Events & APIs` omitted if none); lines 3–5 directive verbatim.
- Single-line / single-claim bullets (no mega-bullets), ≤1 indent, no multi-line code fences.
- Every real gotcha uses `[Trap] → [Rule]`; `(Example)` block kept if <2 real gotchas.
- Zero event dates, `TEMP`/`TODO`/`FIXME`/`VERIFIED…`, bug logs, milestones, EOF artifacts, or secrets.
- Zero stale deleted references or contradictions; source-verifiable paths exist; concrete runtime traps preserved; hub links all active `**/MEMORY*.md` outside skipped trees.
- Root runs only: pointer exists once in `./AGENTS.md` (or existing harness file) and was left untouched if already present. Hub <60 lines, spoke <120 lines (hard cap <200 lines / <25KB).
