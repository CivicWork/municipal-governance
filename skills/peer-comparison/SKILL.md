---
description: >
  This skill should be used when the user wants to compare how two or more
  municipalities handled the same thing: the same vendor or contract, a
  similar purchase, a policy, an ordinance, a fee, a capital project, or a
  budget choice. Triggers include "how did [other city] do this", "what did
  [city] pay for", "compare us to", peer city comparison, peer benchmarking
  of a specific decision, "is this price normal", or when an agenda item
  cites what other communities do and the user wants to see it for
  themselves.
---

# Peer Comparison

Put two or more cities' handling of the same decision side by side, from each city's own published record, so an official can see what is actually comparable and what isn't.

The classic case: a ten-year public-safety technology contract is on the agenda, a neighboring city approved a contract with the same vendor months earlier, and the question is what each city is buying, for how much, over what term, by what procurement route, and with how much documentation in front of its council.

## Trigger

User invokes `/municipal-governance:peer-comparison`

## Inputs

- The decision to compare (a vendor, a contract, a policy, a project)
- The home city's materials (uploaded packet, memo or contract; or the CivicAide connection)
- The peer cities, if the user names them; otherwise comparable communities from `municipal.local.md`

## How to start

If the user named the subject and at least one peer, begin. If they named no peer and `municipal.local.md` lists comparable communities, use those and say so in a line at the top. Ask one short question only when there is no way to tell which cities or which decision is meant.

## Where the record comes from

The comparison is only as good as each city's record, and the two records are rarely equally deep. Use what is available, in this order, and note for each city which route was used.

**Standalone (the default).** Each city's own public sources:
- its agenda and legislation portal (many cities publish agendas, packets, minutes and votes there), the city website's meeting pages, and the posted budget
- documents the user uploads
- the cooperative purchasing contract or state master contract the item cites, when it is public

Read the actual staff memo, contract, quote or minutes. A news article or a vendor press release about another city's purchase is a lead to the record, not a substitute for it; if that is all that could be found, say so.

**With the CivicAide connection (optional upgrade).** If the session has the CivicAide tools, see `civicaide-mcp` and start with `about_this_connection`. Where the peer cities are on the platform, one search across municipalities returns a separate section per city from each city's packets, minutes and standing documents, and the workflow needs far fewer steps:

1. One search for the subject across all readable municipalities, grouped by document, to see which meetings and documents mention it in each city.
2. For each city, the brief index for the meeting where it was decided, then the one item, then the packet pages that item cites.
3. Votes from the minutes, and payments to the vendor, where that city's record holds them.

Each city is read on its own and nothing is merged for you: build the comparison yourself and name the city on every fact. For a city the user is not a member of, only publicly posted material is readable. Check each city's coverage before concluding anything from an empty result. A peer city that is not on the platform is handled by the standalone route in the same comparison.

If neither route reaches a city's primary documents, that city's column says "record not reached" with what was tried. Don't fill it from general knowledge.

## What to compare

Pick the rows that fit the subject. For a contract or purchase:

| Row | What to look for in each city's record |
|---|---|
| What is being bought | Scope, quantities, bundled products and services, as the quote or memo lists them |
| Total and term | Not-to-exceed amount, term length, first-year and annual amounts |
| Per-unit view | Only when both records print the units (officers, devices, licenses). Show the arithmetic. If the scopes differ, say the per-unit figures are not like for like |
| Procurement route | Competitive bid, RFP, cooperative contract, sole source, as stated, and what the record says about why |
| What it replaces | Prior contracts consolidated, transfer credits, stated savings and what they rest on |
| Exit and change terms | Termination, non-appropriation, reassessment points, price locks, as the contract or memo states them |
| Funding | Fund, budgeted or not, as stated |
| What the council had in front of it | Staff memo? Quote? Contract? Only an agenda line? This is often the most useful row |
| Process and vote | Committee and council dates, vote, discussion noted in the minutes, when the minutes are posted |
| Payments | What the payment record shows, with the months it covers |

For a policy or ordinance, the rows become: what the rule requires, who it applies to, thresholds and fees, enforcement, exemptions, adoption date and vote, and what the record says about results.

**Differences are not verdicts.** A lower total in one city usually reflects a different scope, headcount or term, not a better deal. Report the difference, say what in the record could explain it, and turn what the record can't explain into a question for staff. Do not rank the cities or say which one got the better price unless the records print like-for-like units.

