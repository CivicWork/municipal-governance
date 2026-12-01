---
description: >
  This skill should be used when the user needs to evaluate a municipal vendor
  contract, assess build-vs-buy options, or analyze a technology procurement.
  Triggers include any mention of vendor evaluation, contract analysis, vendor
  lock-in, build vs buy, software procurement, technology contract review,
  vendor renewal, or when the user uploads a vendor contract, staff report,
  RFP, or proposal and wants to understand what they're paying for and whether
  alternatives exist.
---

# Vendor Evaluate

Analyze a municipal vendor contract or procurement item: make what is being bought legible, break it into component capabilities, assess lock-in, and, where the materials support it, describe what an alternative would take.

## Trigger

User invokes `/municipal-governance:vendor-evaluate`

## Inputs

- Vendor contract, quote, staff report, RFP response, or proposal (file upload, or packet pages)
- Vendor name and product (if not in the document)
- What the user is deciding, if they say

## State-Specific Requirements

Read `state-references/{STATE}.md` (the state abbreviation from `municipal.local.md`, e.g. `state-references/IL.md`) before giving procurement guidance: competitive bidding thresholds, cooperative purchasing authority and joint purchasing statutes live there, not in this skill.

Check the state reference's freshness metadata (`last_verified`, `freshness_window_days`, `status`) before relying on a threshold or a public-records point. If the reference is stale, missing, or lacks metadata, treat it as background only and say the point needs verification against current statutes, the local procurement ordinance, or the municipal attorney or purchasing staff.

Cite a bidding threshold, statute or code section only when it is printed in the supplied materials, a code section actually retrieved, or the state reference, and tag which. Otherwise write "confirm the governing threshold with purchasing staff or the attorney". Do not supply a citation or dollar threshold from memory.

## Workflow

### 0. How to start

Start from what the user asked and supplied. The situation is usually evident:

| The user says or supplies | Evaluation type | Emphasis |
|-----------|----------------|----------|
| "We're deciding whether to renew" | Renewal | Cost trajectory, what changed since signing, switching feasibility |
| "Staff is recommending this vendor", an award on an agenda | New procurement | What is being bought, lock-in terms, how it was procured |
| "I want to understand this contract", "what did we buy" | Exploratory | Plain-language breakdown, cost per capability, what to watch |
| "Compare this to what we could build" | Build-vs-buy | Full decomposition and feasibility spec |

Ask a question first only if the answer would change the evaluation and can't be inferred. Otherwise state the type you chose in one line at the top and proceed.

Include the governance framework overlay (step 9) only when the user asks for it. Don't ask about it up front.

**Match the evaluation to the record.** What can be evaluated depends on what was supplied:

- **Contract or quote in hand**: full evaluation.
- **Staff memo only, no contract terms**: evaluate what the memo states; mark the terms sections (data ownership, termination, escalation, renewal) as not assessable and list the documents to request.
- **Agenda line or a mention only** (no memo, contract or quote): do not build a decomposition, cost comparison, lock-in rating or replacement roadmap out of general knowledge about the vendor. Produce a short evaluation: what the record states, with pages; what a decision of this size would normally come with that is missing; the specific questions to ask and documents to request before the vote. A long evaluation built on a two-line record misleads by its length.

### 1. Load Municipal Context

Check `municipal.local.md` for:
- Contract authority thresholds (does this require council approval?)
- Procurement ordinance requirements
- Existing technology contracts and integrations
- Policy priorities related to technology, transparency, or digital services
- Fiscal impact thresholds for classification

### 2. Local Procurement Rules

Apply the state reference as described above. Also check local procurement ordinances through `municipal-code` when available. If `municipal-code` is unavailable, ask the user for local procurement code excerpts or flag local procurement-rule conclusions as requiring manual verification.

### 3. Contract Parse

Extract from the uploaded document(s):

