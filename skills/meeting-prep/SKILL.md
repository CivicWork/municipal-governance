---
description: >
  This skill should be used when the user needs a briefing for an upcoming
  council or committee meeting, at any depth. Triggers include any mention
  of meeting preparation, meeting briefing, council meeting preview,
  committee meeting prep, agenda review, agenda summary, agenda synthesis,
  packet synthesis, a quick rundown of an upcoming agenda, or when the user
  uploads an agenda or packet and wants to know what is on it, what needs
  attention, and what to ask.
---

# Meeting Preparation

Turn an agenda or agenda packet into a briefing an official can use: from a one-page rundown of what is on the agenda to a full briefing on the items that need a decision.

A quick agenda summary (in earlier versions a separate agenda summary command) is the Rundown mode below.

## Trigger

User invokes `/municipal-governance:meeting-prep`, or asks for an agenda summary or meeting briefing in their own words.

## Inputs

- Agenda or agenda packet (file upload, a link, `document-management` when authenticated, or the CivicAide connection when the municipality has one: see `civicaide-mcp`)
- Meeting date and body, if not printed in the materials
- Items the user cares about (optional)

## How to start

Start from what the user asked and what they supplied. Most requests already say what is needed:

| The user says or supplies | Mode |
|---|---|
| "Quick rundown", "what's on the agenda", an agenda with no staff reports | **Rundown** |
| "Prep me for Wednesday", a packet, no stated focus | **Standard** (the default) |
| Names two or three items, or says which votes they are undecided on | **Focused** on those items, a line each for the rest |
| "Give me everything", or a complex, contested meeting | **Comprehensive** |

Ask a question first only if the answer would change the briefing and can't be inferred, for example two meetings' materials were uploaded and it is unclear which one is meant. Otherwise pick the mode, say which one in a line at the top ("Standard briefing from the 20 pages supplied; tell me which items you want taken deeper"), and produce it. The user can redirect after seeing something useful.

| Mode | What it produces |
|---|---|
| **Rundown** | At-a-glance counts, the items worth a closer look and why, consent table, one short entry per action item, packet page map. One to two pages. No deliberation questions unless asked. |
| **Standard** | The rundown plus, for each action item, the ask, staff recommendation, fiscal impact, key points and a few questions. Consent items stay in a table. |
| **Focused** | Full treatment of the named items (code cross-references, fiscal detail, questions); one line each for everything else. |
| **Comprehensive** | Full treatment of every action item, code cross-references, procedural notes. Longest output. |

## Workflow

### 1. Load municipal context

Read `municipal.local.md` for council structure and committees, meeting procedures, fiscal thresholds, policy priorities and key contacts. If it is missing, proceed from the materials alone and list that under "What was not checked".

### 2. Read the materials, and note what is missing

Use the best available source: uploaded files or links, `document-management` when authenticated, or the CivicAide connection (see `civicaide-mcp`). If a connector is unavailable, work from what was uploaded.

As you read, keep a running list of what you did not have: items with no staff report, attachments referenced but not included, pages not supplied, pages with no readable text. That list becomes the closing section. An item is not routine merely because its supporting documents were missing; say the documents were missing.

Identify the meeting header (body, date, time, location), each agenda item with its number as printed, the action type, the staff recommendation, the fiscal impact if stated, and where in the packet each item's materials sit.

### 3. Sort items by how much attention they need

Use three tiers named in words, and give the reason and source for each assignment:

- **Needs close review**: large dollar amounts (above the threshold in `municipal.local.md` when one is set), code amendments, public hearings, multi-year commitments, items the packet shows as contested, items flagged for a special vote requirement in the packet, or items with thin or missing documentation relative to their size
- **Standard review**: moderate fiscal items, policy direction, appointments, time-sensitive matters
- **Routine**: minutes, routine renewals, informational reports

The tier is a reading aid, not a legal or fiscal conclusion. "Needs close review: ten-year term, $17.3M, no staff memo in the packet [packet p.5]" is useful; a bare label is not.

### 4. Brief each item to the depth of the mode

For an item given full treatment:

- **The ask**: the specific action requested, in the packet's words where possible
- **Staff recommendation** and its stated rationale
- **Fiscal impact**: amount, one-time or ongoing, funding source, whether budgeted, each as the packet states it
- **Code implications**: any code change involved (use `analyze-ordinance` for a full ordinance review)
- **Background**: how the item got here, related prior decisions, deadlines
- **Questions to consider**: a few specific questions that the materials raise and do not answer. Draw on the standard deliberation areas (fiscal impact, legal authority, policy alignment, who is affected, alternatives considered, timeline and capacity, risk and reversibility), but write questions about this item, not the generic list.

For consent items a table row is enough, plus a note on any the user might want pulled and why.

### 5. Procedural notes

Report what the materials say about hearings, notice, vote thresholds, public comment and closed sessions, with the page. Where the materials are silent, say "not stated in the packet; confirm with the clerk" in place of supplying a requirement.

When the briefing touches Open Meetings Act, public hearing, quorum, voting, notice or closed-session requirements, read `state-references/{STATE}.md` for the state in `municipal.local.md` and check `last_verified`, `freshness_window_days` and `status`. If the reference is missing or past its window, use it as background only and say so where it is used.

For a scheduled closed session, record only that it is scheduled and its stated purpose. Do not put closed-session deliberations, privileged legal advice, or confidential personnel or real-estate details into a briefing.

### 6. Sources

Follow the Receipts convention in the plugin's `CLAUDE.md`:

- Every dollar figure carries the page it was read from: `[packet p.12]`, `[staff memo p.2]`. For the figures a decision turns on, quote the packet's own words briefly.
- A total you add up yourself is tagged as arithmetic with the pages it came from, and says what it leaves out ("partial: 9 of 14 items state an amount").
- A statute or code section is cited only when it is printed in the materials or in the state reference, tagged with which (`[packet p.4]`, `[state-reference/IL, last verified 2026-03-01]`). Otherwise write "confirm the governing statute with the clerk or attorney". Do not supply a citation from memory.
- A claim with no source in the materials is tagged `[not in the materials]`, or better, the field is left as "not stated in the packet".
- Do not attach High/Medium/Low confidence grades.
- Do not imply staff reports, code sections or prior minutes were reviewed unless they were actually read in this session.

## Output Format

*Omit any section that doesn't apply. A short briefing for a short agenda is better than padded sections. In Rundown mode use the Quick Reference, Worth a Closer Look, Consent Agenda, a short entry per action item, Packet Map, and the closing list.*

