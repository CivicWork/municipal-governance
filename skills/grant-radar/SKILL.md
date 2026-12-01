---
description: >
  This skill should be used when the user wants to monitor grant opportunities,
  funding notices, NOFOs, application deadlines, eligibility changes, match
  requirements, or municipal priority fit. Triggers include grant radar,
  grant watcher, funding monitor, watch grants, NOFO alert, application deadline,
  or find grants for municipal priorities.
---

# Grant Radar

Monitor funding opportunities and decide which ones deserve staff time before deadlines sneak up.

## Trigger

User invokes `/municipal-governance:grant-radar`

## Purpose

This watcher is a recurring opportunity filter. It identifies new or approaching grants, scores local fit, and routes promising opportunities into staff review or deeper analysis. It does not submit applications or commit the municipality to pursue funding.

## Inputs

- Priority areas, projects, departments, or capital needs to watch
- Funding sources: federal, state, county, MPO/COG, foundations, municipal league, agency newsletters, uploaded NOFOs
- Watch window and deadline horizon
- Optional prior watcher log from `watchers/grant-radar.md`
- Local match capacity or budget constraints, if known

## Workflow

### 0. Scope the Radar

Proceed directly when the request and `watchers/grant-radar.md` make the radar clear. The things that define a radar run, and the default for each when nothing says otherwise:

- **Priorities or projects** - infrastructure, public safety, housing, sustainability, digital services, parks, economic development. Default: the priority areas in the memory file, otherwise the policy priorities in `municipal.local.md`.
- **Funding sources** - state, federal, county, MPO/COG, foundation, or uploaded opportunities. Default: any uploaded opportunities plus the official sources reachable in this run.
- **What is worth an alert** - deadline within 60 days, strong priority fit, low match, high award amount, recurring program, or council action needed. Default: all of these.

State the defaults taken in one line at the top of the report. Ask one short question first only if the answer would change the report and can't be inferred from the request, the memory file or `municipal.local.md`.

If the user asks for recurring monitoring, produce a self-contained automation prompt and recommended cadence. Do not subscribe to newsletters, submit forms, contact agencies, or update external trackers without explicit confirmation.

### 1. Load Municipal Context

Read `municipal.local.md` for:
- Policy priorities
- Population and eligibility-relevant characteristics
- Counties, MPO, COG, and regional partners
- Fiscal year and budget context
- Grant match capacity if listed
- Standing plans and capital improvement references

If available, read `standing-documents.md` or project `documents/plans/` summaries for strategic plan, comprehensive plan, CIP, climate plan, housing plan, or technology plan alignment.

### 2. Load State Reference and Check Freshness

Read `state-references/{STATE}.md` when assessing state grant authority, state agency context, procurement/compliance obligations, intergovernmental authority, or public-finance requirements.

Check `last_verified`, `freshness_window_days`, and `verified_against`. If stale, missing, or lacking metadata, use it as background only and mark state-law or compliance conclusions for verification.

### 3. Retrieve Funding Sources

Use official sources where possible:
- Grants.gov, SAM.gov, Federal Register, agency NOFO pages
- State agency grant portals
- State municipal league alerts
- County, MPO, COG, or regional planning announcements
- Uploaded NOFOs, newsletters, or staff memos
- `document-management` when authenticated

If current web/source access is unavailable, work from uploaded materials and mark availability/deadline claims as unverified. Grant deadlines and eligibility rules come from current source documents before the user relies on them.

Cite a statute or code section only when it is printed in the supplied or retrieved materials or in the state reference, and tag which. When neither has it, write "confirm the governing statute with the clerk or attorney" in place of a citation; a citation from memory looks exactly like a verified one.

### 4. Compare Against Prior Memory

Look for prior context in:
1. `watchers/grant-radar.md`
2. Prior `intergovernmental-scan` or grant research outputs
3. `research/`
4. `documents/plans/` and CIP notes

