# Snyk Report Generator

Creates a full vulnerability report (HTML, PDF, CSV or JSON) from your Snyk data, with every
finding included. Snyk's own PDF export stops at 50 rows.

## Before you start

- **Node.js 22 or newer** (`node --version`). Nothing else to install.
- **Chrome, Chromium or Edge** for the PDF (optional; without it you still get the HTML report)
- **Your Snyk data**, one of:
  - a **CSV** exported from Snyk (Reports tab), or
  - a **Snyk API token** and your **region** (token from `https://app.snyk.io/account`), or
  - a local folder and the **Snyk CLI** (logged in with `snyk auth`)

If you use a token, set it once so you are not asked for it:

```bash
export SNYK_TOKEN=your-token
```

## What is in this repository

| Path | What it is |
| --- | --- |
| `snyk-auto-report.mjs` | The script. Run it with Node. |
| `Snyk Demo Report/` | A sample report (`snyk-report` as PDF, HTML, CSV and JSON), from a scan of the DVWA demo app. |

## Run it

```bash
node snyk-auto-report.mjs
```

You will see this:

```text
abhay@J6P2P7FVMP dist % node snyk-auto-report.mjs

> Where should the vulnerability data come from?
  1. Pull a full export from Snyk  Export API: every field, but lags new scans by about 2 hours
  2. Pull live results from Snyk  Issues API: includes scans that just finished; no EPSS or KEV
  3. Use a CSV I already exported  Reports tab download, or a saved export
  4. Scan a local folder with the Snyk CLI  snyk code test + snyk test; shows the code at every data-flow step
? number, or text to filter
```

Answer the questions as they appear (type a number, or press Enter for the default):

1. **Where should the data come from?**
   1. Pull a full export from Snyk
   2. Pull live results from Snyk
   3. Use a CSV I already exported
   4. Scan a local folder with the Snyk CLI
2. **Source details**
   - Options 1 and 2: region, token (if `SNYK_TOKEN` is not set), group or organisation,
     targets, time period
   - Option 3: pick the CSV file
   - Option 4: folder to scan, which scans to run
3. **Severities** to include (critical, high, medium, low)
4. **Status** to include (open, resolved, ignored)
5. **Output formats** (PDF, HTML, CSV, JSON)
6. **Output file name**

When it finishes it prints where the files were saved.

## Run it without questions

```bash
# From a CSV
node snyk-auto-report.mjs --csv issues.csv --format html,pdf

# From Snyk, critical and high only
node snyk-auto-report.mjs --from-api --region us --group <group-id> \
  --severity critical,high --since 30d --format pdf,csv
```

Useful options:

| Option | What it does |
| --- | --- |
| `--format html,pdf,csv,json` | Which files to create (default: html) |
| `--out name` | Output file name (default: `snyk-report`) |
| `--severity critical,high` | Only these severities |
| `--status open` | Only open issues |
| `--title`, `--prepared-for` | Text on the cover page |

All options: `node snyk-auto-report.mjs --help`

## Common problems

- **No PDF created:** install Chrome, Chromium or Edge, or add `--pdf-engine native`.
- **401 error:** the token is for a different region or has expired.
- **EPSS or CVSS missing from the report:** the CSV did not include those columns. Tick them
  when exporting, or use the Snyk export option instead.

Reports contain your vulnerability details. Keep them private.