**Commercial Terms**
- Total contract value and term length
- Annual costs (subscription, implementation, per-seat, per-unit)
- Price escalation provisions (annual increases, CPI adjustments)
- Renewal terms (auto-renew, notice period)
- Termination provisions (early termination fees, notice requirements)
- Payment terms

**Scope of Work**
- Deliverables (what the vendor provides)
- Implementation services
- Training
- Ongoing support and maintenance
- SLA commitments (uptime, response time)

**Data and Ownership**
- Who owns the data?
- Data portability provisions (export formats, API access)
- What happens to data at contract end?
- Usage data ownership (does the vendor claim rights to usage analytics?)
- Confidentiality terms (whose confidential information is it?)

**Integration Requirements**
- Systems the vendor integrates with
- Who is responsible for maintaining integrations?
- API availability (public, restricted, none)

**Procurement Context** (from staff report if available)
- Alternatives considered
- Why this vendor was selected
- Procurement exception justifications

### 4. Vendor Research

Fetch the vendor's public website and any available product documentation to understand:

- Current product capabilities (vs. what was in the contract at signing)
- Product roadmap or recent feature announcements
- Pricing tiers and model (is the municipality on the right tier?)
- Technology stack (what underlying platforms/models does the vendor use?)
- Client base (how many municipalities? what sizes?)
- Any public information about outages, complaints, or limitations

Compare the vendor's current marketing claims against what the contract actually delivers. Note any gaps — features the vendor now advertises that aren't in the municipality's contract or deployment. If web research is unavailable, do not infer current product capabilities from memory; say the vendor's current state was not checked and list it in the closing section.

### 5. Technical Decomposition

Break the vendor's deliverable into discrete functional components. For each component, assess:

| Component | Description | Complexity | Open-Source Alternatives | Vendor Value-Add |
|-----------|-------------|------------|------------------------|-----------------|
| [Function] | [What it does] | [Low/Medium/High] | [Available tools] | [What the vendor adds beyond the commodity capability] |

**Complexity ratings:**
- **Low**: Solved problem with mature open-source tools; configurable by technically capable staff
- **Medium**: Requires meaningful integration work or domain-specific configuration; buildable but not trivial
- **High**: Significant proprietary logic, specialized compliance requirements, or deep platform integration that would be expensive to replicate

**Classify each component:**
- **Commodity**: Well-understood capability available from multiple sources or as open-source
- **Configured commodity**: Standard capability that requires government-context configuration (forms, workflows, compliance rules)
- **Proprietary**: Genuinely unique vendor capability that would be difficult to replicate
- **Markup**: Vendor is reselling or wrapping a third-party service (AI model API, SMS gateway, cloud hosting) at a premium

### 6. Build Feasibility Assessment

For each component rated Low or Medium complexity, produce a technical spec:

**Component**: [Name]
**What it does**: [Plain-language description]
**Open-source approach**: [Recommended tools/libraries]
**Integration points**: [What it needs to connect to]
**Estimated effort**: [Hours or days for initial build, labeled as an estimate with its assumptions]
**Maintenance burden**: [Ongoing effort to keep it running]
**Skill requirements**: [What kind of person could build/maintain this]

Don't scaffold code or produce implementation artifacts. The plugin recommends and people decide. The spec should be detailed enough for a technically capable person to evaluate feasibility, but the decision to build belongs to the municipality and its staff.

Roll up the component specs into an overall build feasibility summary:

| Factor | Assessment |
|--------|------------|
| Total estimated build effort | [X person-weeks/months] |
| Ongoing maintenance estimate | [X hours/month] |
| Skill level required | [Technically capable staff / Developer needed / Specialized expertise] |
| Key risk | [The hardest part and why] |
| Basis | [What the estimate rests on: contract scope pages, stated assumptions; `[not in the materials]` where it is general background] |

### 7. Cost Comparison

Present a cost comparison across the contract term. Vendor-side figures come from the contract, quote or memo, each with its page. Build-side figures are this analysis's estimates: express them as effort (person-weeks, hours per month) unless the user or `municipal.local.md` supplies a labor rate, and label any estimated dollar amount as an estimate with the assumptions behind it. Projections beyond the contract term state the escalation assumption and where it came from.

