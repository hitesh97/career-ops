# GitHub Copilot Setup Guide

Career-Ops works natively with **GitHub Copilot in VS Code** (agent mode). This guide replaces the Claude Code workflow for users who prefer Copilot.

## Prerequisites

- [VS Code](https://code.visualstudio.com/) with the [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) and [GitHub Copilot Chat](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat) extensions installed
- An active GitHub Copilot subscription (Individual, Business, or Enterprise)
- Node.js 18+ (for PDF generation and utility scripts)
- (Optional) Go 1.21+ (for the dashboard TUI)

## How It Works

GitHub Copilot reads `.github/copilot-instructions.md` automatically on every chat session — this is the equivalent of `CLAUDE.md` for Claude Code. It loads the full career-ops behavioral rules, routing logic, and data contract into Copilot's context without any extra setup.

Prompt files in `.github/prompts/` act as the equivalent of `/career-ops` slash commands. You pick them from the Copilot Chat input to trigger specific modes.

## Quick Start

### 1. Install dependencies

```bash
cd career-ops
npm install
npx playwright install chromium   # Required for PDF generation
```

### 2. Set up your profile files

```bash
cp config/profile.example.yml config/profile.yml
cp templates/portals.example.yml portals.yml
```

Edit `config/profile.yml` with your name, email, target roles, salary target, and location preferences.

### 3. Add your CV

Create `cv.md` in the project root with your full CV in markdown format. This is the source of truth — never hardcode metrics anywhere else.

### 4. Open VS Code and start Copilot Chat

1. Open the career-ops folder in VS Code: `code .`
2. Open Copilot Chat: `Ctrl+Shift+I` (macOS: `Cmd+Shift+I`) or click the Copilot icon in the sidebar
3. Switch to **Agent mode** using the mode selector at the top of the chat panel
4. The `.github/copilot-instructions.md` file is loaded automatically

### 5. Run onboarding check

Ask Copilot to verify your setup:

```
Check my career-ops setup and make sure all required files are configured
```

Copilot will verify `cv.md`, `config/profile.yml`, `modes/_profile.md`, and `portals.yml` exist and guide you through anything missing.

## Using Prompt Files (Slash Commands Equivalent)

Prompt files replace Claude Code's `/career-ops` slash commands. To use them:

1. In Copilot Chat, click the **paperclip / attach** icon or type `/`
2. Select **Prompt...** from the dropdown
3. Pick the prompt file for the mode you want

Or reference them directly in your message:

```
/career-ops-evaluate
```

### Available Prompt Files

| Prompt File            | What it does                          |
| ---------------------- | ------------------------------------- |
| `career-ops`           | Show command menu or auto-detect JD   |
| `career-ops-evaluate`  | Evaluate a single offer (A-F scoring) |
| `career-ops-compare`   | Compare and rank multiple offers      |
| `career-ops-pdf`       | Generate ATS-optimized CV PDF         |
| `career-ops-scan`      | Scan portals for new offers           |
| `career-ops-pipeline`  | Process pending URLs from inbox       |
| `career-ops-apply`     | Live application assistant            |
| `career-ops-tracker`   | Application status overview           |
| `career-ops-contact`   | LinkedIn outreach message             |
| `career-ops-deep`      | Deep company research                 |
| `career-ops-training`  | Evaluate a course or certification    |
| `career-ops-project`   | Evaluate a portfolio project idea     |
| `career-ops-patterns`  | Analyze rejection patterns            |
| `career-ops-followup`  | Follow-up cadence tracker             |
| `career-ops-interview` | Interview prep for a specific company |

## Common Workflows

### Evaluate a job offer (full auto-pipeline)

Paste a job URL or JD text directly into the Copilot Chat. Career-ops auto-detects it and runs:

- A-F evaluation against your CV
- Evaluation report saved to `reports/`
- Tailored ATS PDF saved to `output/`
- Tracker entry written to `batch/tracker-additions/` and merged

### Scan for new offers

```
/career-ops-scan
```

Copilot runs `node scan.mjs` against your configured `portals.yml` and surfaces new matches.

### Check your pipeline

```
/career-ops-tracker
```

Shows a status breakdown of all applications in `data/applications.md`.

### Generate a CV PDF for a specific role

```
/career-ops-pdf
```

Copilot tailors your CV to the role and runs `node generate-pdf.mjs`.

## Differences from Claude Code

| Feature             | Claude Code                  | GitHub Copilot                                                        |
| ------------------- | ---------------------------- | --------------------------------------------------------------------- |
| Start session       | `claude` in terminal         | Open VS Code + Copilot Chat                                           |
| Slash commands      | `/career-ops scan`           | Prompt files (type `/` → Prompt...)                                   |
| Auto-loaded context | `CLAUDE.md`                  | `.github/copilot-instructions.md`                                     |
| Batch processing    | `claude -p` parallel workers | Run `batch/batch-runner.sh` manually or sequentially via Copilot Chat |
| Browser automation  | Playwright (full support)    | Playwright via terminal commands                                      |
| PDF generation      | `node generate-pdf.mjs`      | `node generate-pdf.mjs` (same)                                        |
| File editing        | Claude edits directly        | Copilot edits via agent mode                                          |

### Batch processing note

The `claude -p` parallel worker approach (`/career-ops batch`) is not available with Copilot. Instead, process offers one at a time through Copilot Chat, or run `batch/batch-runner.sh` manually in the terminal (it invokes `claude -p` directly, so requires Claude Code to be installed as well).

## Verify Setup

```bash
node cv-sync-check.mjs      # Check CV and profile sync
node verify-pipeline.mjs     # Check pipeline integrity
npm run doctor               # Full prerequisite check
```

## Tips for Best Results

1. **Attach relevant files** — In agent mode, Copilot can read files automatically, but you can also explicitly attach `cv.md` or `modes/oferta.md` with `#file:` syntax for faster context loading.
2. **Be explicit about intent** — Say "evaluate this offer" or "generate PDF for the Stripe role" rather than vague requests.
3. **Personalize early** — Ask Copilot to update `modes/_profile.md` and `config/profile.yml` with your career story, proof points, and preferences. The system improves with context.
4. **Use the agent mode** — Standard Copilot Chat won't execute terminal commands. Make sure you're in **Agent mode** for full pipeline support.

## Troubleshooting

**Copilot isn't reading my career-ops instructions**

- Ensure you have `.github/copilot-instructions.md` in the root of the workspace
- Confirm you're in Agent mode, not regular chat mode
- Restart VS Code if the file was just created

**PDF generation fails**

- Run `npx playwright install chromium` to install the browser dependency
- Check that Node.js 18+ is installed: `node --version`

**Prompt files not showing in the `/` menu**

- The prompt files must be in `.github/prompts/*.prompt.md`
- Restart VS Code or reload the window (`Cmd+Shift+P` → "Reload Window")
