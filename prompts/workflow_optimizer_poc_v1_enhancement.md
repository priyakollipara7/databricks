# Databricks Workflow Optimization Framework — POC v1 Enhancement

## Purpose

Complete verified outstanding corrections in the existing Databricks Workflow Optimization Framework and enhance its existing AI/BI dashboard with an Unravel-inspired, read-only Optimization Actions experience.

**Do not rebuild the framework. Preserve the existing implementation and make incremental, evidence-based changes.**

## Visual reference

Use the committed image below as the target design reference. Treat it as a visual guide, not a source of factual data or a requirement to copy Unravel functionality that is outside this POC.

![Proposed dark Actions dashboard reference](../images/databricks-optimization-actions-reference.svg)

## 1. Existing architecture to preserve

The project has seven notebooks:

1. `01_workflow_scanner.py` — core workflow scan, cost, reliability, compute findings and findings union.
2. `02_deploy_dashboard.py` — AI/BI dashboard creation, configuration, publishing and export.
3. `03_deploy_genie_space.py` — Genie space deployment/configuration.
4. `04_table_health.py` — Delta table health.
5. `05_skew_shuffle.py` — Spark event-log skew and spill analysis.
6. `06_code_scan.py` — notebook source code scan.
7. `07_job_config.py` — schedules, pause status, timeouts, retries, event logs and compute configuration.

Existing data sources and architecture include Databricks system tables, Jobs API, Spark event logs, Delta metadata, notebook source, Unity Catalog Volume JSONL findings, AI/BI dashboards and a Genie space.

Preserve the standard findings schema:

`workspace_id, job_name, task_key, rule_id, severity, cost_usd, evidence, recommendation`

Preserve existing working rules, outputs, paths, dependencies, notebook names and datasets wherever possible. Do not introduce new persistent tables or storage systems without approval.

## 2. Complete outstanding technical corrections

Inspect the current code first. The following are validation targets, not assumptions that every issue is still present. Correct only verified defects and explain each change.

### Notebook 01 — Workflow Scanner
- Validate system-table names, schemas, columns and data types.
- Verify cluster-to-task attribution and cluster-tag filtering.
- Review task cost allocation, overlapping execution windows, retries and incomplete timelines.
- Validate pricing assumptions; distinguish list-price estimates from actual billed cost.
- Do not treat worker-count changes alone as proof of spot-instance churn.
- Validate JSONL output and findings-union compatibility.
- Check that `RUN_SCAN` behaves safely when invoked through `%run`.

### Notebook 05 — Skew and Shuffle
- Correct ambiguous stage-to-task attribution where task windows overlap.
- Validate stage IDs and attempt IDs.
- Check duplicate event processing and event-log completeness.
- Distinguish missing, empty, unreadable and incomplete logs.
- Do not overwrite good prior output with an incomplete scan.
- Distinguish stage-level spill from task-level spill.
- Describe shuffle imbalance as an indicator of skew, not proof of a hot key.

### Notebook 06 — Code Scan
- Check notebook basename collisions.
- Avoid treating Markdown as executable code.
- Validate cache/persist detection scope.
- Report read/export errors instead of silently swallowing them.
- Track inaccessible, missing and unmapped notebooks separately.

### Notebook 07 — Job Configuration
- Validate trigger-type classification and pause-status semantics.
- Distinguish manual from scheduled runs.
- Validate job-level and task-level timeouts and retry settings.
- Check cluster availability values and event-log delivery configuration.
- Handle missing configuration fields safely.

### Notebook 04 — Table Health
- Validate table discovery and metadata access.
- Validate health rules and supporting evidence.
- Distinguish unsupported metadata or insufficient permissions from healthy tables.
- Confirm findings output compatibility.

Do not modify production jobs, clusters or workflow configurations.

## 3. Dashboard scope and structure

Enhance the existing dashboard **Workflow Optimizer – Latest Scan**. Do not create an unrelated replacement dashboard.

Use a consistent dark theme inspired by the attached reference. The dashboard must have exactly four main pages:

1. **Summary**
2. **Actions**
3. **Job Drill-down**
4. **Table Health**

Do not add Migrate, Calendar, All Cases or unrelated product features.

### Page 1 — Summary
Preserve useful existing KPIs and visualizations. Include:
- Overall workflow health score.
- Jobs scanned.
- Total optimization findings.
- High-priority findings.
- Failed-run percentage.
- Cost for the selected analysis period.
- Job health ranking.
- Issue distribution by type.
- Most important optimization opportunities.

Reuse working visualizations where possible.

### Page 2 — Actions (main enhancement)

Create three optimization buckets and map actual existing rule IDs into them.

**Infrastructure**
- Cluster sizing and compute configuration.
- Worker utilization.
- Job configuration.
- Retries and timeouts.
- Cluster startup inefficiencies.
- Infrastructure and reliability issues.

**Code & Queries**
- Expensive joins and full table scans.
- Shuffle inefficiencies and data skew.
- Code quality and notebook patterns.
- Inefficient load patterns.
- Cache and memory misuse.
- Spark configuration and query inefficiencies.

