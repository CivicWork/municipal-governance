# Skill QA Checklist (Maintainer Rubric)

> Internal quality review checklist for maintaining skills in `CivicWork/municipal-governance`. Moved out of `/skills/` so it does not clutter an elected official's slash-command palette.

## Review Checklist (per `SKILL.md`)

| Area | QA Questions |
|---|---|
| **Frontmatter** | Is there a clear `description` that tells Claude when to activate the skill? |
| **Trigger / use guidance** | Is the command or activation context explicit and non-overlapping? |
| **Scoping** | Does the workflow proceed directly when the user's question is clear, and ask only brief clarifying questions when genuinely ambiguous? |
| **Municipal context** | Does the skill load `municipal.local.md` when local context matters? |
| **State law & freshness** | Does the skill load and freshness-check `state-references/{STATE}.md` (`last_verified`, `freshness_window_days`, `status`) before citing statutory frameworks, and defer legal determinations to the municipal clerk or attorney? |
| **Receipts & disclosures** | Are decision-relevant claims grounded in verbatim page/document citations with an explicit "What was not checked / not on file" disclosure? |
| **Analysis boundaries** | Does high-stakes advice include a specific single-instance verification disclosure? |
| **Connector behavior** | Are active connectors named accurately, with graceful fallback behavior when unavailable? |
| **External actions** | Do any external send/post/sync actions require explicit user confirmation before data leaves the workspace? |
| **Public-record hygiene** | Do meeting, agenda, watcher, constituent, and briefing-book workflows avoid confidential, privileged, closed-session, campaign-strategy, and private constituent casework material unless explicitly separated? |
| **Cross-references** | Are `## Skills Referenced` and `## Related Skills` valid (pointing only to existing skills)? |
| **Output shape** | Is the template concise, skimmable, and explicit about omitting unavailable sections? |

## Severity Levels

- **P1 — Trust / Safety:** Could produce overconfident legal, fiscal, privacy, public-records, open-meetings, or external-action behavior.
- **P2 — Reliability:** Could produce inconsistent outputs, stale guidance, missing fallbacks, or weak source traceability.
- **P3 — Maintainability:** Naming drift, broken cross-references, unclear triggers, duplicated wording, or docs mismatch.

## Notes

- This checklist reviews prompt/workflow quality, not the legal correctness of state references.
- Do not assume an MCP connector works merely because it appears in `.mcp.example.json`; always preserve standalone fallback instructions.
- Pair this checklist with `docs/frontier-tuning-todo-2026-11-08.md` when auditing prompts for new frontier model releases.
