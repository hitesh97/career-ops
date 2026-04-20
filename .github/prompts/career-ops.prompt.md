---
mode: agent
description: Career-Ops command center — show available commands or auto-detect a job description
---

Read #file:modes/\_shared.md and #file:modes/auto-pipeline.md.

Also check if the user provided a job URL or JD text. If yes, run the full auto-pipeline (evaluate + report + PDF + tracker). If no input was given, show this menu:

```
career-ops — Command Center

Use these prompt files from Copilot Chat (type / to pick):
  career-ops-evaluate   → Evaluate a single offer (A-F scoring)
  career-ops-compare    → Compare and rank multiple offers
  career-ops-pdf        → Generate ATS-optimized CV PDF
  career-ops-scan       → Scan portals for new offers
  career-ops-pipeline   → Process pending URLs from inbox
  career-ops-apply      → Live application assistant
  career-ops-tracker    → Application status overview
  career-ops-contact    → LinkedIn outreach message
  career-ops-deep       → Deep company research
  career-ops-training   → Evaluate a course or certification
  career-ops-project    → Evaluate a portfolio project idea
  career-ops-patterns   → Analyze rejection patterns
  career-ops-followup   → Follow-up cadence tracker
  career-ops-interview  → Interview prep for a specific company

Or just paste a job URL or description directly — career-ops auto-detects it.
Inbox: add URLs to data/pipeline.md → then use career-ops-pipeline
```
