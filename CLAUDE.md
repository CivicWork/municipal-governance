# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a **Claude AI plugin** (`municipal-governance`, v0.7.0) for local government officials and staff, designed to work for **any US municipality**. Built by Dustin Good, sitting Elgin Illinois Councilmember and creator of CivicAide, PolicyAide, and CivicWork.Ai.

It provides automated workflows for ordinance analysis, meeting preparation, policy research, budget review, constituent communications, intergovernmental scanning, vendor evaluation, peer-city comparison, meeting close-out, and watcher workflows for agendas, statehouse activity, vendor renewals, grants, and council follow-ups.

**Key characteristic**: This is a prompt/workflow-based plugin using Markdown and JSON configuration — not compiled code. There are no build steps or linting tools. The only checks are the rubric evals in `docs/evals/` (see "Evals" below).

**Positioning**: this is a standalone, public, Apache-2.0 plugin. It must work for a city that has never heard of CivicAide: uploaded documents, public websites and the optional connectors are the default path, and the standalone watcher workflows stay complete on their own. The CivicAide connection is optional ("if your municipality uses CivicAide") and is described in exactly one place, the `civicaide-mcp` skill. Nothing in a tracked file may assume a particular city; examples use placeholders or are clearly labeled as examples.

## Architecture

```
.
├── agents/             # 3 utility agents (setup-municipality, setup-project, setup-official)
├── skills/             # 25 skills: 14 workflow commands + 11 domain expertise modules
├── docs/               # Internal maintainer docs (SKILL_QA_CHECKLIST.md, frontier-tuning-todo-2026-11-08.md, evals/)
├── templates/          # Starter watcher memory templates for project workspaces
├── state-references/   # State-specific statutory requirements (IL.md, etc.)
├── hooks/              # Event hooks (SessionStart config check)
├── scripts/            # Hook scripts (check-config.sh)
├── .claude-plugin/     # Plugin metadata (plugin.json v0.7.0)
├── .claude/            # Local Claude settings (enabled MCP servers)
├── .mcp.example.json   # MCP connector template; .mcp.json is ignored local config
├── municipal.local.example.md  # Tracked generic municipality configuration template
├── municipal.local.md  # Ignored local municipality configuration — created by Customize/setup
├── official.local.md   # Ignored elected official's personal profile — created by setup-official agent
├── README.md           # User documentation with installation + quick start
└── CivicWorkPluginReference.md  # Developer reference
```

### Design

**Agents** (`/agents/`): Utility agents that run as Claude Code subprocesses in Cowork with file editing access:
- `setup-municipality` — Interactive configuration wizard that walks users through customizing `municipal.local.md` (primarily for Claude Code CLI users; Cowork users can use the native "Customize plugin settings" instead)
- `setup-official` — Captures the elected official's personal profile (platform, priorities, campaign positions) via auto-discovery + interview, plus auto-discovers standing documents (strategic plan, comprehensive plan, budget). Writes `official.local.md` and `standing-documents.md`.
- `setup-project` — Scaffolds a Cowork Project workspace folder with the right directory structure, starter watcher memory files, and a project-level CLAUDE.md, enabling persistent memory across sessions

**Skills** (`/skills/*/SKILL.md`) form two tiers of domain expertise, all in the same directory format:

1. **Workflow Skills** (14): User-facing workflows invoked via `/municipal-governance:*`. Each workflow skill:
   - **Starts from the request** — proceeds directly when the request is clear, and asks one short question only when the answer would change the output and can't be inferred (see "Scoping" below)
   - Loads `municipal.local.md` configuration
   - References specific domain skills via `## Skills Referenced` section
   - Produces structured Markdown output where decision-relevant claims carry a source tag and the output closes with a "What was not checked / not on file" list (see "Receipts" below)
   - Supports **depth modes** (e.g., quick rundown vs. comprehensive) — inferred from the request
   - Lists `## Related Skills` for discoverability
   - Includes "omit if N/A" guidance on longer output templates

