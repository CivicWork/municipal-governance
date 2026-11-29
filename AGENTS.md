# AGENTS.md — Coding-Agent Bridge (Claude Code, Codex, Antigravity)

> **Single source of truth:** read [`CLAUDE.md`](./CLAUDE.md) before editing skills, agents, hooks, templates, or documentation in this repository. Do not duplicate `CLAUDE.md` rules here.

## Quick reminders for all coding agents

- This repository is the public Apache-2.0 **Municipal Governance Plugin** (`municipal-governance`) for Claude Desktop (Cowork) and Claude Code. It is Markdown and JSON configuration only — no build step.
- Local deployment files (`municipal.local.md`, `official.local.md`, `standing-documents.md`, `briefing-book.md`, `.mcp.json`) are gitignored and must never be committed or shipped in public release archives.
- Keep `plugin.json` `author` as an object (`{ "name": "CivicWork" }`), never a plain string (Claude Desktop validation requirement).
- See [`docs/SKILL_QA_CHECKLIST.md`](./docs/SKILL_QA_CHECKLIST.md) for the internal skill quality review rubric and [`docs/frontier-tuning-todo-2026-11-08.md`](./docs/frontier-tuning-todo-2026-11-08.md) for the prompt audit and eval plan.