| | Vendor (Contract) | Build (Estimated) | Notes |
|---|---|---|---|
| Year 1 | $[X] (incl. implementation) | $[X] (incl. setup) | [Key assumptions] |
| Year 2 | $[X] | $[X] (maintenance) | |
| Year 3 | $[X] | $[X] (maintenance) | |
| **Total (3-year)** | **$[X]** | **$[X]** | |
| Year 5 projection | $[X] | $[X] | [Assumes X% vendor escalation] |

**What the cost comparison does not capture** (state these with the comparison):
- Staff time redirected from other work during build phase
- Risk of build delays or scope changes
- Value of vendor support relationship
- Opportunity cost of staff learning curve
- Potential cost of switching from vendor mid-contract

### 8. Lock-In Assessment

Evaluate lock-in in three tiers, named in words. Each rating cites the contract clause or document page that supports it; where the contract was not supplied, say the dimension could not be assessed.

**Critical lock-in concerns**
- No data export capability
- Vendor claims ownership of usage data or analytics
- No public API
- Multi-year auto-renewal with short cancellation window
- Proprietary data formats with no migration path
- Early termination penalties exceeding remaining contract value

**Moderate lock-in concerns**
- Data export available but limited (e.g., CSV only, no API)
- Vendor controls integration maintenance
- Switching would require re-implementation of workflows
- Contract terms favor the vendor on renewal pricing
- Training investment creates soft switching costs

**Low lock-in risk**
- Open API with documented data export
- Standard data formats
- Reasonable termination provisions
- Municipality retains all data and configurations at contract end
- Vendor is one of multiple providers with compatible products

### 9. Governance Framework Overlay (Optional)

Include this section only if the user asked for it.

Evaluate the vendor's product and contract against CivicWork's governance frameworks:

**Verifiability Framework Assessment**
For each layer of the Verifiability Framework, assess whether the vendor's system meets the standard:

| Layer | Question | Assessment | Notes |
|-------|----------|------------|-------|
| Source Verifiability | Can the municipality verify what data the system was trained on or draws from? | [Met/Partially/Not Met] | [Details] |
| Process Verifiability | Can the municipality inspect how the system produces its outputs? | [Met/Partially/Not Met] | [Details] |
| Output Verifiability | Can a human verify that the system's outputs are accurate and appropriate? | [Met/Partially/Not Met] | [Details] |
| Governance Verifiability | Is there a clear chain of accountability for the system's behavior? | [Met/Partially/Not Met] | [Details] |

**Trust Stack Assessment**
For each layer of the Trust Stack, assess whether the deployment approach meets community trust requirements:

| Layer | Question | Assessment | Notes |
|-------|----------|------------|-------|
| Process Trust | Was the procurement and deployment process transparent and inclusive? | [Met/Partially/Not Met] | [Details] |
| Outcome Trust | Are the system's outcomes measurable and aligned with public interest? | [Met/Partially/Not Met] | [Details] |
| Representation Trust | Does the system serve all community members equitably? | [Met/Partially/Not Met] | [Details] |
| Sovereignty Trust | Does the municipality retain meaningful control over the system? | [Met/Partially/Not Met] | [Details] |

**Framework Summary**: [2-3 sentence overall assessment of governance posture]

*The Verifiability Framework and Trust Stack are open governance frameworks published by CivicWork. Learn more at civicwork.ai.*

### 10. Replacement Roadmap

Use the software-alternatives sections of the `vendor-procurement` skill to identify the software category and produce a replacement roadmap. Many purchases (equipment, vehicles, public-safety hardware bundles, professional services) are not a software category at all; when that is the case say so and omit the roadmap. This section transforms the technical build feasibility spec into plain-language, actionable guidance.

