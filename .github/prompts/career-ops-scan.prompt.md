---
mode: agent
description: Scan configured portals for new job offers matching your profile
---

Read #file:modes/\_shared.md and #file:modes/scan.md.

Run the scanner using the portals configured in `portals.yml`:

```bash
node scan.mjs
```

Follow the workflow in the mode file to process any new offers found, deduplicate against `data/scan-history.tsv`, and add qualifying offers to `data/pipeline.md`.
