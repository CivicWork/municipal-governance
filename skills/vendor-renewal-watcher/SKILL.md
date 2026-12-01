---
description: >
  This skill should be used when the user wants to monitor municipal vendor
  contracts for renewal deadlines, auto-renewal windows, notice periods,
  price escalations, data-export deadlines, or procurement review triggers.
  Triggers include vendor renewal watcher, contract watcher, renewal alert,
  auto-renewal, notice window, vendor contract calendar, or watch our SaaS renewals.
---

# Vendor Renewal Watcher

Track vendor contract renewal windows and prepare the municipality before lock-in, escalation, or procurement deadlines arrive.

## Trigger

User invokes `/municipal-governance:vendor-renewal-watcher`

## Purpose

This watcher turns vendor contracts into an actionable renewal calendar. It is not a substitute for `vendor-evaluate`; it tells the user when a deeper evaluation should happen and what evidence is needed.

## Inputs

- Vendor contracts, staff reports, renewal notices, purchase orders, or contract register
- Optional existing vendor inventory from project workspace
- Watch horizon (default: next 180 days)
- Alert thresholds: renewal window, dollar amount, escalation percentage, data ownership risk, or strategic vendor category

## Workflow

### 0. Scope the Watch

Proceed directly when the request, the supplied documents and `watchers/vendor-renewal-watcher.md` make the watch clear. The things that define a watch, and the default for each when nothing says otherwise:

- **Scope** - one contract, a vendor category, or the whole vendor inventory. Default: the contracts supplied with the request, otherwise the inventory in the memory file.
- **Alert horizon** - default: the next 180 days, with alerts at 180, 90, 60, and 30 days before a notice deadline when dates are known.
- **What matters most** - auto-renewal, cost increase, data ownership, service quality, open-source alternatives, council approval, or procurement compliance. Default: all of these, weighted by the priorities in `municipal.local.md`.

State the defaults taken in one line at the top of the report (for example "Treated this as a whole-inventory watch over 180 days; say so if you want one contract"). Ask one short question first only if the answer would change the report and can't be inferred from the request, the documents, the memory file or `municipal.local.md`.

If the user asks for a recurring watcher, produce a self-contained automation prompt and recommended cadence. Do not contact vendors, send notices, or update external systems without explicit confirmation.

### 1. Load Municipal Context

Read `municipal.local.md` for:
- Contract authority thresholds
- Fiscal impact thresholds
- Procurement ordinance notes
- Current technology vendors and integrations
- IT staffing/capacity
- Policy priorities related to transparency, digital services, or data control

### 2. Load State Reference and Local Procurement Rules

Read `state-references/{STATE}.md` before making procurement, competitive bidding, cooperative purchasing, public-records, or contract-authority claims.

Check `last_verified`, `freshness_window_days`, and `verified_against`. If stale, missing, or lacking metadata, use it as background only and mark procurement conclusions for staff, attorney, or finance verification.

Use `municipal-code` when available to check local purchasing code, contract authority, and approval thresholds. If unavailable, ask for local code excerpts or mark local procurement conclusions as unverified.

Cite a statute or code section only when it is printed in the supplied or retrieved materials or in the state reference, and tag which. When neither has it, write "confirm the governing statute with the clerk or attorney" in place of a citation; a citation from memory looks exactly like a verified one.

### 3. Retrieve Contract Sources

Use the best available source:
- Uploaded contracts, renewals, staff reports, RFPs, or purchase orders
- `document-management` when authenticated
- Vendor inventory or contract register in the project workspace
- Council agenda materials for original approval or renewal

If documents are missing, create a missing-contracts checklist. Do not infer renewal dates, notice periods, or escalation terms unless the source states them.

### 4. Extract Renewal Signals

For each contract, capture:
- Vendor and product/service
- Contract term start/end
- Renewal type: explicit renewal, auto-renewal, month-to-month, or unknown
- Notice deadline and required notice method
- Annual cost, term value, and escalation formula
- Cancellation or termination rights
- Data export, transition assistance, and post-termination access
- Council approval or procurement threshold triggers
- Service-level, breach, or cure provisions
- Key integrations and operational dependencies

