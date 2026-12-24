# MemorWit

**A compact, manual-only memory system for AI coding agents.**

MemorWit ships [`make-memory`](make-memory/SKILL.md), a single agent skill that creates and maintains a concise `MEMORY.md` at your repository root. New coding sessions get fast orientation — architecture, file ownership, public contracts, and verified non-obvious traps — without reading the whole codebase.

Works with **Claude Code**, **Codex CLI**, **OpenCode**, and **Gemini CLI**.

## Why it is better

Most generated context files and `MEMORY.md` setups start clean, then slowly turn into stale logs that confuse the agent. MemorWit avoids that directly:

- **No endless growth:** Skips routine edits and bans bug stories, timelines, and event dates. Rules stay within a tight budget (under 200 lines and 25KB) so tools do not silently cut off the end of the file.
- **No noisy filler:** Leaves out coding style, lint rules, setup tutorials, and volatile lists such as full config enums. Those stay in your code or existing docs.
- **Keeps the reason behind each trap:** Traps use a `[Trap] → [Rule]` format so future agents know *why* a rule exists and when it is safe to remove.
- **Surgical updates only:** Patches only the bullets that changed instead of rewriting the whole file, which keeps working entries from degrading over time.
- **Verifies against live code without wiping real runtime traps:** Checks paths, symbols, and internal facts directly against your code, while keeping external traps (API quirks, bot gates, engine bugs) that static code cannot disprove.
- **Scales with large repos:** Uses a thin root `MEMORY.md` with conditional `"Read ONLY if…"` pointers to sub-memories and deep docs, so the agent only loads what the current task needs.
- **Manual load only:** Uses `disable-model-invocation: true` where supported, plus a Codex sidecar (`policy.allow_implicit_invocation: false`), so the skill does not burn context in normal chats.

## What it creates

1. **`MEMORY.md`** with four fixed sections:
   - `Context & Invariants` — high-level flow, shared invariants, and `Deep Specs` pointers.
   - `Scripts & Feature Ownership` — key files and the features they own.
   - `Events & APIs` — omitted when the project has none.
   - `Gotchas & Active Traps` — includes two marked reference examples until at least two real traps exist.
   - A three-line directive at the top telling future sessions when and how to update the file.
2. **A static root pointer** (only when creating or updating a root `MEMORY.md`):
   - Creates `./AGENTS.md` containing only the pointer line if none of `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, or `GEMINI.md` exists.
   - If any of those files already exist, appends the single pointer line once to each existing file that lacks a `./MEMORY.md` pointer and leaves all other content untouched. It never creates missing harness files.
   - Once the pointer exists, future runs and memory updates leave those files untouched.
3. **Optional hub-and-spoke memories:** `MEMORY-*.md` files and local deep specs are linked from the root hub when present.

## Install

MemorWit uses one canonical skill folder, [`make-memory/`](make-memory), plus small optional command wrappers under [`integrations/`](integrations). Copy the entire `make-memory` folder — it includes the Codex metadata at `make-memory/agents/openai.yaml`, which other harnesses simply ignore.

First get the repo:

```bash
git clone https://github.com/WitnessVisuals/MemorWit.git
cd MemorWit
```

The commands below use macOS/Linux/WSL syntax. On Windows PowerShell, use `Copy-Item -Recurse -Force` and `$HOME` instead of `cp -R` and `~`; for example:

```powershell
Copy-Item -Recurse -Force make-memory "$HOME\.claude\skills\"
```

### Quick reference

| Harness | Global / project skill directory | Invoke manually | Manual-only enforcement |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/` / `.claude/skills/` | `/make-memory` | Native: `disable-model-invocation: true` |
| Codex CLI | `~/.agents/skills/` / `.agents/skills/` | `$make-memory` or `/skills` picker | Native: `make-memory/agents/openai.yaml` sets `policy.allow_implicit_invocation: false` |
| OpenCode | `~/.config/opencode/skills/` / `.opencode/skills/` | `@make-memory` in a prompt, or `/make-memory` with the optional command | Native: `disable-model-invocation: true` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/`; project `.gemini/skills/` or `.agents/skills/` | `/make-memory` with the optional command; otherwise consent-gated activation | No per-skill flag documented; every activation requires your consent |

### Claude Code

```bash
# All projects
mkdir -p ~/.claude/skills
cp -R make-memory ~/.claude/skills/

# Or one project
mkdir -p .claude/skills
cp -R make-memory .claude/skills/
```

- Run `/make-memory` in Claude Code. `disable-model-invocation: true` removes the skill from Claude's context and prevents automatic invocation; the slash command still runs it.
- Personal skills live in `~/.claude/skills/`; project skills live in `.claude/skills/`.

### Codex CLI

```bash
# All projects
mkdir -p ~/.agents/skills
cp -R make-memory ~/.agents/skills/

# Or one project
mkdir -p .agents/skills
cp -R make-memory .agents/skills/
```

- Codex discovers repo skills under `.agents/skills/` from your working directory up to the repository root, and user skills under `~/.agents/skills/`. It does not use `~/.codex/skills`.
- The bundled `make-memory/agents/openai.yaml` sets `policy.allow_implicit_invocation: false`, so Codex will not select the skill on its own. Invoke it explicitly with `$make-memory` (or pick it from `/skills`).
- Recent Codex CLI versions omit skill descriptions from the model's initial list by default; explicit `$make-memory` still works. Restart Codex if the skill does not appear.

### OpenCode

```bash
# All projects
mkdir -p ~/.config/opencode/skills
cp -R make-memory ~/.config/opencode/skills/