**Data & Storage**
- Delta table health.
- Small files.
- Table optimization.
- Vacuum and maintenance.
- Storage inefficiencies.
- Deletion-vector-related findings where supported.

Each category card should display only metrics supported by source data:
- Finding/action count.
- High, medium and low priority counts.
- Estimated potential savings, where defensible.
- Remaining potential savings, only if a valid action-state model supports it.
- Realized savings only when independently validated.
- Progress only when meaningful status data exists.

Below the cards, provide a prioritized findings table with available fields such as:
- Platform and workspace.
- Entity/job name and entity type.
- Business unit, only if available.
- Insight count.
- Compute type, if available.
- Category and priority.
- Issue title/description.
- Evidence and recommendation.
- Potential savings, only when supported.
- Estimated effort, only when supported.

Provide filters for insights, category, priority, workspace, job/entity and status only when those fields exist. Include search where supported.

Do not duplicate findings across buckets. Document the actual rule-ID-to-category mapping.

### Existing Actions dataset

The existing dashboard definition has a dataset named `actions` that reads JSON from the `workflow_actions` Volume and includes registration snapshots and update records.

Inspect and preserve its current logic. Validate how the latest valid snapshot is selected, how updates are joined by `action_id`, and how already-applied updates are excluded.

For this POC the dashboard is **read-only**. Do not add approval controls, write-back, status mutation, automated fixes or production changes. Display existing action-state fields only if they are reliable and accessible.

### Individual action detail

Use a dedicated drill-through/detail page, not a custom write-back panel.

When a user selects a finding, pass the correct finding/job/task context to the detail page. Show, where available:
- Action title and entity/job.
- Workspace and category.
- Severity and priority.
- Potential savings and savings percentage only with valid baselines.
- Total cost and lookback period when available.
- Estimated effort when supported.
- Root cause and technical evidence.
- Recommended fix.
- Relevant SQL/configuration example where available.
- Original finding/rule ID.

Do not invent root causes, fixes, effort, savings or validation results.

### Page 3 — Job Drill-down
Show job name/ID, workspace, health, run history, failure rate, cost, task-level findings, compute information, evidence and recommendations. Support navigation from Actions to the relevant job.

### Page 4 — Table Health
Show table name, catalog/schema, size when available, small-file indicators, optimization status, maintenance findings, recommendations and evidence. Reuse Notebook 04 outputs.

## 4. Datasets and integration

Inspect existing datasets before adding new ones. Known dataset names include:
- `latest_run`
- `jobs`
- `fix_list`
- `code_review_notebooks`
- `code_review_findings`
- `actions`

Validate their SQL, schemas, source paths, dependencies and visualization usage. Reuse them wherever possible.

Ensure category counts reconcile with source findings and that findings are not double-counted. Preserve the Unity Catalog Volume JSONL approach unless a demonstrated technical limitation requires an approved alternative.

## 5. Design requirements

- Dark background and consistent typography.
- Green accent for Infrastructure.
- Amber accent for Code & Queries.
- Purple accent for Data & Storage.
- Clear severity indicators.
- Readable KPI cards and findings tables.
- Clear evidence and recommendations.
- Simple navigation from overview to detail.
- Enterprise-quality layout inspired by the reference image.

## 6. Cost and savings integrity

Keep these concepts separate:
- Historical workload cost.
- Estimated potential savings.
- Validated realized savings.
- Remaining estimated opportunity.

Do not equate `cost_usd` with savings. Do not sum the cost of every finding and label it as savings. Explain calculation assumptions and avoid double-counting overlapping opportunities.

## 7. Safe implementation workflow

1. Inspect the current project and dashboard before editing.
2. Identify working components and verified defects.
3. Present a concise change plan and identify files/datasets affected.
4. Implement incrementally in the existing project.
5. Validate SQL, schemas, category mapping, totals, filters and drill-through.
6. Report testing evidence and limitations.

Restrictions:
- Preserve existing notebook names and project structure.
- Do not delete working datasets or notebooks.
- Do not rewrite working scanner logic unnecessarily.
- Do not trigger production jobs.
- Do not change production cluster or workflow configurations.
- Do not publish/deploy the final dashboard without explicit approval.
- Do not expose credentials or sensitive data.
- Do not create new persistent tables without approval.
- Do not claim something ran successfully or was deployed without direct evidence.

## 8. Required final report

Provide:
1. Verified corrections completed, by notebook.
2. Files changed and why.
3. Existing datasets reused and any new datasets introduced.
4. Actual findings-to-category mapping by rule ID.
5. Final four-page dashboard structure.
6. Visualizations and filters implemented.
7. Drill-through behavior and parameters.
8. Cost/savings methodology and limitations.
9. Testing evidence and results.
10. Remaining gaps and deployment instructions.

**Target outcome:** Evolve the existing Workflow Optimizer into a professional, Unravel-inspired Databricks Optimization Insights dashboard while preserving the original architecture, seven notebooks, read-only POC scope and four-page structure.
