---
name: say-what-an-id-is
description: "Every id in a message for a person (a request id, a PR number, a commit, a task id like T069, a spec number like 008, a session or worker id) is followed by what it is, in plain English, every time it appears."
date: 2026-12-07
---

# Say what an id is, every time

Carried over from Final Factory's harness (2026-10-03), where reports had become strings of ids only the agents who
wrote them could decode.

**Rule.** When anything a person reads mentions an id, say in plain English what it is, beside it, every time:
"PR #42 (move the ingest upload to signed URLs)", "T069 (the read-back check)", "spec 008 (the founder gate)". The id
stays, since it is what they search for; the words are what they read.

**How to apply.**

- Request or task: the id plus its goal in a few words. PR: the number plus what it changes. Commit: the short sha
  plus its subject.
- Repeat the words when the id comes back later in the same message.
- A table of ids gets a short description column.
- Before sending, scan for `w\d+`, `T\d+`, `#\d+`, spec numbers and 7-40 hex characters, and check each has its words.
- For the pilot founder, also translate the computer terms: say what a thing does for a pilot, not its software name.
