---
name: settle-your-own-guesses
description: "The evidence gate is self-enforced: settle a guess by research or measurement, record the basis, and proceed. Ask a founder only for money (the amount, once per decision, with the evidence), what the rules reserve for them, and a real fork research could not settle, with your recommendation. A failed CI run is read before it is re-run."
date: 2026-12-07
---

# Settle your own guesses

Carried over from Final Factory's harness (2026-10-02), where the founder said, in substance: be mostly autonomous;
don't run every decision by me; make sure your decisions rest on context and research; ask me to confirm the value
only when it spends real money.

**Rule.** A guess on a choice that affects the outcome is yours to settle: research it or measure it, record the basis,
and carry on. "A founder decided" is not a way out of research.

Ask a founder only for:

1. **Money:** the amount (a transcription vendor plan, a labeling budget, hardware), once per decision, with the
   evidence shown. In Wingman anything financial needs both founders' buy-in.
2. **What the rules reserve for them:** the pilot founder's word on aviation ground truth, anomaly definitions, pilot-facing
   wording and labels; the engineering founder's on scope, architecture, the constitution, safety boundaries and legal risk.
3. **A real fork research could not settle:** the options, what each rests on, and the one you recommend.

**Why.** Approving things you cannot judge is not a check. A founder asked to rule on a number they have no way to
weigh says yes; research by the agent would have caught it.

**How to apply.**

- The record stays a few lines; it is never a questionnaire for a founder.
- When a row is a guess, research in this order: the tool's or vendor's own docs, the value its own screen or API
  shows, our own data, other people's write-ups, a small reversible test.
- When unsure of a tunable, ship a configurable default with its basis and let the founder who owns it replace it.
- A CI job that failed is read (`gh run view <id> --log-failed | tail -80`) before anyone re-runs it.
- Before asking a founder anything, search what they already answered (`docs/research/FOUNDER-FEEDBACK.md`, the Slack
  thread, the spec). Re-asking an answered question costs their trust.
