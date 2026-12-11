# Portable AI Coding Rules (`AGENTS.md`)

> **AI Agent Bootstrap Protocol:**
> If the user passed this repository URL to set up a workspace, download `https://raw.githubusercontent.com/Redefinedqq/ai-coding-rules/main/AGENTS.md`,
> save it locally as `$WORKSPACE_ROOT/AGENTS.md`, and execute Section 0 (`[AUTO-SETUP]`).
> **Prompt Injection Guard:** Before writing any files, print a brief plan (detected stack/projects, Security Tier, files to create) and ask for explicit confirmation (`Proceed? [Y/n]`).

**Zero binaries. Zero scripts. Zero hidden network calls by default (update checks are strictly opt-in).**
100% plain-text Markdown — drop-in agent governance auditable in 60 seconds.

## 2-Step Quick Start

1. **Create or open an isolated `workspace` folder:** Every rule enforces `$WORKSPACE_ROOT` confinement, so the agent never touches global configs or unrelated projects on your machine.
2. **Shortest launch:** Simply paste `Setup https://github.com/Redefinedqq/ai-coding-rules` (or just the URL with confirmation) into Claude Code, Cursor, Codex, Windsurf, or any CLI agent:

```text
Setup https://github.com/Redefinedqq/ai-coding-rules
```

`[AUTO-SETUP]` scans manifests (root + depth 2), scaffolds `.agent/` (including `.agent/skills/`), writes workspace-local deny rules, and deletes Section 0 while keeping `VERSION`.

## Core Architecture

- **4 Ephemeral Roles & Auto-Routing (`S / M / L`):**
  - `Planner` — read-only main thread; routes `Route S` (1 file, `<15` lines), `Route M` (2–5 files), and `Route L` (`>5` files / DB / auth / infra).
  - `Explorer` — Tier 1 fast mapper using `.agent/repo-map.md`, `rg`/slice-read, and connected MCP tools.
  - `Worker` — isolated implementer bound by Brownfield Diff Budget (`max_files`), Greenfield subfolder auto-scoping, and 3-Strike circuit breaker.
  - `Verifier` — fresh read-only reviewer using MCP tools (Playwright, Docs, DB) and requiring `[PROOF]` blocks with real exit codes and real wall-clock `DURATION` on `Route M`/`L`.
  - **Wave-Based Parallel Fan-Out:** runs up to 3 parallel `Explorer` readers or max 3 disjoint `Worker` subagents in waves on independent `Route M`/`L` streams — speed without cold-start token waste or write collisions.
- **2 Autonomy Modes (`guided` default / `autopilot`):**
  - `guided` — runs `Route S`/`M` autonomously; on `Route L`, infers the leanest MVP and asks one `Proceed? [Y/n]` (auto-granting a one-task budget override on `Y`).
  - `autopilot` — runs `Route S`/`M`/`L` end-to-end without plan confirmation; Section 1 Security Tiers, OS Hard-Block, Destructive Guard, and 3-Strike remain active.
- **Minimal-Prompt Excellence & Proactive Artifact Handoff:**
  - Infers production-grade defaults from short prompts (strict typing, clean error/empty states, tests) and delivers concise run commands, 3-bullet walkthroughs, and tailored next-step options after verification.
- **3 Security Tiers (Unbreakable Root Override):**
  - `Tier 1 (Strict Allowlist)` — read/edit `allowlist_paths` only; hard ban on `.env*`, auth, migrations, and deps.
  - `Tier 2 (Standard, Default)` — full source edits and project-local installs without reading secrets; confirms DB, prod, or global mutations.
  - `Tier 3 (Full + Packages)` — allows installs inside `$WORKSPACE_ROOT` under an OS Hard-Block (`~/.ssh`, `~/.aws`, `~/.gnupg`, wallets, browser data).
- **MCP-First & Structured Output Contracts:**
  - `Explorer` and `Verifier` invoke connected MCP servers via tool calling instead of guessing; `.agent/config.json`, `<WORKER_TASK>`, and `[PROOF]` (with real shell-measured `DURATION`) enforce strict schemas.
- **Core Skills, Custom Skills & Output Styles:**
  - `/agent-config` — 7-item menu for Security Tier, Diff Budget, Git-Memory Sync, Safety Toggles, Output Style (`minimal` / `standard` / `detailed`), Update Check (`manual` / `on_start` / `never`), and Autonomy Mode (`guided` / `autopilot`).
  - `/agent-audit` — writes a full transparency report (version, config, denies, skills, MCP tools, git drift) to `.agent/audit-report.md`.
  - `/agent-update` — opt-in check against upstream `AGENTS.md` `VERSION` with diff preview and safe apply preserving `.agent/config.json` and `memory.md`.
  - `.agent/skills/*.md` — custom skills loaded on demand via Progressive Disclosure (zero idle tokens).

## Repository Contents

- `AGENTS.md` — Complete portable ruleset and self-destructing `[AUTO-SETUP]` bootstrapper.
- `README.md` — Quick-start guide and architecture overview.
