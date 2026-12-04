# Database Migrations — QA Assistant & Smart AI-Powered Bug Triage

This directory contains the SQLite database deliverables for the **QA Assistant & Smart AI-Powered Bug Triage** system developed by team **Bug Busters1**.

> **Note:** this repository holds the team's early database design prototype: 13 tables, written for the M3 database design. It is not the schema the MVP in [`qa-ai-bug-triage`](https://github.com/Bug-Busters1/qa-ai-bug-triage) runs on; that application creates a single `bugs` table through SQLAlchemy. The files here are kept as the design record.

## Overview

The database layer is implemented on **SQLite 3** (`PRAGMA foreign_keys = ON`) to provide a lightweight, self-contained local database for development, manual QA validation, and automated testing.

## Database Schema (13 Tables)

* **Identity & Access**
  * `users` — System accounts and roles (`QA`, `DEVELOPER`, `TRIAGER`, `ADMIN`)
  * `projects` — Tracked software projects and lifecycle states
  * `project_members` — Project-level role assignments (`LEAD`, `QA`, `DEV`, `TRIAGER`, `VIEWER`)
* **Test Management & Execution**
  * `test_suites` — Test suites grouped by project and module
  * `test_cases` — Manual, automated, API, regression, and smoke test cases
  * `test_runs` — Test execution runs per environment and build version
  * `test_case_executions` — Individual test execution results, duration, and actual outcomes
* **Bug Tracking & AI Triage**
  * `bug_reports` — Reported defects, reproduction steps, severity, status workflow, and duplicate links
  * `bug_attachments` — Evidence files and logs attached to bug reports
  * `ai_triage_results` — AI-suggested severity/priority, duplicate  similarity scores, confidence scores, and reviewer approvals
  * `bug_comments` — Discussion notes and internal triage comments per bug
  * `bug_audit_logs` — Audit trail tracking status, severity, and assignee changes
* **Reporting & Metrics**
  * `qa_kpi_snapshots` — Daily quality and triage performance snapshots per project

## Usage with DB Browser for SQLite

1. Open **DB Browser for SQLite**.
2. Select **Open Database** and load the `.db` file from this folder.
3. Inspect tables and indexes under **Database Structure**, inspect seeded records under **Browse Data**, or run verification queries under **Execute SQL**.
4. Click **Write Changes** whenever modifying data or schema locally.

## Testing Workflow

With the schema and initial seed records in place, use this database as the baseline for:
* **Manual Testing**: Validating CRUD operations, status transitions, `CHECK` and `FOREIGN KEY` constraints, duplicate bug linking, and audit log tracking.
* **Automated Testing**: Running repeatable database and API/workflow checks against a clean or seeded SQLite test instance.
