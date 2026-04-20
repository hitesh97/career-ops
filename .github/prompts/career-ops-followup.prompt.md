---
mode: agent
description: Follow-up cadence tracker — flag overdue applications and draft follow-up messages
---

Read #file:modes/followup.md.

Run the cadence calculator and interpret the output:

```bash
node followup-cadence.mjs
```

Then follow the mode file to identify overdue applications from `data/applications.md`, generate follow-up message drafts, and update `data/follow-ups.md`.