## Sources

Follow the Receipts convention in the plugin's `CLAUDE.md`. In a comparison every source tag names the city as well as the document and page: `[Riverton packet 2026-07-08 p.31]`, `[Lakeside agenda 2026-12-01 p.5]`, `[Lakeside workshop minutes p.18]`.

- Every dollar figure carries its city, document and page. Computed figures (per-unit, annualized, differences between cities) are tagged as this analysis's arithmetic with their inputs.
- A cell with no source in that city's record reads "not stated in [City]'s record" or "record not reached". An empty cell is information; an estimate in its place is not.
- A statute or code section is cited only when a city's materials or the state reference print it. Otherwise: "confirm the governing statute with the clerk or attorney".
- Peer cities in another state operate under different law. Say so where it matters instead of assuming the same rules apply.
- No High/Medium/Low confidence grades.
- A budget figure from a proposed, not-yet-adopted budget is labeled "proposed, not adopted" wherever it appears.

## Output Format

*Omit rows and sections the records can't support, and say why in the closing list.*

```markdown
# Peer Comparison: [Subject]

**Cities**: [Home city] and [Peer city], [Peer city]
**Prepared**: [Date]
**In one paragraph**: [What is the same, what differs most, and the one or two things the records don't explain.]

## Where each city's record came from

| City | Route | What was read | What that record does not hold |
|---|---|---|---|
| [Home] | [uploaded packet / city portal / CivicAide member read] | [memo pp. X-Y, quote pp. X-Y] | [e.g. contract terms not in packet] |
| [Peer] | [city portal / CivicAide public record] | [agenda p. X, minutes p. Y] | [e.g. no staff memo posted; minutes for the vote not yet posted] |

## Side by side

| | [Home city] | [Peer city] |
|---|---|---|
| What is being bought | [summary] [City doc p.X] | [summary] [City doc p.X] |
| Total and term | "$[X]" over [N] years [City doc p.X] | "$[X]" over [N] years [City doc p.X] |
| First-year / annual | $[X] [City doc p.X] | not stated in [City]'s record |
| Procurement route | [as stated] [p.X] | [as stated] [p.X] |
| What it replaces | [as stated] [p.X] | [as stated] [p.X] |
| Exit and change terms | [as stated] [p.X] | [as stated] [p.X] |
| Funding | [as stated] [p.X] | [as stated] [p.X] |
| What the council had in front of it | [memo + quote, N pages] | [agenda line only] |
| Process and vote | [dates, vote] [minutes p.X] | [dates; minutes not yet posted] |

## What is and isn't comparable

- [Scope difference that makes totals not like for like, with pages]
- [Per-unit arithmetic, only if both records print the units, with inputs shown]

## What the differences raise

1. [Question for staff that the comparison raises, e.g. "The peer's record describes a year-five reassessment point; does our contract have one?" with both sources]
2. [Question]

## What was not checked / not on file

- [Documents not reached for each city: contract, master cooperative agreement, minutes not yet posted]
- [Cities or routes tried without result, and what was tried]
- [Record coverage limits: date ranges, document kinds a city's record doesn't hold, payment months on file]
- [Figures above that are this analysis's arithmetic]
- [Legal or procurement points that need the clerk, purchasing staff or attorney]

---
*A comparison of what each city published. It is not a finding about price fairness or legal compliance.*
```

## Skills Referenced

- `vendor-procurement` - what to look for in contract scope, lock-in and terms
- `public-finance` - reading fiscal notes, funds and budget context
- `policy-evaluation` - comparison criteria for policies and ordinances
- `civicaide-mcp` - optional: the cross-city read, when the connection is available

## Notes

- Two or three cities compared carefully from primary documents beats eight compared from headlines.
- The records will usually be uneven. Say so at the top; an uneven comparison presented as even is the main way this goes wrong.
- When the home city's item is still pending, keep the comparison factual. It may become a public record, so keep political strategy and private notes out of it.
- Don't contact another city or send anything on the user's behalf. Suggest who the user or staff could ask.
- If the user wants a full evaluation of the home city's contract, use `vendor-evaluate` and bring this comparison in as one section.

## Related Skills

- `vendor-evaluate` - full evaluation of one contract
- `policy-research` - broader research on a policy question, beyond a city-by-city comparison
- `budget-review` - when the comparison is about a budget choice
- `meeting-prep` - when the compared item is on an upcoming agenda
