---
name: evidence-gate
description: "Before any consequential action in Wingman (spending money on a vendor or labeler, sending anything to a founder or outside, changing a live setting on the ingest host or the capture box, merging product or safety-boundary work, deleting data, reporting a fix or a benchmark result as done) or recommending one: list the choices, say what each rests on (measured, sourced or guess), settle your own guesses by research, name how it could fail, then proceed. Holds the lessons (research the route before you say can't, settle your own guesses, say what an id is, look early by the breakdown). Use before acting on anything unverified, when writing a report with numbers, and after any miss (add a lesson)."
---

# Evidence gate: research the decision before acting

Carried over from Final Factory's harness (ff-agents `evidence-gate`, 2026-10), adapted to Wingman.

One rule: **every choice or claim behind a consequential action carries a basis that fits it, and you do not act while
one that affects the outcome is a guess.** You enforce this on yourself and then proceed. It is not a form for the
founders to fill in.

## When it applies

Both must hold.

- **Consequential.** It spends money (a transcription vendor, a labeling run, a paid tier), sends something outside the
  repo (Slack, TestFlight, a vendor upload, an email), changes a live setting (the ingest daemon on the ingest host, the
  capture box's frequencies or gain, Railway), merges product, copy or safety-boundary work, deletes data you cannot
  restore (audio, labels, the ingest store), or reports something as done or as a benchmark number. A founder will act
  on it.
- **Uncertain.** At least one choice that affects the outcome is not already measured for this same setup.

Reading, drafting, local edits, tests and ordinary pull requests need none of this. The gate never relaxes the
advisory-only safety boundary in AGENTS.md: no record makes it acceptable to present Wingman as authoritative.

## The record: a few lines, written before the action

| Choice or claim | Value | Basis |
|---|---|---|
| each thing you are about to set or assert | | MEASURED: how. SOURCED: the source, and why it fits this case. GUESS. |

1. **List the choices first.** Take them from the action itself: every field you will fill in, every claim your pull
   request or report makes ("fixed", "97.1% on KLGA tower", "no copy change"). Research questions come from the GUESS
   rows. A topic is not a research question.
2. **MEASURED** means you measured the thing the row claims. A unit test on synthetic fixtures does not measure real
   receiver audio; a mechanical exact-field score does not measure founder acceptance (that is the pilot founder's adjudicated
   judgment, recorded in `evaluations/founder-gates.md`).
3. **SOURCED** needs a source that fits: same provider, model version, terms date and airport. The provider's own docs
   and terms come first. A source about other conditions is a guess with a link.
4. Then three lines. **Fails if:** the three likeliest ways, and what would show each. **Expect:** numbers. **First
   check:** when, by which breakdown, and the result that means stop.

Write it where the action is recorded: the pull request (`## Evidence`), the founder-feedback round, the report.

## The gate is yours to pass

A GUESS on a row that affects the outcome blocks the action. Settle it yourself, in this order: the tool's or
provider's own docs, the value its own screen or API shows, our own data (the repo, the ingest store, the logs), other
people's write-ups, a small reversible test. Record the basis and carry on. Don't hand the founder the question.

Ask a founder only for:

1. **Money.** They confirm the amount (a vendor plan, a labeling budget, a paid tier), once per decision, with the
   record in front of them.
2. **What the rules reserve for them:** the pilot founder's word on anomaly definitions, wording and labels; the engineering founder's on scope,
   architecture, the constitution and safety boundaries; deleting their data; publishing in their name; a TestFlight
   or pilot-facing release.
3. **A real fork research could not settle:** the options, what each rests on, and the one you recommend.

**Merging is not on that list.** Once the verification is done and CI is green, merge your own pull request.

## After the action

Do the first check when you said you would, by the breakdown you named, against the numbers you wrote. If reality is far
off, stop, find which failure it is, and report. Change nothing on a guess.

## Reports

- Lead with the result and anything a founder must decide.
- Label every number MEASURED, SOURCED or GUESS, and say what you saw yourself rather than what a title or a tool
  verdict implies.
- Say what every id is, every time ([lesson](lessons/say-what-an-id-is.md)).
- Write to the pilot founder in plain English or aviation terms, never computer-science jargon.

## Lessons

Read the one that matches what you are doing. Each has the rule, why (the miss that paid for it), and how to apply it.

- [Research the route before you say "can't" or "you do it"](lessons/research-the-route-before-you-say-cant.md)
- [Settle your own guesses](lessons/settle-your-own-guesses.md)
- [Say what an id is](lessons/say-what-an-id-is.md)
- [Look early, by the breakdown that would show the failure](lessons/look-early-by-breakdown.md)

Wingman-specific lessons (the founders' corrections, from Slack and the founder-feedback rounds) live in the wingman
repo itself, in `docs/lessons/`, because they quote private product and people details this public repo must not hold.

## Adding a lesson: before every DONE

After a miss a founder had to correct, or a hard-won finding the next session would pay for again, add a lesson before
you call the work done: a generic one here (with the `publish-harness` skill and a version bump), a Wingman-specific one
in the wingman repo's `docs/lessons/` (with its line in `docs/lessons/README.md`). One rule per file, with the date, the
founder's words when they gave any, and how to apply it.
