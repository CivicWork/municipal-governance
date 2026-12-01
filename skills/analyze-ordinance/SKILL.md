---
description: >
  This skill should be used when the user needs to review, analyze, or
  evaluate a proposed ordinance against the municipality's existing code,
  policy priorities, and procedural requirements. Triggers include any
  mention of ordinance analysis, proposed ordinance review, code amendment
  evaluation, ordinance impact assessment, or when preparing a briefing
  on pending legislation for council deliberation.
---

# Analyze Ordinance

Review a proposed ordinance against the municipality's existing code, policy priorities, and procedural requirements.

## Trigger

User invokes `/municipal-governance:analyze-ordinance`

## Inputs

- Ordinance text (file upload, URL, or pasted text)
- Context: sponsoring department/councilmember, stated purpose, timeline

## Workflow

When the ordinance text and the request make the job clear, proceed directly. Ask one short question only if the answer would change the analysis and can't be inferred from the request, the materials or `municipal.local.md`. Otherwise take the reasonable default and state it in one line at the top of the output so the user can redirect.

### 1. Load Municipal Context

Look for the municipality's configuration in local settings (`municipal.local.md`).
If not found, infer what you can from the ordinance text itself and proceed with a general analysis, stating in one line at the top which of these were assumed or unknown. Ask only if the state can't be inferred, since the legal framework depends on it:
- State (for legal framework)
- Home rule status
- Government type

### 2. Load State Reference and Check Freshness

When the municipality's state is known, read `state-references/{STATE}.md` before making legal-authority, preemption, public-process, or state-compliance claims.

Check the state reference metadata:
- `last_verified`
- `freshness_window_days`
- `verified_against`

If the state reference is missing, lacks freshness metadata, or is outside its freshness window, use it only as background. In that case, mark state-law conclusions as requiring verification against current statutes or municipal attorney review before council action.

### 3. Parse the Ordinance

Extract and identify:
- Ordinance number
- Title/subject
- Sections being added, amended, or repealed
- Effective date
- Any whereas clauses (legislative findings)

### 4. Code Cross-Reference

Using `municipal-code` (when available), identify all existing code sections affected by the proposed ordinance:
- Sections explicitly referenced
- Sections that may conflict
- Sections being superseded
- Related provisions that should be reviewed

If `municipal-code` is unavailable, work from the ordinance text, uploaded code excerpts, municipal website references, or manual user-provided citations. Tag those code conclusions with what they actually rest on (for example `[uploaded ordinance §3]` or `[not in the materials]`) and list the code sections that should be manually verified under "What was not checked / not on file".

### 5. Systematic Analysis

Analyze the ordinance across these dimensions:

**Legal Authority** — For non-home-rule municipalities, this is the threshold question and the most common source of legal vulnerability. Every proposed ordinance needs identifiable statutory authority. Use the freshness-checked state reference in `state-references/` for specific enabling legislation and enumerated powers.
- Does the municipality have authority to enact this?
- Home rule powers analysis (if applicable)
- State preemption check
- Dillon's Rule considerations (if non-home rule)
- Constitutional limitations

**Code Conflicts**
- Sections that conflict with the proposal
- Sections that are superseded
- Internal consistency issues
- Cross-reference accuracy

**Fiscal Impact**
- Estimated implementation costs
- Ongoing operational costs
- Revenue implications
- Unfunded mandate concerns
- Budget line items affected

**Implementation Requirements**
- Staff capacity needed
- Enforcement mechanisms required
- Technology or equipment needs
- Training requirements
- Timeline feasibility

**Intergovernmental Implications**
- State law compliance
- Federal requirements
- Neighboring jurisdiction impacts
- Regional coordination needs

**Public Process Requirements**
- Notice provisions required
- Public hearing requirements
- FOIA implications
- Open Meetings Act compliance

### 6. Impact Classification

Classify the ordinance using a three-tier system. State the tier in words, followed by the reason for the assignment and the source it rests on (for example "Significant: amends the short-term rental cap and adds a new license fee [ordinance §2, §5]"). The reason is what the reader needs, so a tier never appears without one.

**Routine**
- Aligns with existing code and policy direction
- Minimal fiscal or operational impact
- No significant public controversy expected
- Routine administrative matter

**Significant**
- Meaningful policy change
- Moderate fiscal or operational impact
- Requires careful deliberation
- May generate public interest

**Major**
- Major fiscal impact (define threshold based on municipal.local.md)
- Significant legal risk or complexity
- High community impact
- Recommend additional review (legal, financial, community)

### 7. Generate Output

Produce a structured briefing including:

**Executive Summary** (2-3 sentences)
- What the ordinance does
- Classification level and the reason for it
- Key recommendation

**Analysis by Category**
- Legal authority assessment
- Code conflict analysis
- Fiscal impact summary
- Implementation considerations
- Intergovernmental implications

**Recommended Questions for Deliberation**
- Questions council should ask before voting
- Areas where additional information is needed
- Policy trade-offs to consider

**Suggested Amendments** (if applicable)
- Technical corrections
- Clarifications recommended
- Alternative approaches to consider

**Related Precedents** (if available via web search)
- How other municipalities have addressed similar issues
- Best practices from peer communities
- Relevant state or federal guidance