2. **Domain Skills** (11): Knowledge modules that workflow skills draw on, containing:
   - YAML frontmatter with `description` (triggers automatic activation)
   - Frameworks, methodologies, analysis techniques
   - `## Related Skills` cross-references to other skills
   - `## Using Connected Tools` with active tools and clearly marked planned connectors
   - `## Municipal Configuration` listing relevant `municipal.local.md` fields
   - Three domain skills include structured output templates: `policy-evaluation`, `public-finance`, `municipal-code-analysis`

### Workflow Skills (14)

| Skill | Purpose |
|-------|---------|
| `analyze-ordinance` | Review ordinances against municipal code |
| `meeting-prep` | Meeting briefings, from a quick agenda rundown to a comprehensive briefing |
| `policy-research` | Multi-source policy research |
| `constituent-response` | Draft constituent communications |
| `budget-review` | Fiscal impact and budget analysis |
| `intergovernmental-scan` | State/federal policy monitoring |
| `vendor-evaluate` | Analyze vendor contracts and assess alternatives |
| `peer-comparison` | Compare how peer cities handled the same vendor, contract, policy or project, city by city |
| `meeting-close-out` | Capture meeting outcomes, votes, follow-ups, and briefing-book updates |
| `agenda-watcher` | Monitor agenda postings, packets, addenda, and agenda changes |
| `statehouse-monitor` | Track legislative, agency, mandate, preemption, and funding developments |
| `vendor-renewal-watcher` | Watch vendor renewal windows, auto-renewals, escalation, and data-export deadlines |
| `grant-radar` | Monitor grant opportunities, NOFOs, deadlines, eligibility, and strategic fit |
| `council-follow-up-tracker` | Track staff directives, deferred items, promised reports, and open follow-ups |

### Domain Skills (11)

