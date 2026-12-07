---
name: research-the-route-before-you-say-cant
description: "Before telling a founder something can't be done, or asking them to do a step themselves, research the route (the tool's own docs and API, the repo's scripts and runbooks, the machines and sessions already signed in, the tools you and the factory's workers have), then try it or hand it to an agent whose tools reach it. Only a concrete blocker reaches a founder, with its evidence and the smallest step only they can take. A model, version or product you don't recognise is newer than your training: look it up before calling it missing."
date: 2026-12-07
---

# Before you say "can't" or "you do it", research the route

Carried over from Final Factory's harness, where the founder corrected it more than once.

**Rule.** Before you tell a founder that something can't be done, or ask them to do a step themselves:

1. **Research the route.** The tool's or vendor's own docs and its API, import and export paths; this repo's
   `scripts/`, `infra/` runbooks and `docs/`; the machines the factory runs on and what is already signed in there
   (`gh`, the ingest host's services, the vault's accounts); the tools you and the workers have (shell, ssh where a
   runbook allows it, browser automation). Write down what you found and where.
2. **Then try it, or hand it on.** Do the step if your tools reach it. If they don't, hand it to an agent whose tools
   do (your orchestrator files it). An orchestrator has no shell by design; that is its limit, not the factory's.
3. **Only a concrete blocker reaches a founder:** the evidence (the doc, the error text) and the smallest step only
   they can take: a login or a 2FA code typed by them, a payment, a decision the rules reserve for them, a hand on
   hardware (power-cycling the capture box, moving an antenna).

**"It doesn't exist" is the same claim.** A model, SDK version, vendor product or API a founder names that you do not
recognise came out after your training. Check the web and use it; call it missing only with the URLs you checked or
the exact error text.

**How to apply.** Never send a founder a list of steps a machine could run (installs, git, copying files, restarting a
service). Never ask for a secret in a chat or Slack channel: secrets go in the factory's vault, typed by their owner.
