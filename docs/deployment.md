<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/deployment.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Deployment: itTechnicianExams

Author: WR · [Back to README](../README.md)

## Requirements and dependencies

- PHP 8 with `mysqli` (XAMPP works).
- MariaDB or MySQL; the local `root` account without a password, as in the exam sheets.
- Node 18+ with Playwright only to rebuild screenshots and query result images.
- Run it only on a local test machine: the exam setup (root without a password) is not meant for a server.

## Install, configure, verify and roll back

Run one exam (database name and entry page are in `exams/exams.json`):

```bash
git clone https://github.com/vviktooor/itTechnicianExams.git
cd itTechnicianExams
mysql -e "CREATE DATABASE wedkowanie CHARACTER SET utf8mb4"
mysql wedkowanie < exams/inf03-2022-06-anglers-portal/sheet/baza.sql
php -S localhost:8080 -t exams/inf03-2022-06-anglers-portal
# open http://localhost:8080/solution/wedkuj.php
```

The exam folder is the web root, so `solution/` pages can link to `../answer/` and `../sheet/`. On XAMPP copy the exam folder to `htdocs/`.

Verify: the page renders without PHP warnings and shows data from the database.
Roll back: drop and re-import the database from `sheet/` (queries from `answer/kwerendy.txt` change data, for example `INSERT` and `ALTER TABLE`).

## Service health and diagnostics

- *Access denied for user 'root'*: the solutions connect as `root` without a password, like the exam; use a local test instance.
- *Table '…' doesn't exist* on Linux: table names are case-sensitive; the queries use the lowercase names from the dumps.
- `node tools/screenshots.mjs` prints `PASS`/`FAIL` per page and per query set; a PHP warning on a page counts as `FAIL`.

---

This document is updated with each release.
