---
name: look-early-by-breakdown
description: "After a consequential action (a live setting on the ingest host or capture box, a vendor run, a benchmark, a deploy), look early, at the breakdown that would show the likeliest failure (per frequency, per clip, per hour, per field), not at the overall total that hides it. Stop and report when the numbers are far from what you wrote down."
date: 2026-12-07
---

# Look early, by the breakdown that would show the failure

**Rule.** Write down before acting what you expect, in numbers, and the first check: when, and by which breakdown.
Then look at that breakdown early. A total hides the failure that matters; the breakdown shows it.

**Why.** Totals look fine while one part is broken: a transcription score of 96% overall while one frequency scores
60%; an ingest daemon "running" while every upload since a date returns 403; a capture box whose daily digest shows
zero transmissions for weeks while nothing alarms a person. Each was visible early in the right breakdown.

**How to apply.**

- Benchmarks: score per frequency, per speaker side (controller vs aircraft) and per field (callsign, runway,
  altitude), not just the overall word accuracy.
- Live changes (gain, squelch, frequencies, the ingest schedule): compare clips per hour and the founder's ear on a
  sample before and after; a change that makes audio worse is reverted, not explained away.
- Pipelines: count per stage (captured, uploaded, transcribed, graded) and check each stage's newest item time.
- If reality is far off, stop, find which failure it is, and report it with the breakdown. Change nothing on a guess.
