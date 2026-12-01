# Municipal Governance Plugin

AI-powered productivity tools for local government elected officials and staff.

## Overview

This plugin automates common workflows for municipal elected officials and staff:

- **Ordinance Analysis**: Review proposed ordinances against existing municipal code
- **Meeting Preparation**: From a quick agenda rundown to a full briefing, with packet page references
- **Policy Research**: Multi-source research with intergovernmental context
- **Budget Review**: Analyze fiscal impacts and budget items
- **Constituent Communications**: Draft responses following municipal communication standards
- **Intergovernmental Scanning**: Monitor state/federal policy impacts on local government
- **Vendor Evaluation**: Analyze vendor contracts, decompose deliverables, assess lock-in, and produce build feasibility specs
- **Peer Comparison**: Put two or more cities' handling of the same contract, policy or project side by side from each city's own record
- **Meeting Close-Out**: Capture votes, follow-ups, and surprises after meetings for persistent institutional memory
- **Watcher Workflows**: Monitor agendas, statehouse activity, vendor renewals, grants, and council follow-ups

## Starter Questions

Once installed (and optionally configured via `municipal.local.md`), try asking:

- *"Quick rundown of this agenda packet: what needs a closer look, with packet pages."*
- *"Prep me for Wednesday's meeting. I'm undecided on items 7 and 12."*
- *"Review this proposed ordinance for fiscal impacts, municipal code questions, and prior history."*
- *"Break down this vendor contract — what are we paying for, what lock-in risks exist, and what should I ask staff before renewal?"*
- *"Draft a plain-language response to a resident asking about this council item (and flag anything that needs staff confirmation)."*
- *"The city next door approved a contract with this same vendor. Compare what each city is buying, for how much, and what each council had in front of it."*
- *"What questions should I confirm with our clerk or city attorney before a public hearing or closed-session motion?"*

## Quick Start

1. **Install** the plugin
2. **Customize** — Click "Customize plugin settings" to configure your municipality. This creates a local `municipal.local.md` file.
3. **Create workspace** — Run the **Setup Project** agent to scaffold a Cowork Project folder
4. **Try it** — Upload an agenda packet and run `/municipal-governance:meeting-prep` (ask for a "quick rundown" if you want the one-page version)

## Installation

### Cowork (Claude Desktop)

1. Download or clone this repository
2. In Cowork, go to **Settings > Plugins > Install from folder**
3. Select the `CivicWorkPlugin` directory
4. The plugin's commands will appear as `/municipal-governance:*`

### Claude Code (CLI)

1. Clone this repository
2. Open Claude Code in the repository directory — plugin files are detected automatically

### Setup (Cowork)

1. **Configure your municipality** — Click **"Customize plugin settings"** on the Cowork home screen. Cowork auto-discovers most municipality info via web search (population, government type, council structure, code provider, meeting schedule) and asks you about what it can't find. This writes a local `municipal.local.md` file.

2. **Create a project workspace** — Run the **Setup Project** agent from the Agents tab. It creates a folder on your computer with the right structure for governance work:

   ```
   ~/Municipal-Governance/{your-city}/
   ├── CLAUDE.md              ← Project instructions (auto-generated)
   ├── documents/
   │   ├── agendas/           ← Drop agenda packets here
   │   ├── budgets/           ← Budget documents, AFRs
   │   ├── contracts/         ← Vendor contracts and renewal notices
   │   ├── ordinances/        ← Proposed ordinances under review
   │   └── plans/             ← Comprehensive plan, strategic plan, CIP
   ├── meeting-notes/         ← Post-meeting summaries and action items
   ├── research/              ← Saved policy research
   └── watchers/              ← Local watcher memory files
       ├── agenda-watcher.md
       ├── statehouse-monitor.md
       ├── vendor-renewal-watcher.md
       ├── grant-radar.md
       └── council-follow-up-tracker.md
   ```

   Then point Cowork to it: **"Work in a project" → "+" → "Use an existing folder"** → select the created folder.