**Step 10a: Classify the software category** — Map the vendor's product to one of the municipal software categories in `vendor-procurement` (Website/CMS, Document Management, GIS, Constituent Services/311, Agenda Management, Permitting, Meeting Video, Financial/ERP, Code Publishing, Pension Administration). If the product spans multiple categories, address each separately.

**Step 10b: Apply the tier** — Based on the category, state the replacement tier (1-4) and what it means for this municipality specifically, calibrated to their IT capacity from `municipal.local.md`.

**Step 10c: Produce the roadmap** — The roadmap format depends on the tier:

**Tier 1 (Deploy and Configure)**: Full replacement roadmap with specific starting point, implementation steps, migration checklist, timeline, and cost estimate.

**Tier 2 (Municipal Wrapper Needed)**: Describe what building blocks exist, what municipal-specific work is needed, estimated development effort, and whether the vendor cost justifies that effort. Recommend a scoping exercise as the next step rather than immediate build.

**Tier 3 (Build from Scratch)**: Explain why no ready alternative exists. Recommend contract negotiation strategies and suggest watching for community efforts. If the vendor contract has specific pain points, identify which components could be addressed with targeted tools even if the full system can't be replaced.

**Tier 4 (Keep the Vendor)**: State plainly that this is not a good replacement candidate and why. Redirect to contract negotiation: data ownership clauses, export provisions, API access, favorable renewal terms. Use the lock-in and contract-term sections of `vendor-procurement`.

**Include the "When to NOT Replace" assessment** — even for Tier 1 categories, there may be reasons to stay with the vendor (staff capacity, migration risk, remaining contract term, integration dependencies). Be honest about these.

### 11. Generate Evaluation Report

Follow the Receipts convention in the plugin's `CLAUDE.md`:

- Every dollar figure carries the page, section or clause it was read from: `[quote p.4]`, `[staff memo p.2]`, `[contract §8.3]`. For the figures and terms a decision turns on, quote the document's own words briefly.
- A figure this analysis computed is tagged as arithmetic with its inputs (`[arithmetic on quote p.3 and p.9]`); an estimate is labeled as an estimate with its assumptions. Neither is presented as the city's or the vendor's number.
- Contract terms (ownership, export, termination, renewal, escalation) cite the clause. If the clause was not in the materials, write "not in the materials supplied", not a guess at what such contracts usually say.
- General background about the vendor, the market or open-source options is tagged `[not in the materials]` unless it was read from a web page in this session, in which case give the page and retrieval date.
- Do not attach High/Medium/Low confidence grades to claims.

## Output Format

*Omit any section the materials can't support; say in the closing list why it was omitted. For exploratory evaluations, the Executive Summary, Cost Breakdown, Technical Decomposition, and Lock-In Assessment are the priority sections. When only an agenda line or a mention was supplied, use the short form described under "Match the evaluation to the record": header, Sources, what the record states, questions and documents to request, and the closing list.*

