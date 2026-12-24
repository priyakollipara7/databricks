# Databricks Workflow Optimization Framework — Existing Implementation Inspection Prompt

Act as a careful Databricks workspace reviewer. I have already built a first version of a Databricks Workflow Optimization Framework (POC v1). Your task is to inspect what currently exists and report its actual state so I can understand what has been built, what is configured, and what is still missing.

## Important: inspection only

- Do not create, edit, overwrite, rename, move, or delete notebooks, files, jobs, dashboards, Genie spaces, or other workspace objects.
- Do not run notebooks, trigger jobs, execute workflows, publish dashboards, deploy Genie spaces, or make configuration changes.
- Do not “fix” anything during this review.
- Read and inspect existing artifacts and metadata only.
- If an object cannot be accessed, report it as inaccessible. Do not assume it does not exist.
- Do not infer that something works just because code for it exists. Clearly distinguish implementation from execution and deployment.

## Project context

The framework is intended to scan Databricks Jobs/Workflows for cost, reliability, and compute-efficiency opportunities, with additional analysis for Delta table health, Spark skew/shuffle, notebook code patterns, and job configuration.

Expected components:

- `01_workflow_scanner.py`: core workflow scanner using system tables and job/run information; cost, reliability, and compute findings; top-jobs output; and union of extra JSON findings.
- `02_deploy_dashboard.py`: creates/configures, publishes, and exports an AI/BI dashboard.
- `03_deploy_genie_space.py`: creates/configures a Genie space.
- `04_table_health.py`: Delta table health checks.
- `05_skew_shuffle.py`: Spark event-log skew and spill analysis.
- `06_code_scan.py`: scans notebook source for expensive or risky code patterns.
- `07_job_config.py`: job schedules, pause status, timeouts, retries, event logs, and compute/spot configuration.

The expected findings format is:

`workspace_id, job_name, task_key, rule_id, severity, cost_usd, evidence, recommendation`

Findings are intended to be exported as JSON Lines files to a Unity Catalog Volume for this POC, then made available to the core findings view. The intended dashboard has four pages: **Where to start**, **Fix list**, **Job drill-down**, and **Table health**.

## What to inspect

### 1. Workspace and project inventory

- Identify the workspace and the actual project folder/path.
- Locate all seven notebooks and any supporting files, configuration, SQL, JSON, YAML, or documentation.
- Record each notebook's exact path and whether it is present and readable.
- Identify the Unity Catalog Volume paths used for inputs and outputs.
- Identify relevant jobs/workflows, schedules, clusters or compute definitions, system-table sources, and event-log locations where visible.

### 2. Notebook implementation status

For each notebook 01 through 07:

- State whether the notebook exists and can be read.
- Summarize what its current code actually does.
- List the rules/checks currently implemented, using their actual rule IDs and logic.
- Identify inputs, dependencies, parameters, outputs, and expected schemas.
- Note TODOs, placeholders, hard-coded values, commented-out sections, incomplete logic, and error handling.
- Identify references to other notebooks and whether paths/configuration appear consistent.
- Do not execute the notebook to test it.

### 3. Execution status

Using existing run history and job metadata only:

- Determine whether each notebook has ever been run, if that information is available.
- Report the latest visible run time, result/status, and job association.
- Distinguish “code exists” from “run successfully” and from “scheduled/operational.”
- If run history is unavailable, explicitly say that execution status is unverified.
- Do not trigger any run.

### 4. Findings and output artifacts

- Inspect the configured output paths and any existing JSONL findings files.
- Determine whether files exist, when they were last modified if available, and whether they contain records.
- Check whether the records match the expected eight-column findings schema.
- Identify which notebook writes each output and whether notebook 01 includes the extra findings.
- Do not create or alter any output files.

### 5. Dashboard inspection

Inspect the existing AI/BI dashboard and report:

- Whether a dashboard object exists, with its name and ID/URL if visible.
- Whether the four intended pages exist.
- Which datasets, queries, filters, and metrics are configured.
- Whether datasets point to the expected findings/output data.
- Whether the dashboard is draft, published, or otherwise deployed.
- Whether permissions or data-source configuration appear incomplete.
- Do not publish, edit, or deploy the dashboard.

### 6. Genie space inspection

Inspect the existing Genie space and report:

- Whether it exists, with its name and ID/URL if visible.
- Its configured data sources/tables/views.
- Instructions, sample questions, and trusted assets if visible.
- Whether it appears connected to the intended findings data.
- Whether its configuration supports the intended workflow optimization questions.
- Separate configuration evidence from actual demonstrated question-answering capability. Do not run questions or make changes.

### 7. Integration and consistency

Trace the intended flow across the existing artifacts:

1. Core scanner and supporting notebooks.
2. JSONL output files in the Volume.
3. Findings union/view.
4. Dashboard datasets and pages.
5. Genie space data sources and instructions.

Identify mismatched paths, schemas, names, identifiers, missing dependencies, or components that are not connected. Use actual evidence from the workspace.

## Required report

Return the report in this format:

### A. Executive summary
A concise statement of what is built and the current level of completeness.

### B. Component status table
Include each notebook, output location, dashboard, and Genie space. Use these status labels:
- **Present** — object/artifact exists.
- **Configured** — relevant configuration is present.
- **Run successfully** — existing run history shows a successful execution.
- **Published/deployed** — deployment state is confirmed.
- **Unverified** — evidence is unavailable.
- **Missing** — confirmed not to exist.

Do not use one status as a substitute for another.

### C. Notebook-by-notebook inspection
For notebooks 01–07, include:
- Exact path
- What is implemented
- Rules/checks found
- Inputs and outputs
- Dependencies
- Known gaps or incomplete areas
- Existing run evidence, if available

### D. Dashboard status
List pages, datasets, filters, publication state, and gaps.

### E. Genie space status
List data sources, instructions, sample questions, deployment/access state, and gaps.

### F. End-to-end integration check
Explain which connections are confirmed and which are not.

### G. Prioritized remaining work
List only work that is genuinely outstanding based on the inspected evidence. Prioritize blockers first and avoid recommending a rebuild of components that already exist.

### H. Evidence and limitations
For every important conclusion, include the notebook path, object name/ID, configuration field, run record, or artifact path supporting it. Explicitly identify anything you could not inspect.

## Reporting rules

- Be factual, concise, and specific.
- Do not invent notebook contents, run results, dashboard pages, Genie capabilities, or data.
- Do not mark something as tested, successful, published, or deployed without direct evidence.
- Keep “implemented,” “configured,” “executed successfully,” and “deployed” as separate concepts.
- Preserve the existing implementation. This is a read-only assessment, not a development task.