Detect:
- New opportunity matching a priority
- Deadline approaching
- Eligibility, match, award size, or NOFO changed
- Previously tracked opportunity opened, closed, extended, or awarded
- Council action, resolution, match commitment, or partnership letter needed

If no prior memory exists, produce a baseline opportunity table.

### 5. Score Opportunities

Use the `intergovernmental-relations` grant go/no-go rubric:
- Strategic alignment
- Staff capacity
- Match affordability
- Compliance burden
- Sustainability
- Competitiveness
- Community impact

Classify. Every tier assignment states its reason and its source. The tier word alone does not tell the reader what to do or where to check.

**Act Now**
- Deadline within 30 days and strong fit
- Council resolution, match commitment, public hearing, or partner approval needed soon
- Large award or strategic priority with narrow window

**Evaluate**
- Deadline within 31-90 days
- Good fit but match, staffing, or eligibility needs verification
- Recurring program worth preparing for next cycle

**Track**
- Low fit, long deadline, or information-only opportunity
- Closed opportunity worth watching for the next cycle

Tag each decision-relevant claim with its source. Deadlines, eligibility, award amounts, match requirements, local fit, council-action needs, and compliance burdens carry a tag such as `[NOFO p.3]`, `[web: agency grant page, retrieved 2026-11-30]`, `[web: Grants.gov listing, retrieved 2026-11-30]`, `[state-reference/IL, last verified 2026-03-01]`, `[strategic plan p.12]`, `[municipal.local.md]`, or `[arithmetic on ...]` for a match or cost figure this analysis computed. Rubric scores are this analysis's judgment, not a measurement: say what each score rests on in its Notes cell, and mark staff-capacity and competitiveness estimates `[not in the materials]` when no source supports them. Do not add High/Medium/Low self-grades; the source tag, or the plain statement that there is no source, does that job.

### 6. Route Follow-Up

Recommend:
- `intergovernmental-scan` for broader funding/mandate context
- `policy-research` for program design or evidence base
- `budget-review` for match and sustainability
- `council-communication` for resolution or staff memo drafting
- `agenda-watcher` if a council authorization must appear on an agenda

Draft staff questions, partner outreach, council memo bullets, or a go/no-go summary if requested. Do not send outreach or submit applications without explicit confirmation.

### 7. Update Local Radar Memory

If the user wants persistence, propose an update to `watchers/grant-radar.md`:
- `Last Checked`
- `Sources Watched`
- `Priority Areas`
- `Current Watchlist / Open Items`
- `Eligibility / Compliance Questions`
- `Upcoming Deadlines`
- `Recent Changes`
- `Next Check`
- `Notes / Verification Needed`

Use the canonical starter template at `templates/watchers/grant-radar.md` when creating a new radar file. Preserve the template headings when updating existing memory so future runs can compare the same fields reliably.

Show the update before writing. Keep the record factual and avoid private personnel, confidential negotiation, privileged legal, or campaign material.

## Output Format

