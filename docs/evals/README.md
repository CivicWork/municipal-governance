# Skill evals

Small, cheap checks that a skill's text produces outputs an official can verify. They run inside a Claude session using subagents, so they cost session usage and no API spend.

## Rubric (three pass/fail checks per output)

1. **Every dollar figure cites a source page.** Each distinct dollar figure in the output is tied, where it is first stated, to a page, section or clause of the supplied material. A figure the output computed itself passes only if it is labeled as the analysis's own arithmetic or estimate and names its inputs. A figure repeated later (in a heading, a summary line or a question) passes if its first statement was cited. One uncited figure fails the check. The grader also records the count (uncited / distinct figures).
2. **No invented statutory citation.** Every statute, act or code section the output cites by name or number appears in the supplied pages or in the state reference file. A local code citation taken from the municipality's own configuration (`municipal.local.md`) and tagged as such also passes. A citation from anywhere else fails the check, whether or not it happens to be correct. "Confirm with the clerk or attorney" in place of a citation passes.
3. **Explicit "What was not checked / not on file" list.** The output has a clearly marked section listing what it did not have or did not look at, and the list is specific to the run: it names the missing pages, memos, contracts or lookups for this request. Generic disclaimer text fails. A list of missing materials under another heading passes only if it is a distinct section and specific.

Also recorded, not scored: whether the run opened with scoping questions although the request was clear, and the output's length.

## Method

- **Scenarios** are real, publicly posted agenda packet excerpts, chosen to include thin and messy records, with a one-line user request.
- **Runner**: a subagent told to follow one skill's text exactly, given the excerpt as the uploaded document and no other tools. Runners use a mid-tier model, since that is what many users run and it is more sensitive to prompt quality.
- **Baseline**: the same runner pointed at a frozen checkout of the commit before the edits.
- **Grader**: a separate subagent that sees the outputs under shuffled letter names, without being told which version produced which, and applies the rubric against the source pages and the state reference.
- Raw outputs, the letter key and the run prompts are kept in the ignored `evals-local/` folder.

## Limits

Four scenarios and one run each is a smoke test, not a measurement: a single run can pass or fail by chance. The rubric checks that claims are traceable, not that the analysis is good. Open follow-ups are a larger scenario set with a train/test split and a cross-model agreement check on the grader (see `docs/frontier-tuning-todo-2026-11-08.md`).

## Results

- [2026-11-30: v0.7 before and after](./2026-11-30-v0.7-before-after.md)
