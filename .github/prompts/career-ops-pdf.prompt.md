---
mode: agent
description: Generate an ATS-optimized tailored CV PDF for a specific role
---

Read #file:modes/\_shared.md and #file:modes/pdf.md.

Ask the user which role/report to generate the PDF for if not specified. Then follow the PDF generation workflow: tailor #file:cv.md to the role, inject into #file:templates/cv-template.html, and run:

```bash
node generate-pdf.mjs
```

Output goes to the `output/` directory.
