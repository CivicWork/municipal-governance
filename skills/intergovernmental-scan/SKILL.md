---
description: >
  This skill should be used when the user needs to scan state and federal
  policy developments for impacts on local government. Triggers include
  any mention of state legislation affecting municipalities, federal
  mandates, intergovernmental policy monitoring, legislative session
  tracking, preemption alerts, grant opportunities, or when the user
  needs to understand how actions at other levels of government affect
  their municipality.
---

# Intergovernmental Scan

Scan state and federal policy developments for impacts on local government.

## Trigger

User invokes `/municipal-governance:intergovernmental-scan`

## Inputs

- Scan scope (state legislative session, federal actions, specific topic)
- Policy areas of interest
- Time period
- Urgency/priority filter

## Workflow

### 1. Load Municipal Context

Check `municipal.local.md` for:
- State
- Home rule status
- Policy priorities
- Regional context (county, MPO, COG)

### 2. Load State Reference and Check Freshness

Read `state-references/{STATE}.md` for the current home rule, preemption, mandate, grant, and state-agency context relevant to the scan.

Check `last_verified`, `freshness_window_days`, and `verified_against`. If the state reference is stale, missing, or lacks metadata, use it only as background and verify current bill status, effective dates, and preemption claims against official legislature, agency, or municipal league sources before treating them as current.

### 3. Determine Scan Parameters

Infer the scope from the request and `municipal.local.md` and proceed directly when it is clear. Ask one short question only if the scope can't be inferred and the answer would change the scan. Otherwise take the reasonable default (a topic-focused scan when a topic is named, otherwise recent developments across the municipality's policy priorities) and state it in one line at the top of the report.

**Scope Options**:
- Full legislative session scan
- Specific bill/action analysis
- Topic-focused scan
- Deadline-driven scan (upcoming effective dates)

**Priority Tiers** (named in words; each assignment states its reason and source):
- Critical: direct mandate or preemption
- Significant: significant impact likely
- Monitoring: informational or opportunity

### 4. Source Identification

**State Sources**:
- State legislature website
- State municipal league
- Governor's office
- State agency rules
- Attorney General opinions

**Federal Sources**:
- Congress.gov
- Federal Register
- OMB/White House
- Agency announcements
- National League of Cities
- U.S. Conference of Mayors

**Regional Sources**:
- County actions
- MPO/COG activities
- Neighboring jurisdictions
- Special districts

### 5. Conduct Scan

For each relevant development, capture:
- What it is (bill, rule, action)
- Status (proposed, passed, enacted, effective)
- Impact on municipalities
- Timeline (effective dates, comment periods)
- Required local action
- Advocacy opportunity

### 6. Categorize Findings

**Mandates**
- New requirements on municipalities
- Compliance deadlines
- Cost implications
- Implementation guidance

**Preemption**
- Areas where local authority limited
- Existing local ordinances affected
- Workaround possibilities

**Funding/Grants**
- New funding opportunities
- Changes to existing programs
- Application deadlines
- Eligibility requirements

**Authority Changes**
- New powers granted
- Expanded or restricted authority
- Optional adoptions

**Regulatory Changes**
- State agency rules
- Federal regulations
- Compliance requirements

### 7. Generate Scan Report