| Skill | Purpose |
|-------|---------|
| `municipal-code-analysis` | Code interpretation, cross-referencing, hierarchy of authority |
| `parliamentary-procedure` | Robert's Rules, motions, voting procedures |
| `land-use-zoning` | Zoning, variances, form-based codes, inclusionary zoning, TIF |
| `public-finance` | Fund accounting, budgets, debt, pension/OPEB, CIP, fiscal impact |
| `intergovernmental-relations` | Home rule, preemption, grants, regional cooperation |
| `policy-evaluation` | Bardach framework, logic models, stakeholder analysis, decision matrices |
| `open-meetings-foia` | OMA compliance, FOIA, virtual meetings, records retention, social media |
| `council-communication` | Staff reports, ordinances, resolutions, minutes, amendment conventions |
| `ethics-conflicts` | Conflict of interest, recusal, gift restrictions, financial disclosure |
| `vendor-procurement` | Vendor lock-in, build-vs-buy, technical decomposition, contract terms, software alternatives and replacement tiers |
| `civicaide-mcp` | Optional: how to use the CivicAide connection when a municipality has one (points to the server's own instructions) |

### Data Flow

```
User command/watch run → Read the request (ask only if genuinely ambiguous) → Load municipal.local.md → Load state reference (state-references/{state}.md) → Retrieve documents (upload or MCP) → Reference skills → Structured Markdown output with source tags and a "What was not checked / not on file" list
```

### MCP Server Connections

Configured locally in ignored `.mcp.json`, with `.mcp.example.json` as the tracked template. **Optional connectors:**
- `municipal-code` — Municode lookup via [MunicipalMCP](https://github.com/Skatterbrainz/MunicipalMCP). The command path is machine-specific and must be updated per-installation.
- `document-management` — Box HTTP MCP endpoint (`https://mcp.box.com`) for agenda packets, staff reports, FOIA records, and standing documents when the user's Box access/authentication is available. Treat as optional/experimental and provide uploaded-document fallback.
- `civicaide` — CivicAide's read-only record connection (`https://app.civicwork.ai/api/mcp`), only for an official whose municipality uses CivicAide and who has been granted membership there (anyone else gets a 401). The `civicaide-mcp` skill is the single place that explains it, and it defers to the server's own instructions and `about_this_connection` for the tool list. Do not copy tool names or tool lists into other skills: a workflow skill says at most "if the CivicAide connection is available, see `civicaide-mcp`".

**Planned** (referenced in skills as "Planned connectors" — plugin works without these):
- `agenda-management` — legislation tracking, meeting schedules
- `communication` — team messaging
- `project-tracking` — action item tracking

### Hooks

Defined in `hooks/hooks.json`. The plugin uses event hooks for automated checks:

- **SessionStart** — `scripts/check-config.sh` runs at the start of every session. Checks three things:
  1. Does `municipal.local.md` exist? If not → prompts user to configure
  2. Is the state field populated? If not → warns
  3. Does a state reference exist for the configured state? If not → warns that compliance guidance will be general only

The hook is silent on the happy path (configured municipality with state reference available).

## Working with This Codebase

### Configuration Is Central

All workflows depend on `municipal.local.md` being customized with municipality-specific information. `municipal.local.example.md` is the tracked generic template; Cowork's "Customize plugin settings" flow or the `setup-municipality` agent creates the ignored local `municipal.local.md` file. The template includes sections for: municipality basics, council structure, code references, agenda management, TIF districts, budget context, fiscal impact thresholds, policy priorities, ethics/disclosure rules, contacts, committees, procedural notes, and regional context.

### Adding New Workflow Skills

Follow the existing pattern in `skills/your-skill-name/SKILL.md`:
1. Define trigger and description
2. Specify required inputs
3. Say how the workflow starts from the request (see "Scoping" below) — no fixed list of opening questions
4. Load Municipal Context step (load `municipal.local.md`)
5. Document step-by-step workflow
6. Include structured output template (with "omit if N/A" guidance for optional sections)
7. Include **Analysis Boundaries** section in output template if the skill produces analysis someone might act on (see "Single-Instance Disclosure" above)
8. Say which claims need a source tag, and end the output template with "What was not checked / not on file" (see "Receipts" below)
9. Add `## Skills Referenced` listing primary and secondary skills
10. Add `## Related Skills` pointing to complementary skills
11. Add `## Notes` with edge cases and graceful degradation
12. Update README.md command table

### Adding New Skills

Create a new directory under `/skills/` with a `SKILL.md` file containing:
1. YAML frontmatter with `description` (tells Claude when to activate)
2. Overview and purpose
3. Conceptual framework / methodology
4. Analysis techniques with step-by-step procedures
5. Source rules for decision-relevant claims (see "Receipts" below)
6. Output template (for skills producing formal analyses)
7. Quality standards and common pitfalls
8. `## Related Skills` cross-referencing 2-4 related skills
9. `## Using Connected Tools` (active tools + "Planned connectors" section)
10. `## Municipal Configuration` listing relevant `municipal.local.md` fields
11. State-reference freshness guidance when the skill touches law or compliance
12. Caveats and limitations
13. Update README.md skills table

### Output Conventions

All command outputs follow consistent patterns:
- The answer or executive summary at top
- Attention tiers named in words (for example "Needs close review / Standard review / Routine"), each assignment followed by its reason and source. No colored-dot emoji: a red dot reads as a verdict, and the reason is what the reader needs
- Tables for comparisons
- Legal disclaimers where appropriate
- "Next Steps" or "Recommended Actions" section
- Omit sections where data is unavailable rather than generating boilerplate
- Close with **What was not checked / not on file**

### Scoping

A workflow starts from what the user asked. When the request and the materials make the job clear, do it. Ask a question first only when the answer would change what gets produced and can't be inferred from the request, the materials or `municipal.local.md`, and then ask one short question, not a list. When a reasonable default exists, take it and say so in one line at the top ("Treated this as a renewal review; say so if it's a new procurement"), so the user can redirect without having been interrogated.

Why: the earlier skills opened every run with three or four scoping questions. An official who uploads a packet and says "prep me for Wednesday" has already scoped the work, and questions they must answer before seeing anything are a cost, not a courtesy.

### Receipts: sources and "not checked"

A reader should be able to check any claim that matters without trusting the model's opinion of itself. So outputs carry sources, not self-graded confidence.

**Source tags.** Decision-relevant claims (dollar figures, dates and deadlines, vote and notice requirements, code or statute references, contract terms, staff recommendations, peer-city facts) carry a short tag naming where the claim can be read:

- `[packet p.14]`, `[staff memo p.2]`, `[contract §8.3]`, `[quote p.4]` — the supplied document and the page, section or clause. Every dollar figure gets one of these. For the figures and terms a decision turns on, quote the source's own words briefly ("not to exceed $417,079.08" [packet p.3]).
- `[municipal-code §2.40.010]` — a code section actually retrieved in this session.
- `[state-reference/IL, last verified 2026-03-01]` — the state reference file, with its date. If the file is past its freshness window, say so where it is used.
- `[web: example.gov/page, retrieved 2026-11-30]` — a public web page actually opened in this session.
- `[municipal.local.md]` — the municipality's own configuration.
- `[arithmetic on p.3 and p.9]` — a number this analysis computed from printed figures. Say it is the analysis's arithmetic, not the city's statement.
- `[not in the materials]` — the claim has no source in what was supplied. Use this on general background and estimates, and prefer leaving a field as "not stated in the packet" over filling it with an estimate.

**Statutes and code.** Cite a statute or code section only when it is printed in the supplied materials or in the state reference, and tag which. When neither has it, write "confirm the governing statute with the clerk or attorney" in place of a citation. A citation supplied from memory looks exactly like a verified one, which is why it is not allowed.

**No self-graded confidence.** Do not append "Confidence: High/Medium/Low" or similar grades. The grade is the model's guess about its own reliability and readers treat it as measurement. The source tag, or the plain statement that there is no source, does the same job honestly.

**What was not checked / not on file.** Every workflow output ends with this section. It is a plain list of:
- materials the analysis expected and did not have (no staff memo for item 7; packet pages 21 to 93 not supplied; contract referenced but not attached)
- sources that were unavailable (municipal code not looked up; web research not available; state reference past its freshness window or missing)
- claims above that rest on inference or arithmetic rather than a printed source
- questions only staff, the clerk or the attorney can answer

Write "Nothing identified" only if that is true after looking. This section is the reader's map of where to look next, so it is specific to this run, never boilerplate.

Routine descriptive content (item titles, meeting dates, who presents) doesn't need tagging.

### Single-Instance Disclosure (Verification Line)

This plugin runs as a single AI instance — one model, one pass, one perspective. That's appropriate for many tasks (information gathering, document synthesis, procedural guidance) but insufficient for high-stakes policy decisions.

Commands include a **verification disclosure** when their output approaches the boundary of what a single instance can responsibly provide. The disclosure:

1. **Acknowledges the limitation** — this analysis was not adversarially tested, independently verified, or produced through multi-perspective deliberation
2. **Identifies what specifically needs deeper treatment** — not a generic warning, but a list of the specific claims, conclusions, or recommendations that would benefit from further verification
3. **Points to the next level** — PolicyAide's multi-agent deliberation framework, attorney review, staff analysis, or other appropriate escalation

**When to include the disclosure:**
- Policy research in **Decision-focused** or **Comprehensive** mode
- Ordinance analysis classified as Significant or Major
- Meeting prep items marked "Needs close review" that involve code amendments, significant fiscal impact, or legal risk
- Any output that includes a recommendation the user might act on directly

**When it's not needed:**
- Quick scans and exploratory research (informational, not decision-driving)
- A quick agenda rundown (summary, not analysis)
- Constituent responses (communication, not policy)
- Factual lookups (what does the code say about X)

The verification disclosure is separate from, and in addition to, the "What was not checked / not on file" list: that list says what the analysis did not look at; the disclosure says which conclusions deserve a second reviewer even though they were looked at.

The disclosure is not a liability disclaimer — it's a design principle. The plugin knows its own limits and says so. This is what responsible AI deployment looks like in government.

### Cross-References

- Every skill has a `## Related Skills` section referencing 2-4 related skills
- Every command has `## Skills Referenced` (primary + secondary skills) and `## Related Skills`
- Maintain these when adding or modifying skills/commands
- See `CivicWorkPluginReference.md` for the full command → skill mapping table

### State-Specific Content — Two-Layer Architecture

Skills provide **state-agnostic frameworks** (analytical workflows, professional standards, output templates). State-specific statutory requirements live in **`state-references/`**.

```
Layer 1: Skills (frameworks)     — How to analyze. Same for all states.
Layer 2: State references        — What the law says. Unique per state.
Layer 3: municipal.local.md      — Municipality-specific config. Unique per deployment.
```

**State reference documents** (`state-references/{STATE}.md`) contain:
- Freshness metadata (`last_verified`, `freshness_window_days`, `verified_against`)
- Statutory citations with section numbers
- Deadlines, thresholds, and penalties
- Procedural requirements
- Common compliance failures
- Institutional resources (state league, comptroller, etc.)
- Preemption landscape

**When providing compliance guidance**, domain skills:
1. Load the state reference for the user's state (from `municipal.local.md`)
2. Apply all statutory requirements, deadlines, and thresholds from the state reference
3. Check freshness metadata when present
4. If no state reference exists, note the limitation and recommend verification with legal counsel
5. If the state reference is stale, use it as background only and recommend verification against current statutes or qualified legal counsel before relying on it

**Currently available**: `state-references/IL.md` (Illinois). Additional states can be contributed by following the IL.md structure as a template.

**What goes where**:
- **Statute, deadline, threshold, penalty** → state reference
- **Framework, methodology, output template** → skill file
- **Council structure, contacts, fiscal context** → `municipal.local.md`

## Known Pitfalls

### plugin.json `author` field must be an object

Claude Desktop strictly validates the plugin.json schema. The `author` field **must** be an object with a `name` property — a plain string will fail validation silently and crash the entire Plugins management page (not just this plugin, but all plugins).

```json
"author": "CivicWork"              // WRONG — breaks the Plugins page
"author": { "name": "CivicWork" }  // CORRECT
```

### MCP placeholder entries propagate and persist

When a plugin with `.mcp.json` entries is uploaded to Claude Desktop, those entries get written to three places:

1. The global config (`~/Library/Application Support/Claude/claude_desktop_config.json`) — prefixed as `municipal-governance:<name>`
2. The marketplace copy inside `local-agent-mode-sessions/.../cowork_plugins/marketplaces/local-desktop-app-uploads/municipal-governance/.mcp.json`
3. The cache copy inside `local-agent-mode-sessions/.../cowork_plugins/cache/local-desktop-app-uploads/municipal-governance/<version>/.mcp.json`

If the project `.mcp.json` is later cleaned, the uploaded copies and global config are **not** updated automatically. Stale entries will cause persistent error banners in Claude Desktop. To fully remove them, all three locations must be cleaned manually.

### .mcp.json is local and machine-specific

The tracked `.mcp.example.json` shows the optional `municipal-code`, `document-management` and `civicaide` connector shapes. Each deployment should copy it to ignored `.mcp.json` and update local MunicipalMCP paths and authentication-dependent connectors. Other connector categories are referenced in skills as planned integrations but are not yet wired — the plugin works without them.

## Evals

`docs/evals/` holds the rubric and results for the skill evals. The rubric is three pass/fail checks on a skill's output for a real packet excerpt: every dollar figure cites a source page, no statutory citation that isn't in the supplied materials or the state reference, and an explicit "What was not checked / not on file" list. Raw outputs and run prompts live in the ignored `evals-local/` folder. When a core skill's text changes materially, re-run its scenarios and add a dated results note rather than editing an old one.

## Prompt style for skill text

Skill text is read by current frontier models, which follow plain instructions closely. Write it as you would brief a capable colleague:

- State a rule once, in sentence case, with its reason. No all-caps emphasis (MUST, NEVER, CRITICAL) and no "think step by step"; emphasis that was once needed now causes over-application.
- Describe the judgment to exercise instead of scripting steps for a task that needs judgment. Keep exact, ordered steps only where the operation is fragile: closed-session and public-records boundaries, external sends, anything destructive, state-reference freshness checks.
- Skill frontmatter `description` text is routing text and is tuned separately; leave its trigger phrasing alone unless a skill is renamed or merged.
- Safeguards stay. Removing emphasis never means removing the rule: confidentiality boundaries, "confirm before anything leaves the workspace", attorney and clerk escalation, and state-reference freshness checks are kept in plain words.
