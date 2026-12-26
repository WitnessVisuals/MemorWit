<p align="center">
  <img src="assets/banner.webp" alt="MemorWit" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-CC%20BY%204.0-blue" alt="License: CC BY 4.0"></a>
  <a href="make-memory/SKILL.md"><img src="https://img.shields.io/badge/Agent-Skill-3B82F6" alt="Agent Skill"></a>
</p>

<p align="center">
  <a href="https://code.claude.com/docs/en/skills"><img src="https://img.shields.io/badge/Claude%20Code-D97757?logo=claude&logoColor=white" alt="Claude Code"></a>
  <a href="https://developers.openai.com/codex"><img src="https://img.shields.io/badge/Codex-10A37F?logo=gnometerminal&logoColor=white" alt="Codex"></a>
  <a href="https://opencode.ai"><img src="https://img.shields.io/badge/OpenCode-3B82F6?logo=opencode&logoColor=white" alt="OpenCode"></a>
  <a href="https://geminicli.com/docs/"><img src="https://img.shields.io/badge/Gemini%20CLI-4285F4?logo=googlegemini&logoColor=white" alt="Gemini CLI"></a>
</p>

<h3 align="center">Small memory for AI coding agents.</h3>

<p align="center">
  MemorWit ships <code>make-memory</code>, one agent skill that writes and maintains <code>MEMORY.md</code> at your repo root.<br>
  New sessions get the map in one read: architecture, file ownership, public contracts, and verified traps.
</p>

## What lands in MEMORY.md

| Section | What it holds | Skips |
| --- | --- | --- |
| Context & Invariants | Flow, shared invariants, `Deep Specs` pointers | Tutorials, style rules |
| Scripts & Feature Ownership | Key files and the features they own | Trivial helpers, boilerplate |
| Events & APIs | Wire and public signatures (omitted when none) | File ownership, internal notes |
| Gotchas & Active Traps | Verified traps as `[Trap] → [Rule]`; two marked examples until real traps exist | Bug logs, timelines, event dates |

A three-line directive at the top says when and how to update the file. Everything else is cut: user guides, changelogs, coding style, lint and PR rules, anything greppable in one call.

**Root hub < 60 lines → Spoke < 120 lines → Hard cap < 200 lines and 25 KB.**

<p align="center">
  <img src="assets/hub-spoke.webp" alt="MemorWit hub and spoke memory architecture" width="100%">
</p>

## Use it

Ask your agent when memory needs work:

> Write MEMORY.md for this repo.
>
> Clean up MEMORY.md and drop stale traps.

- **New repo:** scans active code and drafts `MEMORY.md` from scratch. Skips `backup`, `build`, `dist`, `vendor`, `node_modules`, and cloned upstream trees.
- **Existing file:** audits against live code, cuts clutter and stale references, fixes headings, links active sub-memories.
- **Routine edits:** skip. Run it at task end only when contracts, features, verified traps, or stale facts changed. Updates patch changed bullets only.

On a root run, the skill wires autoload. It creates `AGENTS.md` with one pointer line if none of `AGENTS.md`, `CLAUDE.md`, `CLAUDE.local.md`, or `GEMINI.md` exists. Otherwise it appends that line once to each existing file and leaves the rest alone. After that, those files are never touched again.

## Install

Copy `make-memory` into your agent's skills folder. It has no scripts and no dependencies. Other agents ignore the bundled Codex metadata at `make-memory/agents/openai.yaml`. No skill support? Paste `make-memory/SKILL.md` into the chat.

```bash
git clone https://github.com/WitnessVisuals/MemorWit.git

# example: global install for Claude Code
mkdir -p ~/.claude/skills
cp -R MemorWit/make-memory ~/.claude/skills/
```

| Agent | Global folder | Project folder | Invoke | Model loads it |
| --- | --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` | `/make-memory` | Yes |
| Codex CLI | `~/.agents/skills/` | `.agents/skills/` | `$make-memory` or `/skills` | Yes |
| OpenCode | `~/.config/opencode/skills/` | `.opencode/skills/` | `@make-memory` | Yes |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` | `/make-memory` (with optional command) | With consent |

```powershell
# Windows
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force .\MemorWit\make-memory "$HOME\.claude\skills\"
```

| Agent | Optional command (adds `/make-memory`) | Copy to |
| --- | --- | --- |
| OpenCode | `integrations/opencode/commands/make-memory.md` | `~/.config/opencode/commands/` or `.opencode/commands/` |
| Gemini CLI | `integrations/gemini/commands/make-memory.toml` | `~/.gemini/commands/` or `.gemini/commands/` |

- **Codex CLI:** Codex 0.176+ hides skill descriptions from the model's initial list by default, but `$make-memory` and `/skills` always work. To show descriptions in that list, set `omit_skill_descriptions = false` under `[features]` in `~/.codex/config.toml`, then restart Codex.
- **Gemini CLI:** run `/skills reload` and `/skills list` to check discovery; `/commands reload` if the command is missing. One `~/.agents/skills/make-memory/` copy serves both Codex and Gemini CLI.

### Global pointer

Don't want `AGENTS.md` in your repos? Put this exact line once in your global instructions file instead. It does nothing in repos without a `MEMORY.md`. Gemini CLI reads `GEMINI.md`, not `AGENTS.md`; if a repo has no `GEMINI.md`, create one before the first run (the skill adds its pointer there), or use this line.

```text
Read repo-root ./MEMORY.md first (if present), then any related sub-memories or docs as needed. Store project memory updates in ./MEMORY.md only; leave this file untouched.
```

| Agent | Global instructions file |
| --- | --- |
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex CLI | `~/.codex/AGENTS.md` (or `$CODEX_HOME/AGENTS.md`; `AGENTS.override.md` there takes precedence) |
| OpenCode | `~/.config/opencode/AGENTS.md` (overrides its fallback to `~/.claude/CLAUDE.md`) |
| Gemini CLI | `~/.gemini/GEMINI.md` |

## License

MemorWit © 2026 Witness Visuals. Licensed under [Creative Commons Attribution 4.0 International](LICENSE) (CC BY 4.0).

Free to reuse with credit: give appropriate credit to **Witness Visuals / MemorWit**, link the license, and indicate if changes were made.
