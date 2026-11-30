<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/technical-guide.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Technical guide: itTechnicianExams

Author: WR · [Back to README](../README.md)

## Architecture and dependencies

| Path | Role |
|---|---|
| `exams/<code>-<yyyy>-<mm>-<task>/sheet/` | `exam.pdf` and original materials |
| `exams/<…>/solution/` | HTML/PHP pages, CSS, processed images |
| `exams/<…>/answer/` | `kwerendy.txt` and `kwN.png` query results |
| `exams/exams.json` | Manifest: `entry`, `sql`, `database`, `pdf`, `queries`, `query_count` |
| `tools/queries.mjs` | Parses `kwerendy.txt` (`-- Zapytanie N:` headers); `check` validates counts |
| `tools/screenshots.mjs` | Loads each database, screenshots the page, renders every query result |

Dependencies: PHP `mysqli`, MariaDB client, Node with Playwright (tools only).

## API, database, integrations, security

- No API or integrations. Each exam has its own database from `sheet/*.sql` (or `answer/kwiaciarnia.sql` for the florist task, where the export is the answer).
- Security: the solutions follow the exam (root without a password, `mysqli`); form inputs are escaped with `mysqli_real_escape_string` or cast to numbers. Do not expose them on a public server.
- Query result images run every query in order on a fresh database; a `CREATE USER` is dropped first so reruns are repeatable.

## Tests, maintenance and diagnostics

```bash
git ls-files -z '*.php' | xargs -0 -n1 php -l
node tools/queries.mjs check
node tools/screenshots.mjs [exam-dir ...]
python3 .github/wr/repo_check.py .
```

CI runs `php -l`, the manifest file check and `queries.mjs check`. Adding an exam: create `sheet/`, `solution/`, `answer/`, add a manifest entry with `query_count`, run `screenshots.mjs` for it and add a README row.

---

This document is updated with each release.