```markdown
# Meeting Briefing
**Body**: [City Council Regular Meeting / Committee name]
**Date**: [Date and time]
**Location**: [Location]
**Mode**: [Rundown / Standard / Focused / Comprehensive], prepared from [what was supplied, e.g. "packet pp. 1-20 of 93"]

## Quick Reference

| | Count |
|---|---|
| Total items | [X] |
| Action items | [X] |
| Public hearings | [X] [packet p.X] |
| Consent items | [X] |

**Dollars on this agenda**: $[X] across [N] items that state an amount [arithmetic on pp. X, Y, Z]; [N] items state no amount.
**Largest single item**: $[X], [item] [packet p.X]

## Worth a Closer Look

1. **[Item #]: [Title]** - Needs close review: [reason] [packet p.X]
2. **[Item #]: [Title]** - Needs close review: [reason] [packet p.X]
3. **[Item #]: [Title]** - Standard review: [reason] [packet p.X]

---

## Consent Agenda

| # | Item | Amount | Source | Note |
|---|------|--------|--------|------|
| [A] | [Description] | $[X] | [packet p.X] | [Anything worth knowing] |

**Consider pulling**: [Item X - reason], or "none stand out from the materials supplied"

---

## Public Hearings

### [Item #]: [Title]
**Purpose**: [What the hearing is for]
**Required by**: [as the packet states it, with page] or "not stated in the packet; confirm with the clerk"
**Notice**: [what the packet says about notice, with page] or "not stated in the packet"
**Key issue**: [One sentence]

---

## Action Items

### [Item #]: [Title] - [Needs close review / Standard review / Routine]

**The ask**: [What the body is being asked to do] [packet p.X]

**Staff recommendation**: [Approve / Deny / Direct staff to...] [packet p.X]

**Fiscal impact**: $[amount], [one-time / ongoing], [funding source], [budgeted or not], each as stated [packet p.X]

**Key points**:
- [Point] [packet p.X]
- [Point] [packet p.X]

**Code impact** *(if applicable)*: [Current provision and proposed change] [packet p.X / municipal-code §X]

**Background**: [Brief context] [packet p.X]

**Questions to consider**:
1. [Specific question the materials raise and don't answer]
2. [Specific question]

---

[Repeat for each action item at the depth of the mode]

---

## Informational Items

- **[Item #]: [Title]** - [Topic, presenter] [packet p.X]

## Procedural Notes

- **Special vote requirements**: [items and the requirement as the packet states it, with page] or "none stated in the packet"
- **Public comment**: [as the agenda states it] [packet p.X]
- **Closed session**: [scheduled or not; stated purpose only] [packet p.X]

## Packet Map

| Section | Pages |
|---------|-------|
| Agenda | pp. 1-[X] |
| [Item] staff report | pp. [X]-[Y] |

## Before the Meeting

- [ ] [Specific thing to read, ask staff, or confirm]
- [ ] [Specific thing]

## Analysis Boundaries
<!-- Include only when an item marked "Needs close review" involves a code amendment, significant fiscal impact, or legal risk. Omit for routine agendas and in Rundown mode. -->

*This briefing is one AI pass over the materials. These conclusions deserve a second reviewer before anyone acts on them:*

| Item | What needs verification | Who |
|------|------------------------|-----|
| [Item X] | [Specific claim, e.g. "fiscal total rests on the staff memo, not independently modeled"] | Finance staff |
| [Item Y] | [Specific claim, e.g. "vote threshold as stated in the packet; not checked against council rules"] | Clerk or attorney |

For complex or contested items, consider a deeper review before the vote (attorney review, staff analysis, or a multi-perspective tool such as PolicyAide).

## What was not checked / not on file

- [Materials expected and not supplied, e.g. "Packet pages 21-93 were not supplied: items D through H are covered from their agenda titles only"]
- [Items with no staff memo or attachment in the packet]
- [Sources not available this run, e.g. "municipal code not looked up", "state reference is past its freshness window: procedural notes are orientation only"]
- [Figures above that are this briefing's arithmetic or inference, not printed in the packet]
- [Questions only staff, the clerk or the attorney can answer]

---
*Prepared for the official's own preparation. Check the full packet before relying on any figure, and confirm legal and procedural requirements with the clerk or attorney.*
```

## Skills Referenced

- `parliamentary-procedure` - quorum, voting requirements, motion procedures
- `open-meetings-foia` - notice and closed-session orientation, questions for the clerk or attorney
- `public-finance` - fiscal impact analysis for budget items
- `municipal-code-analysis` - code amendment analysis for ordinance items
- `ethics-conflicts` - items where an official may need to consider recusal

## Notes

- Match depth to the mode. A rundown that runs ten pages has failed at its job; so has a comprehensive briefing that skips the hard item.
- Always give page references. They are what lets the reader check the briefing against the packet.
- The focus belongs on the two or three most consequential items. Contacting staff before the meeting to resolve factual questions is standard practice; the "Before the Meeting" list should make that easy.
- If a fiscal total is summed from only some items, label it as partial and say what is excluded.
- For consent items, a table row is sufficient unless the user asks to pull one.
- Treat briefings as potentially public records. Keep campaign strategy, personal political notes, closed-session substance, privileged legal advice and private constituent details out of the briefing unless the user explicitly asks for a separate non-governmental note.
- Do not rely on a stale or missing state reference for Open Meetings, public hearing, closed-session or voting guidance; say that the point needs the clerk or attorney.
- Cross-reference policy priorities from `municipal.local.md` when it is configured.
- Note any parsing uncertainty (scanned pages, tables that did not read cleanly) in the closing list.

## Related Skills

- `analyze-ordinance` - deep analysis of any ordinance on the agenda
- `budget-review` - detailed fiscal analysis of budget items
- `vendor-evaluate` - a contract or procurement item that deserves its own evaluation
- `agenda-watcher` - watch for the packet, addenda and agenda changes before the meeting
- `meeting-close-out` - capture outcomes and follow-ups afterward
- `civicaide-mcp` - optional: read the packet and the city's record through CivicAide, if your municipality uses it