Tag each decision-relevant claim with its source. Legal authority, code conflicts, fiscal figures, procedural requirements, and implementation estimates each carry a short tag naming where the claim can be read: `[ordinance §4]`, `[staff report p.4]`, `[municipal-code §2.40.010]` (a section actually retrieved in this session), `[state-reference/IL, last verified 2026-03-01]`, `[web: example.gov/page, retrieved 2026-11-30]`, `[municipal.local.md]`, `[arithmetic on p.3 and p.9]` (say it is this analysis's arithmetic, not the city's statement), or `[not in the materials]`. Every dollar figure gets a source tag. Do not add High/Medium/Low confidence grades: a grade is a guess about the analysis's own reliability, and the source tag, or the plain statement that there is no source, does the job honestly. Where the ordinance or staff report does not state a cost, write "not stated in the materials" instead of filling in an estimate.

Cite a statute or code section only when it is printed in the supplied or retrieved materials or in the state reference, and tag which. When neither has it, write "confirm the governing statute with the clerk or attorney" in place of a citation, because a citation supplied from memory looks exactly like a verified one.

End every analysis with "What was not checked / not on file": a list specific to this run of materials that were missing, sources that were unavailable (municipal code not looked up, state reference stale or missing, web research unavailable), claims that rest on inference or arithmetic, and questions only staff, the clerk or the attorney can answer. Write "Nothing identified" only if that is true after looking.

## Output Format

```markdown
# Ordinance Analysis: [Title/Number]

## Classification: [Routine | Significant | Major]
**Why**: [one-sentence reason for the tier] [source tag]

## Executive Summary
[2-3 sentence summary]

## Ordinance Overview
- **Number**: [if assigned]
- **Subject**: [topic]
- **Sponsor**: [if known]
- **Effective Date**: [date]
- **Code Sections Affected**: [list]

## Legal Authority
[Analysis] [source tag, e.g., state-reference/XX, last verified YYYY-MM-DD; or "confirm the governing statute with the clerk or attorney"]

## Code Analysis
### Sections Amended
[List with brief description]

### Potential Conflicts
[Any identified conflicts or gaps] [source tag, e.g., municipal-code §X.XX.XXX retrieved this session; or "inferred from section title only, full text not retrieved"]

## Fiscal Impact
| Category | One-Time | Ongoing | Source |
|----------|----------|---------|--------|
| [Item] | $X | $X/year | [staff report p.X / ordinance §X / arithmetic on p.X and p.Y / not stated in the materials] |

**Total Estimated Cost**: $X [source tag]
**Funding Source**: [identified/unidentified]

## Implementation Requirements
[Analysis of what's needed to implement]

## Intergovernmental Considerations
[State/federal implications]

## Questions for Deliberation
1. [Question 1]
2. [Question 2]
3. [Question 3]

## Suggested Amendments
[If any]

## Comparable Approaches
[From peer communities, if available]

## Analysis Boundaries
<!-- Include this section for Significant and Major classifications. Omit for Routine. -->

*This ordinance analysis was produced by a single AI instance.*

**Items requiring independent verification before council action:**
- [Specific legal authority conclusion that needs attorney confirmation]
- [Specific code conflict that needs verification against full code text]
- [Specific fiscal estimate and the assumption it rests on]
- [Any state-law conclusion based on a stale, missing, or incomplete state reference]

**Recommended verification steps:**
- [ ] Municipal attorney review of [specific legal question]
- [ ] Staff confirmation of [specific fiscal or implementation claim]
- [ ] PolicyAide multi-agent analysis (for complex or contested ordinances — stress-tests the analysis through adversarial deliberation)

## What was not checked / not on file
- [Materials expected and not supplied - e.g., no staff report; referenced exhibit not attached; fiscal note not supplied]
- [Sources unavailable - e.g., municipal code not looked up; state reference past its freshness window or missing; web research not available]
- [Claims above that rest on inference or arithmetic rather than a printed source]
- [Questions only staff, the clerk or the attorney can answer]

---
*This analysis supports policy deliberation but does not constitute legal advice.
Complex legal questions should be referred to the municipal attorney.*
```

## Skills Referenced

- `municipal-code-analysis` — code cross-referencing, hierarchy of authority, operative language
- `policy-evaluation` — impact assessment framework, stakeholder analysis
- `public-finance` — fiscal impact methodology
- `ethics-conflicts` — conflict of interest screening for officials voting on the ordinance

## Notes

- **Common ordinance drafting errors to flag**: Vague or ambiguous language; inconsistent terminology across sections; borrowing from other jurisdictions without adapting to local state law; missing enforcement or penalty provisions; failure to address relationship to existing code sections; using outdated model ordinances without checking for new laws.
- **For zoning-related ordinances**: Evaluate against the court-established reasonableness test in the state reference (e.g., Illinois LaSalle/Sinclair factors). Reference the `land-use-zoning` skill for detailed zoning analysis frameworks.
- **Model ordinance resources**: Check the state municipal league for model and sample ordinances before drafting from scratch (e.g., IML maintains categorized model ordinance and sample ordinance libraries).
- When `municipal-code` is not available, note code sections that should be manually reviewed
- When the state reference is stale or missing, do not present state-law guidance as settled; recommend verification against current statutes or municipal attorney review
- Include the legal disclaimer on every analysis, since the output discusses legal authority and is not legal advice
- Close every analysis with "What was not checked / not on file"; it is separate from Analysis Boundaries, which names conclusions that deserve a second reviewer even though they were looked at
- Flag any items that require attorney review
- Cross-reference with `municipal.local.md` policy priorities when available

## Related Skills

- `meeting-prep` — if the ordinance is on an upcoming agenda, use meeting-prep for the full briefing
- `policy-research` — for deeper research into the policy area the ordinance addresses
- `budget-review` — for detailed fiscal impact analysis beyond what this command provides