```markdown
# Vendor Evaluation: [Vendor Name] — [Product Name]

**Municipality**: [Name]
**Contract Value**: $[Total over term]
**Contract Term**: [X years]
**Evaluation Date**: [Date]
**Evaluation Type**: [Renewal / New Procurement / Exploratory / Build-vs-Buy]

## Sources
- Documents evaluated: [uploaded contract / quote / staff memo / packet pages X-Y]
- State procurement reference: [state-reference/XX, last verified YYYY-MM-DD / past its freshness window / unavailable]
- Local procurement source: [municipal-code §X / uploaded code excerpt / not looked up]
- Vendor's current product information: [pages read, with date / not checked]

---

## Executive Summary

[3-4 paragraph summary: what the municipality is paying for, what the vendor actually delivers, the key lock-in concerns, and whether building an alternative is feasible. This should be readable by a city manager with no technical background.]

## Overall Assessment

| Dimension | Finding | Source |
|-----------|---------|--------|
| Value for cost | [One sentence] | [pages] |
| Lock-in risk | [Critical / Moderate / Low / not assessable, and why] | [clause or "contract not supplied"] |
| Technical complexity | [One sentence: how hard is the underlying capability?] | [pages / not in the materials] |
| Build feasibility | [One sentence: could this be replicated?] | [pages / not in the materials] |
| Data ownership | [What the contract says, or "not assessable: contract not supplied"] | [clause] |

---

## What You're Paying For

### Cost Breakdown

| Component | Annual Cost | % of Total | What It Is | Source |
|-----------|------------|------------|------------|--------|
| [Component 1] | $[X] | [X%] | [Plain-language description] | [quote p.X] |
| [Component 2] | $[X] | [X%] | [Plain-language description] | [quote p.X] |
| Implementation (Year 1) | $[X] | — | [What this covers] | [quote p.X] |
| **Total Year 1** | **$[X]** | | | [page, or arithmetic on pp. X, Y] |
| **Annual Recurring** | **$[X]** | | | [page, or arithmetic on pp. X, Y] |

### Price Trajectory

| Year | Cost | Increase | Source |
|------|------|----------|--------|
| 1 | $[X] | — | [payment schedule p.X] |
| 2 | $[X] | [+X%] | [payment schedule p.X] |
| 3 | $[X] | [+X%] | [payment schedule p.X] |
| Beyond the term | $[X] | [projection: state the escalation assumption] | [arithmetic; clause the assumption comes from] |

---

## Technical Decomposition

### What This System Actually Does

[Plain-language description of the system's core functions, written so a non-technical reader understands what they're buying.]

### Component Breakdown

| Component | Complexity | Category | Open-Source Alternative | Vendor Value-Add |
|-----------|-----------|----------|----------------------|-----------------|
| [Component] | Low/Med/High | Commodity/Configured/Proprietary/Markup | [Tool or approach] | [What vendor adds] |

### Capability Gap Analysis

**What the vendor delivers today vs. what's technically possible:**

| Capability | Vendor Status | State of the Art | Gap |
|------------|--------------|-----------------|-----|
| [Capability] | [Current state] | [What's now possible] | [What's missing] |

---

## Build Feasibility Spec

### Component Specs

#### [Component Name]
- **Function**: [What it does]
- **Open-source approach**: [Recommended tools/libraries]
- **Integration points**: [What it connects to]
- **Estimated effort**: [Time to build]
- **Maintenance**: [Ongoing effort]
- **Skill required**: [Who could do this]

[Repeat for each buildable component]

### Build Summary

| Factor | Assessment |
|--------|------------|
| Total build effort | [X person-weeks/months] |
| Ongoing maintenance | [X hours/month] |
| Skill level required | [Description] |
| Key technical risk | [The hardest part] |
| Basis | [What the estimate rests on: contract scope pages, stated assumptions; `[not in the materials]` where it is general background] |

---

## Cost Comparison

| | Vendor | Build | Difference |
|---|---|---|---|
| 3-Year Total | $[X] | $[X] | $[X] |
| 5-Year Projected | $[X] | $[X] | $[X] |

### What This Comparison Doesn't Capture
- [Caveat 1 — e.g., staff time opportunity cost]
- [Caveat 2 — e.g., vendor support value]
- [Caveat 3 — e.g., build risk]

---

## Lock-In Assessment

### Data Ownership
[Assessment of data ownership terms] - [Critical / Moderate / Low / not assessable] [contract clause or page]

### Data Portability
[Can you get your data out? In what format?] - [Critical / Moderate / Low / not assessable] [contract clause or page]

### API Access
[Does the vendor provide an API? Is it documented?] - [Critical / Moderate / Low / not assessable] [contract clause or page]

### Contract Terms
[Renewal, termination, escalation provisions] - [Critical / Moderate / Low / not assessable] [contract clause or page]

### Switching Cost Estimate
[What would it actually take to leave this vendor?]

---

## Governance Framework Assessment
<!-- Include only if the user asked for it. Otherwise omit this entire section. -->

### Verifiability Framework

| Layer | Assessment | Notes |
|-------|------------|-------|
| Source Verifiability | [Met/Partially/Not Met] | [Details] |
| Process Verifiability | [Met/Partially/Not Met] | [Details] |
| Output Verifiability | [Met/Partially/Not Met] | [Details] |
| Governance Verifiability | [Met/Partially/Not Met] | [Details] |

### Trust Stack

| Layer | Assessment | Notes |
|-------|------------|-------|
| Process Trust | [Met/Partially/Not Met] | [Details] |
| Outcome Trust | [Met/Partially/Not Met] | [Details] |
| Representation Trust | [Met/Partially/Not Met] | [Details] |
| Sovereignty Trust | [Met/Partially/Not Met] | [Details] |

*The Verifiability Framework and Trust Stack are open governance frameworks published by CivicWork. Learn more at civicwork.ai.*

---

## Replacement Roadmap

### Category: [Municipal software category]
### Replacement Tier: [1/2/3/4] — [Deploy and Configure / Municipal Wrapper Needed / Build from Scratch / Keep the Vendor]

[2-3 sentence plain-language explanation of what this tier means for this municipality specifically.]

<!-- For Tier 1: Full roadmap -->

### Recommended Approach
[Build / Migrate to open-source / Hybrid / Stay with vendor — with reasoning calibrated to municipality's IT capacity]

### Starting Point
[Specific open-source project to start from, with brief description of why this one]

### What You Gain by Replacing
- [Gain 1 — e.g., full data ownership]
- [Gain 2 — e.g., no annual licensing fee]
- [Gain 3 — e.g., customization freedom]

### What You Lose by Replacing
- [Loss 1 — e.g., vendor support]
- [Loss 2 — e.g., automatic updates]
- [Loss 3 — e.g., specific feature the open-source tool doesn't have]

### Implementation Steps (Plain Language)
1. **[Step]** — [Who does it, estimated effort, what "done" looks like]
2. **[Step]** — [Who does it, estimated effort]
3. **[Step]** — [Who does it, estimated effort]

### Migration Checklist
- [ ] Export data from current vendor ([format, method])
- [ ] Set up new system ([where, how])
- [ ] Migrate data ([process, validation])
- [ ] Staff training ([who, how long])
- [ ] Parallel operation period ([how long, what to watch for])
- [ ] Cutover and vendor contract wind-down

### When to NOT Replace
[Honest assessment of situations where the vendor is the better choice — even though replacement is technically feasible. Consider: remaining contract term, staff capacity, integration dependencies, migration risk, political timing.]

### Estimated Cost and Timeline

| | Vendor (Current) | Replacement | Notes |
|---|---|---|---|
| Year 1 | $[X] | $[X] (migration + setup) | [Assumptions] |
| Year 2 | $[X] | $[X] (maintenance) | |
| Year 3 | $[X] | $[X] (maintenance) | |
| **Break-even** | — | **[Year X]** | [When cumulative savings exceed migration cost] |

<!-- For Tier 3/4: Contract negotiation focus -->
<!-- Replace the above sections with:
### Why Replacement Is Not Recommended
[Plain-language explanation]

### Contract Negotiation Priorities
1. [Specific clause to negotiate — e.g., data export in standard formats at termination]
2. [Specific clause — e.g., API access for integration]
3. [Specific clause — e.g., price escalation cap]
-->

---

## Questions for Deliberation

1. [Question that surfaces a key tradeoff or concern]
2. [Question about data ownership or portability]
3. [Question about capability gaps or future needs]
4. [Question about build feasibility or staff capacity]

## Recommended Next Steps

### If Renewing
- [ ] [Specific negotiation point based on findings]
- [ ] [Data portability request]
- [ ] [Capability gap to raise with vendor]

### If Exploring Alternatives
- [ ] [First step toward evaluating a build option]
- [ ] [Staff capacity assessment]
- [ ] [Pilot scope suggestion]

### If Proceeding with Vendor
- [ ] [Contract term to negotiate]
- [ ] [Data ownership clause to add or modify]
- [ ] [Capability to request before renewal]

---

## Analysis Boundaries

*This vendor evaluation is one AI pass over the materials. These conclusions deserve a second reviewer before anyone acts on them.*

**Items requiring independent verification:**
- [Specific cost projection and its assumptions]
- [Build estimate and skill requirement assessment]
- [Contract term interpretation that should be confirmed by municipal attorney]
- [Procurement-threshold or cooperative-purchasing conclusion based on stale, missing, or incomplete state/local rules]
- [FOIA/public-records implication for vendor-held data]

**Recommended verification steps:**
- [ ] Municipal attorney review of data ownership and termination terms
- [ ] IT staff assessment of build feasibility and maintenance capacity
- [ ] Finance review of cost comparison assumptions
- [ ] For complex or high-value contracts, consider a deeper multi-perspective review (for example PolicyAide) to stress-test the evaluation

## What was not checked / not on file

- [Documents a decision of this size would come with that were not supplied, e.g. "master agreement and terms of service", "cooperative contract pricing", "staff memo"]
- [Sections above that could not be assessed for that reason]
- [Sources not available this run, e.g. "vendor's current documentation not checked", "local procurement ordinance not looked up", "state reference past its freshness window"]
- [Figures above that are this analysis's arithmetic or estimates, not printed in the documents]
- [Questions only staff, purchasing, or the attorney can answer]

---
*This evaluation supports procurement deliberation and does not constitute legal or financial advice.
Contract terms should be reviewed by the municipal attorney.*
```