Tag every date, dollar amount, notice window, and threshold with its source: `[contract §8.3]`, `[renewal notice p.1]`, `[staff report p.2]`, `[municipal-code §X]` for a section retrieved in this session, `[state-reference/IL, last verified 2026-03-01]`, `[municipal.local.md]`, or `[arithmetic on ...]` for a figure this analysis computed from printed ones. For the terms a renewal decision turns on (notice period, auto-renewal, escalation), quote the contract's own words briefly. Where the source does not state a term, write "not stated in the contract" and do not estimate it. Do not add High/Medium/Low self-grades; the source tag, or the plain statement that there is no source, does that job.

### 5. Compare Against Prior Memory

Look for prior context in:
1. `watchers/vendor-renewal-watcher.md`
2. `research/` or prior `vendor-evaluate` reports
3. `documents/contracts/` if the project workspace has one
4. Council agenda or meeting notes

Detect:
- Renewal window newly inside alert horizon
- Notice deadline changed or clarified
- Cost escalation now known or higher than expected
- New renewal notice or amendment received
- Vendor category now has feasible alternatives
- Missing contract details that block informed renewal review

If no prior memory exists, produce a baseline renewal calendar.

### 6. Classify Renewal Risk

Every tier assignment states its reason and its source. The tier word alone does not tell the reader what to do or where to check.

**Act Before Deadline**
- Auto-renewal notice deadline within 90 days
- Contract value exceeds council/procurement threshold
- Escalation, cancellation fee, or term extension creates material fiscal exposure
- Data export or transition rights are weak or missing
- Critical system with no replacement lead time

**Plan Review**
- Renewal within 6-12 months
- Cost increase, service concerns, or strategic category needs evaluation
- Contract terms are incomplete or unclear
- Alternatives research would help before negotiation

**Track**
- Renewal more than 12 months away
- Low-dollar/routine contract with clear termination terms
- Recently evaluated with no material changes

### 7. Route Follow-Up

Recommend:
- `vendor-evaluate` for renewal decisions or lock-in concerns
- `budget-review` for fiscal impact or escalation
- `municipal-code-analysis` for procurement/local approval requirements
- `open-meetings-foia` for vendor-held data and records implications
- `agenda-watcher` if renewal should appear on an upcoming agenda

Draft vendor questions, staff information requests, or council agenda questions if useful. Do not send them without explicit confirmation.

### 8. Update Local Watcher Memory

If the user wants persistence, propose an update to `watchers/vendor-renewal-watcher.md`:
- `Last Checked`
- `Sources Watched`
- `Vendor Inventory`
- `Current Watchlist / Open Items`
- `Missing Contract Terms`
- `Renewal / Review Calendar`
- `Recent Changes`
- `Next Review`
- `Notes / Verification Needed`

Use the canonical starter template at `templates/watchers/vendor-renewal-watcher.md` when creating a new watcher file. Preserve the template headings when updating existing memory so future runs can compare the same fields reliably.

Show the update before writing. Keep watcher records factual and avoid privileged legal advice, confidential negotiation strategy, or campaign/political notes.

## Output Format

