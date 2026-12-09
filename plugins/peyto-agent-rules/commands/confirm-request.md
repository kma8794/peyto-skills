---
description: Restate my request and wait for me to confirm it before starting work.
disable-model-invocation: true
---

Restate the most recent request I made in this conversation. If there is no clear request to restate, ask me which request I mean.

Use only what I provided and the existing conversation. Wait to investigate or start the work until I explicitly confirm the restatement.

Reply in this form:

```text
request: <my request, cleaned up and rephrased>
```

Preserve the substance, level of detail, and boundaries of my request. Clean up repetition, filler, and unfinished phrasing. Keep meaningful details and avoid adding requirements.

Add a separate `need to confirm:` section only if there is a serious risk or gap, substantial uncertainty about my goal, or an important misunderstanding of the context. State the issue plainly and ask only what you need to resolve it.

If I correct the restatement without authorizing execution, update it and wait for confirmation.