3. **(Optional) Configure connectors** — See [Connectors](#connectors) below to enable live municipal code lookup, document retrieval, or the CivicAide record if your municipality uses CivicAide.

### Setup (Claude Code CLI)

1. Run the **Setup Municipality** agent — it walks you through the full configuration interactively, uses `municipal.local.example.md` as the starting template when needed, writes a local `municipal.local.md`, and offers to create a project workspace at the end.
2. Or copy `municipal.local.example.md` to `municipal.local.md` and edit it manually.
3. Optional connectors are configured locally by copying `.mcp.example.json` to `.mcp.json` and updating machine-specific paths.

### Why a Project Workspace?

The plugin provides analytical tools. The project workspace provides **persistent memory**. With a Cowork Project, Claude remembers prior meeting decisions, research, and your preferences across sessions — building institutional knowledge over time. Without it, every conversation starts fresh.

### Watcher Memory

The Setup Project agent seeds `watchers/*.md` from canonical starter templates in `templates/watchers/`. Each watcher memory file keeps the same simple shape: purpose, last checked, sources watched, current watchlist or open items, recent changes, next check, and notes or verification needed.

Watcher memory is meant to be factual, source-tagged, and public-record-adjacent. Keep campaign strategy, privileged legal advice, closed-session substance, confidential personnel details, private constituent casework, and sensitive negotiation strategy out of these files. Watcher workflows may draft notifications, outreach, or external updates, but they do not send, submit, sync, or post anything without explicit confirmation.

## Commands

| Command | Description |
|---------|-------------|
| `/municipal-governance:analyze-ordinance` | Analyze proposed ordinances against municipal code |
| `/municipal-governance:meeting-prep` | Meeting briefings at any depth: a quick agenda rundown, a standard briefing, or a comprehensive one |
| `/municipal-governance:policy-research` | Multi-source policy research workflow |
| `/municipal-governance:constituent-response` | Draft constituent communications |
| `/municipal-governance:budget-review` | Analyze budget items and fiscal impact |
| `/municipal-governance:intergovernmental-scan` | Scan state/federal policy impacts |
| `/municipal-governance:vendor-evaluate` | Evaluate vendor contracts, assess lock-in, and spec open-source alternatives |
| `/municipal-governance:peer-comparison` | Compare how peer cities handled the same vendor, contract, policy or project, city by city |
| `/municipal-governance:meeting-close-out` | Record meeting outcomes, follow-ups, and briefing-book updates |
| `/municipal-governance:agenda-watcher` | Monitor upcoming agendas, packets, addenda, and agenda changes |
| `/municipal-governance:statehouse-monitor` | Track state/federal bills, mandates, preemption risks, and agency updates |
| `/municipal-governance:vendor-renewal-watcher` | Watch contract renewals, auto-renewal windows, escalation, and data-export deadlines |
| `/municipal-governance:grant-radar` | Monitor grants, NOFOs, deadlines, eligibility, match, and strategic fit |
| `/municipal-governance:council-follow-up-tracker` | Track staff directives, deferred items, promised reports, and open meeting follow-ups |

## Configuration

The plugin uses a three-layer architecture:

| Layer | File | What it contains |
|-------|------|-----------------|
| **Municipality config template** | `municipal.local.example.md` | Generic starter fields for a new municipality |
| **Municipality config** | `municipal.local.md` | Your council structure, contacts, fiscal context, priorities |
| **State reference** | `state-references/{STATE}.md` | Statutory requirements, deadlines, thresholds, penalties |
| **Skills** | `skills/*/SKILL.md` | Analytical frameworks (state-agnostic) |

**`municipal.local.md`** is created when you customize the plugin. It includes: municipality name, state, government type, council structure, meeting schedule, code provider, budget context, fiscal thresholds, policy priorities, contacts, and committee structure.

Local deployment files are intentionally ignored by git and should not be included in public distribution zips: `municipal.local.md`, `official.local.md`, `standing-documents.md`, `briefing-book.md`, and `.mcp.json`. Share `municipal.local.example.md` and `.mcp.example.json` as portable templates instead.

**State references** provide jurisdiction-specific statutory content — statute citations, compliance deadlines, dollar thresholds, penalty structures, and institutional resources. Currently available: **Illinois** (`state-references/IL.md`). Additional states can be contributed by following the IL.md structure as a template.

The plugin works for **any US municipality**. State references add precision for compliance-critical areas; without one for your state, skills provide general framework guidance with a recommendation to verify state-specific requirements with legal counsel.

## Skills

The plugin includes 11 domain expertise modules (25 skills in all: 14 commands plus these 11). You don't invoke these directly — Claude activates them automatically based on what you're working on.

| Skill | What it covers | Example prompt |
|-------|---------------|----------------|
| `municipal-code-analysis` | Code interpretation, cross-referencing, MunicipalMCP tool reference | "Does this amendment conflict with Chapter 19?" |
| `parliamentary-procedure` | Robert's Rules, scripted chair language, quasi-judicial hearings | "What do I say to open a public hearing?" |
| `land-use-zoning` | Zoning, variances, TIF districts, form-based codes, inclusionary zoning | "Walk me through the variance criteria for this parcel" |
| `public-finance` | Budgets, fund accounting, debt, pension/OPEB, CIP planning | "What's the pension impact of this staffing proposal?" |
| `intergovernmental-relations` | Home rule, preemption decision tree, IGA evaluation, grant scoring | "Should we pursue this grant opportunity?" |
| `policy-evaluation` | Bardach framework, logic models, decision matrices, stakeholder analysis | "Evaluate these three approaches to short-term rentals" |
| `open-meetings-foia` | Procedural orientation on OMA and FOIA frameworks + questions for your clerk or city attorney (not a legal compliance checker) | "What should I confirm with our clerk before going into closed session?" |
| `council-communication` | Staff reports, ordinances vs resolutions, legal drafting, constituent triage | "Should this be an ordinance or a resolution?" |
| `ethics-conflicts` | Conflicts of interest, recusal procedures, gift rules, financial disclosure | "Do I need to recuse myself from this vote?" |
| `vendor-procurement` | Vendor lock-in, build-vs-buy, technical decomposition, contract terms, software alternatives and replacement tiers | "Should we renew this contract or build our own?" |
| `civicaide-mcp` | Optional: how to use the CivicAide record connection, if your municipality uses CivicAide | "What did we pay this vendor last month, and how did the vote go?" |

## Connectors

The plugin can optionally connect to external data sources via MCP servers. Copy `.mcp.example.json` to `.mcp.json` for a local deployment, then update any machine-specific paths.

| Connector | Description | Provider |
|-----------|-------------|----------|
| `municipal-code` | Search and retrieve municipal code sections (7 tools) | [MunicipalMCP](https://github.com/Skatterbrainz/MunicipalMCP) (Municode API) |
| `document-management` | Retrieve agenda packets, staff reports, FOIA records, and standing documents when available | Box MCP HTTP endpoint (`https://mcp.box.com`) |
| `civicaide` | Optional, only if your municipality uses CivicAide: read your city's packets, briefs, minutes, votes, budget book and payments, and other cities' posted public record | CivicAide MCP (`https://app.civicwork.ai/api/mcp`) |

`municipal-code` requires a local MunicipalMCP installation and machine-specific paths in `.mcp.json`. `document-management` is shown in the example as an optional Box MCP endpoint and depends on account access/authentication. Without connectors, commands work with uploaded documents, and say plainly what they did not have.

### Optional: CivicAide MCP (if your municipality uses CivicAide)

[CivicAide](https://civicwork.ai) is CivicWork's hosted platform. If your municipality uses it and you are a verified member there, you can connect its read-only record to Claude:

1. Add the `civicaide` entry from `.mcp.example.json` to your local `.mcp.json` (or add `https://app.civicwork.ai/api/mcp` as a custom connector in Claude's settings).
2. Sign in with your CivicAide account when prompted.
3. Ask Claude what the connection holds for your city. The connection describes itself; the `civicaide-mcp` skill tells Claude how to use it well.

The connection is entirely optional. It is not a public service: someone who is not a verified member of a municipality on CivicAide is refused at sign-in. Nothing in this plugin requires it, every command works from uploaded documents and public sources, and the watcher workflows (agendas, statehouse, vendor renewals, grants, follow-ups) run on their own for any city. Where the connection is present, `peer-comparison` and the other workflows can read the record directly instead of asking you to upload it.

## How It Works

1. You run a command (e.g., `/municipal-governance:meeting-prep`) and upload a document
2. Claude starts from what you asked. If your request is clear it gets to work, and it asks a question first only when the answer would change what it produces
3. Claude loads your municipality's configuration from `municipal.local.md` and the applicable state reference from `state-references/`
4. Relevant skills activate automatically based on the subject matter
5. You get structured output where the items needing attention are named with the reason, dollar figures and other key claims carry the page they were read from, and a closing **What was not checked / not on file** list says what the analysis did not have. No self-graded confidence scores: you get the source, or a plain statement that there isn't one
6. For high-stakes items, the output includes an **Analysis Boundaries** section — a transparent disclosure of what the analysis can and cannot responsibly conclude as a single AI instance, with specific recommendations for verification (attorney review, staff confirmation, or escalation to PolicyAide's multi-agent deliberation framework)

### Why Analysis Boundaries Matter

Most AI tools pretend they can handle everything. This plugin tells you when it's not enough. A single AI instance is great for research, organization, and synthesis — but policy decisions with real fiscal, legal, or community impact deserve adversarial testing, independent verification, and human judgment. The plugin knows its own limits and says so.

## License

Apache 2.0 License — Built by [CivicWork](https://civicwork.ai)