```markdown
# Vendor Renewal Watcher Report

**Municipality**: [Name]
**Run Date**: [Date/time]
**Watch Horizon**: [Dates]
**Scope**: [One vendor / category / inventory]

## Sources
- Contract sources reviewed: [uploaded / document-management / contract register / agenda packet]
- Prior memory source: [watchers/vendor-renewal-watcher.md / prior vendor-evaluate / none]
- State procurement reference: [state-reference/XX, last verified YYYY-MM-DD / past its freshness window / unavailable]
- Local procurement source: [municipal-code / uploaded code excerpt / not checked]

---

## Renewal Alerts

### Act Before Deadline
| Vendor | Deadline | Risk | Next Step |
|--------|----------|------|-----------|
| [Vendor/product] | [Notice/renewal date] [source tag] | [Auto-renewal/cost/data/procurement, the reason for the tier] | [Action] |

### Plan Review
| Vendor | Renewal Timing | Watch Reason | Suggested Review |
|--------|----------------|--------------|------------------|
| [Vendor/product] | [Date/window] [source tag] | [Reason for the tier] | [Date/workflow] |

### Track
- [Vendor/product]: [brief status and reason] [source tag]

---

## Renewal Calendar
| Vendor | Product/Service | Term End | Notice Deadline | Annual Cost | Attention |
|--------|-----------------|----------|-----------------|-------------|-----------|
| [Vendor] | [Service] | [Date] [source tag] | [Date/unknown] [source tag] | $[X] [source tag] | [Act Before Deadline / Plan Review / Track] |

## Missing Information
- [Contract or clause needed]
- [Staff/vendor question needed]

## Recommended Follow-Up
- [ ] [Run vendor-evaluate on Vendor X by date]
- [ ] [Ask staff for current contract/amendment]
- [ ] [Confirm procurement threshold with finance/procurement/attorney]
- [ ] [Request data export terms before renewal negotiation]

## Draft Questions
<!-- Include only if useful. Do not send without confirmation. -->
- [Question for staff/vendor/legal]

## Watcher Memory Update
<!-- Include only if user wants local persistence. Show before writing. -->
- Last Checked: [date/time]
- Sources Watched: [contracts/registers/agenda materials]
- Vendor Inventory: [new or changed rows]
- Current Watchlist / Open Items: [source-tagged dates, cost, renewal type, risk tier]
- Missing Contract Terms: [terms/documents to retrieve]
- Renewal / Review Calendar: [next milestones]
- Next Review: [date/cadence]

## Analysis Boundaries

*This watcher report extracts contract signals from available documents in a single AI pass. It does not replace attorney, finance, procurement, or IT review.*

**Items requiring verification before action:**
- [Renewal or notice deadline]
- [Procurement threshold or council approval requirement]
- [Termination, auto-renewal, or data ownership interpretation]
- [Cost projection or escalation assumption]

## What was not checked / not on file
<!-- Always include. Specific to this run, never boilerplate. Write "Nothing identified" only if that is true after looking. -->
- [Sources not reachable this run: document repository, contract register, municipal code, state reference missing or past its freshness window]
- [Materials expected and not found: contract, amendment, renewal notice, pricing exhibit, original approval]
- [Dates, costs or terms above that rest on inference or arithmetic, not the contract's printed words]
- [Questions only staff, finance, procurement, the clerk or the attorney can answer]
```

## Recommended Automation Pattern

Run this watcher:
- Monthly for the full vendor inventory
- Weekly when any Act Before Deadline renewal is inside 90 days
- After each council meeting where vendor contracts or amendments are approved
- Immediately when a renewal notice, amendment, or price increase arrives

Automation prompt:

```text
Run /municipal-governance:vendor-renewal-watcher for [municipality]. Watch contracts and vendor inventory for renewal, auto-renewal, notice, escalation, procurement, and data-export deadlines in the next [horizon]. Compare against prior watcher memory if present. Give each tier assignment its reason, tag every date, dollar amount and threshold with its source, note state/local procurement freshness, and end with what was not checked or not on file. Do not contact vendors, send notices, update external systems, or write watcher memory without confirmation.
```

## Skills Referenced

- `vendor-procurement` - lock-in, data portability, build-vs-buy risk, replacement tiers, and open-source alternatives
- `vendor-evaluate` - deeper renewal evaluation
- `public-finance` - fiscal impact and budget classification
- `municipal-code-analysis` - procurement and contract authority lookup
- `open-meetings-foia` - vendor-held public records and data access

## Related Skills

- `agenda-watcher` - catches upcoming renewal agenda items
- `budget-review` - analyzes renewal fiscal impact
- `grant-radar` - tracks funding that may affect vendor replacement or implementation

## Notes

- Never recommend missing a contractual notice deadline as leverage.
- Never recommend breaking a current contract; frame alternatives as future renewal planning.
- Treat negotiation strategy and attorney advice as sensitive. Keep local watcher memory factual.
- If a contract has an auto-renewal clause but no source-confirmed notice date, mark the date unknown and prioritize document retrieval.
