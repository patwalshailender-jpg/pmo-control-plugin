---
name: pmo-control
description: "Use to change, test or package the PMO Control project management prototype: dashboards, CPM/PERT, earned value, Excel input and output, governance, server, MCP."
---

# PMO Control

Prototype project management office system. Work from a copy of the PMO Control source code that the user provides.

## Start

1. Read `README.md` and `SECURITY.md` in the source folder.
2. `pip install -r requirements-test.txt`, `python3 -m playwright install --with-deps chromium`, `npm run setup`. The Excel tests also need LibreOffice (`soffice`).
3. Run `bash test/run_all.sh` before changing anything, so later failures can be traced to the change.

## Layout

| Path | Contents |
|---|---|
| `src/engine.js` | Schedule (CPM), PERT, simulation, earned value, recovery plan, Pareto, NPV, IRR |
| `src/xlsx.js` | Excel reader and writer (styles and formulas), built on JSZip |
| `src/report.js` | Excel output report: Dashboard, Schedule, Tolerances, Alerts, Basis |
| `make_templates.py` | Builds the two input sheets |
| `src/sample.js` | Fictitious sample data used by the tests |
| `src/registers.js`, `modules.js`, `views1.js`, `views2.js`, `gui.js` | Registers and screens |
| `src/coverage.js` | Feature coverage status, glossary, standards list |
| `src/store.js`, `io.js`, `notify.js`, `app.js` | Storage, file exchange, alerts, actions |
| `kit/server`, `kit/mcp`, `kit/integration` | Server, MCP server, connectors and database schema |
| `build.py`, `make_kit.py` | Build the app and the IT kit |
| `test/` | All suites; `run_all.sh` exits 1 on any failure |

A new source file must be added to `ORDER` in `build.py`.

## Input and output

| Item | Where in the app | Rules to keep |
|---|---|---|
| Task sheet upload | Work > Tracker > Import and export | Match on task ID; blank keeps the value; `[clear]` empties it; nothing is deleted; invalid rows are listed and left out; period lock applies |
| Actual cost upload | Finance > Earned value | Replace (cumulative) or Add (period); preview control totals; period lock applies |
| Excel report | Insights > Reports | Earned value and tolerance state are live formulas; dates, float, RAG and alerts are values |

- Excel and CSV upload must apply the same rules as the entry screen. Microsoft Project, Jira and Primavera imports apply only the period lock.
- A new column in the task sheet must be a key in `IO.TASK_KEYS` and be added to `FIELDS` in `make_templates.py`.
- Excel files use Arial. Text is never written as a formula.

## Rules

- Keep standard project management terms (RAG, RAID, RACI, MoSCoW, WSJF, phase gate, escalation report, tolerance). Do not invent labels.
- Governance is named **Project Governance**. Do not use names or role terms that belong to a proprietary method or a trademark.
- Cite a standard's year only after checking it on an official page.
- No confidential or personal data and no secrets in the code.
- Before adding or keeping a library, check current security advisories.
- Keep defaults safe: MCP read-only, connectors dry-run unless told to send, HTTPS only outside localhost.
- State what is not built and what is untested. Never describe a planned item as working.
- Verify calculations with Python. A change to `src/engine.js` must still agree with `test/verify.py`.
- Accounting tags such as CAPEX/OPEX are not accounting conclusions; refer to IAS 16 and IAS 38.

## Change and verify

1. Make the smallest change. For a defect, reproduce it with a failing test first.
2. Run `bash test/run_all.sh`. Every line must read PASS.
3. Check changed pages in light, dark and mobile widths.
4. Report what changed, test counts computed in code, and what was not tested. Commit, push or publish only when the user asks.