Tag each decision-relevant claim with its source. Bill status, effective dates, preemption conclusions, mandate and compliance requirements, fiscal estimates, grant deadlines, and recommended local actions each carry a short tag naming where the claim can be read: `[web: legislature.example.gov/bill, retrieved 2026-11-30]` for a legislature, agency, Federal Register or municipal league page actually opened in this session, `[state-reference/IL, last verified 2026-03-01]`, `[municipal-code §2.40.010]` (a section actually retrieved in this session), `[municipal.local.md]`, `[arithmetic on ...]` for a number this analysis computed (say it is the analysis's arithmetic), or `[not in the materials]` for background and estimates with no source. Because bill status ages quickly, the retrieval date is part of the tag. Do not add High/Medium/Low confidence grades: a grade is a guess about the analysis's own reliability, and the source tag, or the plain statement that there is no source, does the job honestly.

Cite a bill number, statute or code section only when it is printed in the supplied or retrieved materials or in the state reference, and tag which. When neither has it, write "confirm the governing statute with the clerk or attorney" in place of a citation, because a citation supplied from memory looks exactly like a verified one.

## Output Format

```markdown
# Intergovernmental Scan Report

**Scan Period**: [Dates]
**State**: [State]
**Focus Areas**: [List if specific]
**Report Date**: [Date]

## Sources
- State reference: [state-reference/XX, last verified YYYY-MM-DD / stale / unavailable]
- Current legislative sources checked: [state legislature / municipal league / Congress.gov / Federal Register, with retrieval dates]

---

## Executive Summary

**Key Headlines**:
- [Most important finding 1]
- [Most important finding 2]
- [Most important finding 3]

**Action Required By [Date]**:
- [Time-sensitive item]

**Advocacy Alerts**:
- [Pending legislation requiring attention]

---

## Critical Items

### [Bill/Action Name]

**Tier**: Critical - [reason for the tier, e.g., "imposes a new reporting mandate with a fixed deadline"] [source tag]
**Type**: [Mandate / Preemption / Funding / Authority]
**Status**: [Introduced / Committee / Passed / Signed / Effective] [web: URL, retrieved YYYY-MM-DD]
**Effective Date**: [Date] [source tag]

**What It Does**:
[Clear description of the action]

**Impact on [Municipality]**:
[Specific local impact analysis] [source tag; say where the impact is this analysis's inference rather than a printed statement]

**Required Local Action**:
- [ ] [Action item with deadline]
- [ ] [Action item with deadline]

**Cost Implications**: [Fiscal impact with source tag, or "not stated in the sources"]

**Advocacy Position**: [Support/Oppose/Monitor/Amend]

**Resources**:
- [Link to bill text]
- [Municipal league analysis]

---

## Significant Items

### [Bill/Action Name]

[Same format as above, potentially condensed, including the tier reason and source tags]

---

## Monitoring Items

| Item | Type | Status | Impact | Why monitoring | Next Action | Source |
|------|------|--------|--------|----------------|-------------|--------|
| [Name] | [Type] | [Status] | [Brief impact] | [Reason] | [Watch/Comment/etc.] | [web: URL, retrieved YYYY-MM-DD] |

---

## By Topic Area

### Revenue and Finance
- [Item 1]: [Brief description and status]
- [Item 2]: [Brief description and status]

### Land Use and Development
- [Items]

### Public Safety
- [Items]

### Employment and Personnel
- [Items]

### Environment and Utilities
- [Items]

### Transportation
- [Items]

### [Other relevant categories]

---

## Funding Opportunities

### [Program Name]
**Amount Available**: $[X] [source tag]
**Eligible Uses**: [Description]
**Application Deadline**: [Date] [source tag]
**Local Match**: [Requirements]
**Status**: [Open/Upcoming/Closed]
**Fit for [Municipality]**: [Strong / Possible / Weak, with the reason and the eligibility source]

---

## Upcoming Deadlines

| Date | Item | Action Required |
|------|------|-----------------|
| [Date] | [Item] | [Action] |

---

## Advocacy Recommendations

### Support
| Item | Reason | Action |
|------|--------|--------|
| [Bill] | [Why support] | [Contact legislator/testify/etc.] |

### Oppose
| Item | Reason | Action |
|------|--------|--------|
| [Bill] | [Why oppose] | [Action] |

### Seek Amendment
| Item | Concern | Proposed Amendment |
|------|---------|-------------------|
| [Bill] | [Issue] | [Suggested change] |

---

## Regional Coordination Notes

### County Actions
- [Relevant county actions]

### MPO/COG Updates
- [Regional planning updates]

### Neighboring Jurisdictions
- [Actions by nearby communities that may affect [Municipality]]

---

## Next Steps

### Immediate Actions (This Week)
1. [Action item]
2. [Action item]

### Short-Term (This Month)
1. [Action item]
2. [Action item]

### Ongoing Monitoring
- [Items to continue watching]

---

## Source List

- [State Legislature]: [URL]
- [Municipal League]: [URL]
- [Federal Source]: [URL]

## Analysis Boundaries
<!-- Include when the scan flags Critical-tier mandates, preemption risks, statutory deadlines, grant commitments, or recommended advocacy positions. Omit for a purely informational quick scan. -->

*This intergovernmental scan was produced by a single AI instance using sources available at scan time.*

**Items requiring verification before local action:**
- [Bill status or effective date that should be checked against the official legislative source]
- [Preemption or authority conclusion that should be reviewed by the municipal attorney]
- [Fiscal or grant-match estimate that should be confirmed by finance staff]

**Recommended verification steps:**
- [ ] Confirm current status and effective dates on official state/federal sources
- [ ] Municipal attorney review of preemption, authority, or compliance conclusions
- [ ] Staff confirmation of implementation timeline, fiscal impact, or grant eligibility

## What was not checked / not on file
- [Sources not checked or unavailable - e.g., web research not available; official bill page not opened; federal sources not scanned; state reference past its freshness window or missing]
- [Materials not on file - e.g., bill text not read in full; municipal league analysis not found; local ordinances possibly affected not looked up]
- [Claims above that rest on inference or arithmetic rather than a printed source, such as local impact or cost]
- [Questions only staff, the clerk or the attorney can answer]

---

*Scan prepared [date]. Legislative status changes rapidly.
Verify current status before taking action.*
```

## Scan Variations

### Quick Weekly Scan
- Focus on new developments only
- 1-page summary
- Action items only

### Session Summary
- End-of-session comprehensive review
- All enacted legislation
- Effective dates calendar
- Implementation checklist

### Topic Deep Dive
- Single issue comprehensive analysis
- Historical context
- Multi-state comparison
- Implementation options

## Skills Referenced

- `intergovernmental-relations` — preemption analysis, home rule, grants, regional cooperation
- `policy-evaluation` — impact assessment for proposed state/federal actions
- `public-finance` — fiscal impact of mandates, grant opportunities, revenue sharing changes

## Notes

- **Preemption threat monitoring**: Check the freshness-reviewed state reference in `state-references/` for the preemption landscape, then verify pending bills against official legislative sources because bill numbers and status age quickly. Place preemption bills affecting local authority in the Critical tier, with the reason and source.
- Use web search for current legislative status
- Cross-reference multiple sources for accuracy
- Note effective dates prominently
- Distinguish enacted from pending
- Flag items requiring attorney review
- Close every scan, including a quick weekly scan, with "What was not checked / not on file"
- Include advocacy opportunities
- Update regularly during legislative sessions

## Related Skills

- `policy-research` — for deeper research into specific state/federal policy areas
- `budget-review` — for fiscal impact analysis of mandate or funding changes
- `analyze-ordinance` — if state action requires a local ordinance response