## Skills Referenced

**Primary:**
- `vendor-procurement` — technical decomposition methodology, lock-in evaluation framework, build-vs-buy analysis, contract term review, municipal software categories, replacement tiers and open-source alternatives

**Secondary:**
- `public-finance` — cost comparison methodology, fiscal impact classification, contract authority thresholds
- `policy-evaluation` — evaluation criteria, decision framework, stakeholder analysis
- `municipal-code-analysis` — procurement ordinance requirements, contract approval thresholds
- `open-meetings-foia` — data ownership and public records implications of vendor-held data

## Notes

- The tone of the evaluation should be educational, not adversarial. The goal is to make what the municipality is paying for *legible*, not to attack the vendor.
- Don't recommend breaking a current contract. If the analysis suggests alternatives are feasible, frame it as information for the next renewal decision.
- Put caveats on build estimates: they are estimates, not quotes.
- When the vendor's product includes AI/ML components, note what underlying model(s) are used and whether the vendor is model-locked or model-agnostic.
- Flag any contract terms that would affect FOIA compliance — vendor-held data about public interactions may be subject to public records requirements.
- Do not rely on stale or missing state references for procurement thresholds, joint purchasing authority, or public-records guidance; mark those conclusions for attorney/staff verification
- The governance framework overlay is opt-in. Include it only when the user requested it.
- Build feasibility produces specs, not code. The plugin recommends and people decide.
- The Replacement Roadmap must be honest about Tier 3/4 categories. Recommending replacement for everything destroys credibility. When the vendor is the right answer, say so and redirect to contract negotiation.
- Calibrate all recommendations to the municipality's IT capacity from `municipal.local.md`. A replacement that requires a DevOps team is not a real option for a city with one IT generalist.
- Recommend starting with a pilot (one department, one workflow) before committing to full migration.

## Related Skills

- `budget-review` — for deeper fiscal analysis of the contract's budget impact
- `peer-comparison` — for how peer cities bought the same product: price, term, procurement path, what their record shows
- `vendor-renewal-watcher` — to track this contract's notice and renewal dates afterward
- `policy-research` — for researching how peer communities handle the same capability
- `civicaide-mcp` — optional: read the packet, payments and votes through CivicAide, if your municipality uses it
- `intergovernmental-scan` — for state-level procurement requirements or cooperative purchasing programs
