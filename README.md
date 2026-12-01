# Office Automation Scripts

A Python tool and a Power Automate flow that take repetitive reporting chores off a support team's plate: a weekly ticket-aging workbook and a daily "tickets due a response" Teams reminder.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-2.x-150458?logo=pandas&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-4B5563)
![Power Automate](https://img.shields.io/badge/Power%20Automate-flow-0066FF?logo=powerautomate&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757?logo=anthropic&logoColor=white)

<!-- showcase:banner:start -->
> 🧭 Part of **Abdul Raqeeb Khatri's portfolio**: [📂 Hub](https://github.com/Ark310/portfolio) · [🌐 Site](https://portfolio.khatris.ca) · [💼 Experience](https://github.com/Ark310/experience)
<!-- showcase:banner:end -->

## Overview

Every week someone exported tickets from the support portal, filtered them in Excel, bucketed them by how late they were and typed the numbers into a management summary. Every morning someone checked how many clients were waiting on a reply. This repo collects the pieces written to automate those jobs. The monthly report exports live in their own repo, [monthly-reports-automation](https://github.com/Ark310/monthly-reports-automation).

| Folder | What it does | Status |
|---|---|---|
| [`scripts/weekly-ticket-aging-report/`](scripts/weekly-ticket-aging-report/) | Two exports + last week's numbers → four-sheet Excel aging summary | working tool |
| [`flows/`](flows/) | Daily Power Automate reminder built on [tickets-due-response-monitor](https://github.com/Ark310/tickets-due-response-monitor) | description only |

<!-- showcase:why-impact:start -->
## 💡 Why I Built It

Every week someone bucketed late tickets in Excel by hand, and every morning someone checked how many clients were waiting on a reply.

## 📈 Impact

- The weekly aging summary is generated from two exports and last week's numbers.
- The daily check became a Power Automate reminder built on the due-response monitor.

`weekly + daily chores automated`
<!-- showcase:why-impact:end -->

## Features

- **Forgiving file loading:** CSV (UTF-8 → Latin-1 → cp1252 fallback), XLSX and legacy XLS.
- **Aging buckets:** days past internal target date, from *On Track* to *201+ days*, with scoping tickets split out as *Pending Assignment*.
- **Week-over-week deltas:** last week's figures typed into the form; % change and % of total computed.
- **Multi-sheet output:** headline table, project pivot, per-organization totals, overdue status counts.

## Tech Stack

Python 3.10+ · pandas · openpyxl / xlrd · Tkinter · Microsoft Power Automate (cloud + Desktop)

## Getting Started

```bash
git clone https://github.com/Ark310/office-automation-scripts.git
cd office-automation-scripts
python -m venv venv && venv\Scripts\activate      # Windows
pip install -r requirements.txt

python scripts/weekly-ticket-aging-report/weekly_report.py
```

## Configuration

The weekly report reads column positions from the portal's export layout (see its README). The flow's schedule and channel are placeholders in [`flows/`](flows/).

## Project Journey

| When | What |
|---|---|
| 28–30 Jan 2026 | Smoke-tested Python from Power Automate, created the daily reminder flow's run shortcut, and wrote the weekly aging report tool. |

**Left out on purpose:**

- an Excel Office Script (`.osts`) that could not be read from its cloud-only storage when this repo was assembled;
- a vendor PowerShell module (Microsoft PowerToys configuration), which is third-party code, not the author's;
- the throwaway smoke-test script;
- the Seal Report API experiments, which are already published with fuller history in [monthly-reports-automation](https://github.com/Ark310/monthly-reports-automation);
- HTTP archives, debug logs and generated client reports, which are real data.

## 🤖 Built with AI

- No Claude Code or Codex sessions were recorded for these files (Jan 2026). They pre-date the author's agent-driven workflow.
- **Claude Code** assembled this repo: it reconstructed the history from file timestamps, anonymized the internal organization name, and wrote the docs.
- History: **1 commit reconstructed from file timestamps** (Jan 2026), plus finishing commits. All commits are co-authored with Claude.

## License

[MIT](LICENSE) © 2026 Abdul Raqeeb Khatri

---

Author: **Abdul Raqeeb Khatri** · `git clone https://github.com/Ark310/office-automation-scripts.git`

<sub>History was reconstructed from the original files' modification times. The flow's tenant, environment and workflow IDs are omitted.</sub>

<!-- showcase:footer:start -->
---

<p align="center"><a href="https://github.com/Ark310/portfolio">← Back to the portfolio hub</a> · <a href="https://portfolio.khatris.ca">Interactive site</a> · <a href="https://github.com/Ark310/experience">Experience</a></p>

**Related projects:** [Weekly Time Reports](https://github.com/Ark310/weekly-time-reports) · [Resource Matrix](https://github.com/Ark310/resource-matrix) · [Support Portal Dashboard Widgets](https://github.com/Ark310/support-portal-dashboard-widgets)
<!-- showcase:footer:end -->