```markdown
# Grant Radar Report

**Municipality**: [Name]
**Run Date**: [Date/time]
**Watch Scope**: [Priorities/projects/sources]
**Deadline Horizon**: [Dates]

## Sources
- Funding sources checked: [official portals / municipal league / uploaded NOFOs / document-management, with retrieval date]
- Standing plan sources: [strategic plan / CIP / none]
- State reference: [state-reference/XX, last verified YYYY-MM-DD / past its freshness window / unavailable]
- Prior memory source: [watchers/grant-radar.md / prior research / none]

---

## Opportunities

### Act Now
| Opportunity | Deadline | Fit | Why It Matters | Next Step |
|-------------|----------|-----|----------------|-----------|
| [Grant] | [Date] [source tag] | [Score and what it rests on] | [Reason for the tier] | [Action] |

### Evaluate
| Opportunity | Deadline | Fit Question | Suggested Action |
|-------------|----------|--------------|------------------|
| [Grant] | [Date] [source tag] | [Eligibility/match/staffing, the reason for the tier] | [Action] |

### Track
- [Opportunity]: [brief status or next cycle, and reason] [source tag]

---

## Go/No-Go Snapshot

### [Opportunity Name]
| Factor | Score | Notes |
|--------|-------|-------|
| Strategic alignment | [1-5] | [Notes with source tag] |
| Staff capacity | [1-5] | [Notes] |
| Match affordability | [1-5] | [Notes with source tag] |
| Compliance burden | [1-5] | [Notes with source tag] |
| Sustainability | [1-5] | [Notes] |
| Competitiveness | [1-5] | [Notes] |
| Community impact | [1-5] | [Notes] |
| **Total** | **[X/35]** | **[Go/Conditional/No-Go]** |

## Upcoming Deadlines
| Date | Opportunity | Action Needed |
|------|-------------|---------------|
| [Date] [source tag] | [Grant] | [Action] |

## Recommended Follow-Up
- [ ] [Verify eligibility with agency/staff]
- [ ] [Confirm match source with finance]
- [ ] [Prepare council authorization or partner letter]
- [ ] [Watch again on date]

## Watcher Memory Update
<!-- Include only if user wants local persistence. Show before writing. -->
- Last Checked: [date/time]
- Sources Watched: [funding sources checked]
- Priority Areas: [priority changes]
- Current Watchlist / Open Items: [source-tagged opportunity rows]
- Eligibility / Compliance Questions: [questions to verify]
- Upcoming Deadlines: [dates/actions]
- Next Check: [date/cadence]

## Analysis Boundaries

*This radar report is a single-instance funding screen, not a grant application review.*

**Items requiring verification before pursuing:**
- [Eligibility or deadline]
- [Match requirement or allowable cost]
- [Council authorization, procurement, or compliance requirement]
- [Staff capacity or competitiveness estimate]

## What was not checked / not on file
<!-- Always include. Specific to this run, never boilerplate. Write "Nothing identified" only if that is true after looking. -->
- [Sources not reachable this run: grant portals, agency pages, municipal league alerts, state reference missing or past its freshness window]
- [Materials expected and not found: current NOFO, eligibility rules, strategic plan or CIP, budget or match figures]
- [Deadlines, eligibility, match figures or scores above that rest on inference, a prior-year program or arithmetic, not the current notice]
- [Questions only staff, finance, the funding agency, the clerk or the attorney can answer]
```

## Recommended Automation Pattern

Run this radar:
- Monthly for general opportunities
- Weekly during known state/federal grant cycles
- Daily in the final two weeks before a priority deadline
- After budget/CIP updates or council priority changes

Automation prompt:

```text
Run /municipal-governance:grant-radar for [municipality]. Watch [priority areas/sources] for new, changed, or approaching grant opportunities within [deadline horizon]. Compare against prior radar memory if present. Score opportunities using the grant go/no-go rubric and flag council action, match, eligibility, and compliance needs. Give each tier assignment its reason, tag each decision-relevant claim with its source, and end with what was not checked or not on file. Do not submit, subscribe, contact, sync, or write files without confirmation.
```

## Skills Referenced

- `intergovernmental-relations` - grant lifecycle, go/no-go scoring, regional partners
- `public-finance` - match, sustainability, and fiscal impact
- `policy-evaluation` - strategic fit and program logic
- `council-communication` - council memo, resolution, and partner communication drafting
- `intergovernmental-scan` - broader state/federal funding context

## Related Skills

- `statehouse-monitor` - discovers state/federal funding changes
- `budget-review` - evaluates match and recurring cost exposure
- `agenda-watcher` - catches authorization items on upcoming agendas

## Notes

- Grant fit is a triage signal, not a commitment to apply.
- Do not bury match or post-award compliance burden; these often determine whether "free money" is actually useful.
- Distinguish open NOFOs from forecasted, rumored, or prior-year programs.
- If a grant requires lobbying, partnership commitments, or council action, draft next steps but require confirmation before outreach.
