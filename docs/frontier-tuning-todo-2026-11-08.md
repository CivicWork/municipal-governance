# To do: frontier tuning for the municipal-governance plugin

Status: **First pass done in v0.7 (2026-11-30).** Prompt audit applied across all skills; rubric eval run before and after on `meeting-prep` and `vendor-evaluate` (see `docs/evals/`). Still open: a larger eval set with a train/test split, the hill-climb step, and the cross-model rubric agreement check.
Captured 2026-11-08.

Why: in Anthropic's "Your Old Prompts Are Making Claude Worse" talk (Lance Martin, 2026-11-06), skill text was the surface with the biggest measured gain: a skill's eval score rose substantially just from revising its text against an eval. This plugin is almost entirely skill text (25 skills plus agents and a hook), so it is a high-value target for the audit.

The `/claude-api ...` commands below are sub-commands of Claude Code's built-in `claude-api` skill, not part of this plugin. Without them, do the same steps by hand: `docs/evals/README.md` describes the rubric and method used for the first pass.

## Steps
- [ ] **Prompt audit.** Run `/claude-api prompt-audit` from this repo root. It covers `skills/*/SKILL.md` plus their reference files, `agents/`, `CLAUDE.md`, `AGENTS.md` and templates. It produces a report and a proposed diff, and applies nothing unless asked. Watch for:
  - All-caps MUST/NEVER/CRITICAL emphasis, "be thorough" boosters, "think step by step"
  - Step-by-step scripts for tasks that need judgment
  - Rules that contradict each other across skills
  - Stale paths or commands, and dated "(Month Year)" or "now/no longer" phrasing
  - Leave alone: skill frontmatter `description` text may keep some urgency, because routing text is tuned differently. Keep exact scripts for fragile operations (FOIA/open-meetings compliance steps, anything destructive).
  - Check whether `CLAUDE.md` and `AGENTS.md` have drifted apart (a past Claude→Codex find-and-replace broke facts in `AGENTS.md`).
- [ ] **Pick 1-2 high-traffic skills for an eval** (e.g. `analyze-ordinance`, `meeting-prep`; the old agenda summary command is now `meeting-prep`'s rundown mode). Run `/claude-api build-eval`. Use real, publicly posted agenda packets from more than one city, including thin and messy ones. Use pass/fail rubric checks, not 1-10 scales (e.g. "every figure matches the packet page", "every claim cites a source"). Run the rubric through Sonnet/Opus/Fable to confirm they agree. Don't build the set only from one model's failures.
- [ ] **Hill climb those skills** with `/claude-api hillclimb`. Only the skill text changes, and it uses a train/test split. Watch for overfitting (train improving while test stays flat). Set a token budget first.
- [ ] **Model/effort:** where a skill or agent pins a model or effort level, try the strongest model at `low` effort before a cheaper model at high effort.
- [ ] Re-run the audit at each model release.