# Optional: enables /make-memory
mkdir -p ~/.config/opencode/commands
cp integrations/opencode/commands/make-memory.md ~/.config/opencode/commands/

# Or one project
mkdir -p .opencode/skills .opencode/commands
cp -R make-memory .opencode/skills/
cp integrations/opencode/commands/make-memory.md .opencode/commands/
```

- Mention `@make-memory` in a prompt to load it explicitly. With the optional command installed, `/make-memory` also works; the command loads the skill in the current session so your task context stays available.
- `disable-model-invocation: true` hides the skill from OpenCode's model-facing list, but it remains registered for explicit loads by ID.
- OpenCode also reads compatibility directories `.claude/skills/` and `.agents/skills/` (global and project), but `.opencode/skills/` or `~/.config/opencode/skills/` is the native location.

### Gemini CLI

```bash
# All projects
mkdir -p ~/.gemini/skills ~/.gemini/commands
cp -R make-memory ~/.gemini/skills/
cp integrations/gemini/commands/make-memory.toml ~/.gemini/commands/

# Or one project
mkdir -p .gemini/skills .gemini/commands
cp -R make-memory .gemini/skills/
cp integrations/gemini/commands/make-memory.toml .gemini/commands/
```

- Run `/skills reload` and `/skills list` to verify discovery, and `/commands reload` if the custom command does not appear. Use `/make-memory` to invoke the skill through the optional command.
- Gemini CLI also supports `.agents/skills/` (workspace) and `~/.agents/skills/` as aliases for `.gemini/skills/` and `~/.gemini/skills/`. Within the same tier, the `.agents` alias takes precedence. A single `~/.agents/skills/make-memory/` copy serves both Codex and Gemini CLI.
- **Manual-only caveat:** Gemini CLI does not document support for `disable-model-invocation`. The skill is visible to the model for matching and may be suggested, but it only activates after you approve the `activate_skill` consent prompt. The optional `/make-memory` command gives you an explicit shortcut. For strictly manual-only behavior, use Claude Code, Codex CLI, or OpenCode.
- **Auto-load caveat:** Gemini CLI reads `GEMINI.md` by default, not `AGENTS.md`. If your repo has no `GEMINI.md`, create one before the first run (the skill will append its pointer there), add `AGENTS.md` to `context.fileName` in Gemini CLI settings, or use the global pointer in `~/.gemini/GEMINI.md`.
- **Status note:** Gemini CLI's documentation now says unpaid and Google One users were moved to Antigravity CLI on June 18, 2026. These instructions apply to Gemini CLI where it is still available.

## Run it

Run the skill manually in a repository when memory needs work:

- **No `MEMORY.md` yet:** the skill scans active code and drafts a fresh file.
- **An old `MEMORY.md` exists:** it audits the file against live code, strips clutter and stale references, fixes headings and formatting, and links active sub-memory files.
- **Routine edits:** skip the skill. Run it once at task end only when contracts, features, verified traps, or stale facts changed.

Example prompts:

- Claude Code: `/make-memory`
- Codex CLI: `$make-memory`
- OpenCode: `@make-memory` (or `/make-memory` with the optional command)
- Gemini CLI: `/make-memory` (with the optional command), then approve activation
- Any skill-capable harness without a shortcut: `Use the make-memory skill to update MEMORY.md for this repo.`
- If your tool does not support skills, paste `make-memory/SKILL.md` directly into the chat.

After the first root run, new sessions load `MEMORY.md` automatically through the pointer in your existing harness file (or the global pointer below).

## Global auto-load pointer

Don't want `AGENTS.md` in your repos? Put this exact line once in your global instructions file. It does nothing in repos without a `MEMORY.md`.

```text
Read repo-root ./MEMORY.md first (if present), then any related sub-memories or docs as needed. Store project memory updates in ./MEMORY.md only; leave this file untouched.
```

| Harness | Global instructions file |
| --- | --- |
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex CLI | `~/.codex/AGENTS.md` (or `$CODEX_HOME/AGENTS.md`; `AGENTS.override.md` there takes precedence) |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| Gemini CLI | `~/.gemini/GEMINI.md` |

OpenCode reads `~/.config/opencode/AGENTS.md` for global instructions; creating it overrides OpenCode's fallback to `~/.claude/CLAUDE.md`, so keep shared global rules in one place.

## How the pointer works across harnesses

- When writing a root `MEMORY.md`, `make-memory` creates `./AGENTS.md` only when none of `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, or `GEMINI.md` exists. Otherwise it appends the exact pointer line once to existing files that lack it and leaves everything else alone.
- Codex CLI and OpenCode read root `AGENTS.md` natively. Current Claude Code reads root `AGENTS.md` when no `CLAUDE.md` or `CLAUDE.local.md` is present. Gemini CLI reads `GEMINI.md` by default — see its caveat above.
- Once the pointer exists, the skill never edits `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, or `GEMINI.md` again.

## Repository layout

```text
MemorWit/
├── README.md
├── LICENSE
├── make-memory/
│   ├── SKILL.md                  # the complete skill
│   └── agents/
│       └── openai.yaml           # Codex sidecar: disable implicit invocation
└── integrations/
    ├── opencode/
    │   └── commands/
    │       └── make-memory.md    # optional /make-memory command
    └── gemini/
        └── commands/
            └── make-memory.toml  # optional /make-memory command
```

## License

MemorWit © 2026 Witness Visuals. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

When reusing or adapting MemorWit, give appropriate credit to **Witness Visuals / MemorWit**, link to the license, and indicate if changes were made.

---

Harness paths and manual-only behavior were re-checked against the official Claude Code, Codex CLI, OpenCode, and Gemini CLI documentation on December 24, 2026.
