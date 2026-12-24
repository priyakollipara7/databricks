# Prompt 6 — Final Approved Implementation and Reporting Requirements

## Purpose and authorization

Implement the Databricks Workflow Optimization Framework POC to the expected operational level described below. This prompt consolidates the approved non-security implementation and reporting requirements.

**Approved:** non-security implementation, JSONL action storage, source changes, synthetic testing, feature-branch commits, concise report generation, and Gmail draft preparation where the required connector is available.

**Not approved:** security remediation, destructive historical cleanup, credential rotation, live workflow deployment, dashboard publication, live Genie modification, scheduled production execution, or automatic email sending. These require separate explicit approval.

Inspect the current repository, branch, notebooks, job configuration, dashboard, Genie space, and existing data contracts before changing anything. Preserve existing working functionality and history. Do not rebuild components unnecessarily.

Use the existing feature branch if it exists:
`feature/workflow-optimization-framework`
If it does not exist, report that and request or create an appropriate feature branch only if permitted by the repository workflow. Do not commit implementation work directly to the production branch.

## 1. Deferred security work and safe handling

Security remediation is deferred. Do not rotate credentials, purge or delete historical records, run VACUUM/REORG PURGE, rewrite Git history, delete outputs, or alter exposed historical records.

Do not reproduce or expand known sensitive values. Newly generated evidence, action records, reports, logs, dashboard datasets, and Genie responses must redact passwords, tokens, keys, and other secret values. Do not include raw Spark configuration secrets, secret hashes, or credential values.

Clearly label the existing exposure as **unresolved / deferred**. Do not claim it has been remediated. If a non-security task cannot safely proceed without modifying exposed historical data, stop and report the dependency.

## 2. Preserve existing contracts and resources

Keep the existing eight-column findings contract unchanged:

`workspace_id, job_name, task_key, rule_id, severity, cost_usd, evidence, recommendation`

Preserve existing history tables and records, including:
- `wfo_runs`
- `wfo_job_history`
- `wfo_findings`
- `wfo_code_reviews`

Do not overwrite or publish the live dashboard or Genie space. Do not deploy or change the live workflow job. Provide proposed deployment steps separately for later approval.

Do not run stale dashboard or Genie deployment notebooks as a shortcut.

## 3. Approved JSONL action storage

Use the Unity Catalog Volume location:

`/Volumes/databricks_monitoring/nonprod/findings/workflow_actions/`

Keep this directory outside `extra_findings_path`, so action files are not accidentally ingested as findings.

Use:
- `register/workflow_actions_<run_id>.jsonl` — complete action-register snapshot for each scan.
- `updates/<action_id>_<utc_timestamp>_<user>.json` — append-only human update records.

Never overwrite earlier snapshots or update files. Reconstruct current action state from the latest register snapshot plus subsequent updates in timestamp order. Validate JSON records and isolate malformed files so one bad file does not fail the entire workflow. Report skipped files and parsing errors.

Document JSONL limitations, including lack of transactions and possible concurrent-update conflicts. Implement safe update validation and avoid silent last-write-wins behavior where possible. Do not create Delta action tables.

## 4. Action-management components

Implement or update these components, following existing repository conventions:
- `wfo_actions_common`: shared schema, normalization, fingerprints, redaction, playbooks, lifecycle validation.
- `wfo_build_actions`: build and reconcile actions from findings.
- `wfo_update_action`: owner, status, target date, validation, and authorized closure updates.
- `wfo_actions_tests`: synthetic test suite.

Each action should contain, as applicable:
- Stable action ID and finding ID.
- Workspace, DPL, resource type, resource name.
- Job, task, notebook, and table references.
- Rule ID, issue title and description, severity and priority.
- Detection source and redacted evidence.
- Business/technical impact.
- Probable root cause and confidence; AI-suspected causes must be labelled suspected until verified.
- Recommended action and ordered steps.
- Required team and assigned owner.
- Approval requirement and status.
- Created, target, implemented, and closed timestamps.
- Validation criteria, method, result, verifier.
- Related job run, reference link, fingerprint, first/last observed timestamps, observation count, scan signal, consecutive not-detected count, reopening reference, and related jobs.

Use role-based team names where an individual owner is unknown. Never invent people or approvers.

## 5. Fingerprints, grouping, and lifecycle

Use distinct deterministic fingerprint strategies:

- Measured/configuration job-task findings: workspace + normalized job + task + rule.
- Table findings: workspace + fully qualified table + rule, independent of reporting job.
- AI code findings: workspace + notebook/task + rule + normalized issue discriminator.
- AI failure findings: use a stable discriminator for the same underlying failure.
- Security findings: do not expose credential values or hashes in fingerprints.

Multiple jobs reporting the same table issue should produce one action with all reporting jobs in `related_jobs`.

Distinct AI issues under the same rule must remain separate. An AI issue appearing in multiple tasks of the same notebook may be grouped only when the normalized issue and remediation are genuinely equivalent. Different fixes or validation paths must remain separate.

Do not merge unrelated issues just to reduce counts. Reconcile raw finding rows, distinct fingerprint groups, excluded/non-actionable findings, and resulting actions. Use latest audit counts as reconciliation inputs:
- 46 measured job/task finding rows.
- 113 table finding rows, representing 99 distinct table/rule pairs.
- 368 AI code finding rows, representing 282 job/task/rule combinations before the additional issue discriminator.

Explain any differences rather than forcing action counts to equal finding counts.

Preserve action IDs, owners, status, target dates, and validation history across scans. A closed issue that genuinely reappears creates a new action with `reopened_from`. Do not automatically reopen rejected or false-positive actions.

Lifecycle statuses:
`DETECTED, NEEDS_INVESTIGATION, READY_FOR_ACTION, IN_PROGRESS, IMPLEMENTED, VALIDATION_PENDING, CLOSED, DEFERRED, REJECTED, FALSE_POSITIVE, UNABLE_TO_VALIDATE`.

Never automatically close an action because a finding disappears. Use `NOT_DETECTED` only when the check ran and the resource was in scope. Use `NOT_EVALUATED` when a check or resource was skipped. Closure requires validation or an authorized override. False-positive and closure overrides require authorized approval.

## 6. Scanner and coverage reliability

Improve scanner reliability without changing the findings schema:
- Read extra JSON files independently.
- Isolate malformed/unreadable files and report them.
- Record which checks ran and which resources were evaluated.
- Distinguish scanned, skipped, and not-evaluated resources.
- Ensure skipped skew checks are not represented as resolved.
- Do not invent findings for checks that did not run.
- Preserve source distinctions between measured, configuration, AI code-review, and AI failure findings.

## 7. Workflow integration

Integrate action building after `save_history` with the appropriate dependencies and Volume path parameter. Preserve existing job behavior. Do not deploy the live job or schedule recurring production runs. Provide the exact proposed job configuration changes for review.

## 8. Dashboard source changes

Develop an Actions page in dashboard source only. Include:
- Total actions.
- Open actions.
- High-priority open actions.
- In-progress actions.
- Awaiting-validation actions.
- Closed actions.
- Overdue actions.

Provide filters for DPL, workflow/job, table, severity, priority, owner, and status. Show concise evidence, recommended steps, validation criteria, scan signal, and reference link. Read the latest action snapshot and apply update files consistently.

Do not publish or replace the live dashboard. Provide deployment instructions separately.

## 9. Genie source/instruction changes

Prepare the action data source and Genie instructions, but do not modify the live Genie space without separate approval.

If JSONL cannot be queried directly, propose a supported read-only ingestion or view approach. Do not create Delta action tables.

Genie must distinguish:
- Detected vs resolved.
- `NOT_DETECTED` vs `NOT_EVALUATED`.
- AI-suspected vs confirmed root causes.
- Recommended vs implemented actions.
- Validation pending vs successfully closed actions.

Do not expose unredacted evidence or claim security remediation is complete.

## 10. Standardized concise reporting

Create a reusable reporting component that generates reports after the relevant workflow tasks finish. Reports must be **short, straightforward, and action-oriented**, not essays or lengthy audit narratives.

### PDF — Quick Action Report

Target approximately 2–4 pages for a typical run; expand only when the number of priority issues genuinely requires it.

Include:
1. Title: Databricks Workflow Optimization Report.
2. Workspace, DPL, scan date/time, and run ID.
3. Overall execution status.
4. Counts of workflows/jobs/tasks/tables evaluated.
5. Findings by severity.
6. Actions by priority and status.
7. Immediate priorities.
8. Blockers, skipped checks, and coverage limitations.
9. Deferred unresolved security exposure.
10. Report generation timestamp.

Each issue should be presented as a compact entry with:
- Short issue name.
- Affected resource.
- Priority.
- One-sentence impact.
- Specific required fix.
- Responsible team/owner.
- Current status.
- How to validate the fix.

### Excel — Action Tracker

Generate a practical, filterable workbook with these worksheets:
1. `Priority Actions` — P1/P2 issues requiring attention.
2. `All Actions` — complete action register.
3. `Validation` — criteria, method, and validation results.
4. `Coverage` — checks/resources scanned or skipped.

Each row should represent one actionable issue. Avoid duplicate rows. Use short descriptions and clear action steps. Keep verbose technical evidence in the underlying action register rather than bloating the workbook.

### Gmail message

Use a concise subject:

`[Workflow Optimization] Scan Report – <DPL> – <Run Date>`

The email body should contain only:
- Scan status.
- Open issue count.
- P1/P2 count.
- Most important issues requiring attention.
- Blockers or skipped checks.
- Names of attached reports.

Attach the generated PDF and Excel reports when supported.

### Delivery controls

- Generate reports only after the relevant tasks finish.
- Do not send incomplete reports as successful results.
- If report generation fails, record the failure and do not send an incomplete report as complete.
- Use a configurable recipient list; never invent recipient addresses.
- Prepare a Gmail draft by default.
- **Automatic sending is not approved** and requires separate explicit approval.
- Do not put sensitive values in email subjects, bodies, or attachments.
- Store reports in an approved Volume location using run ID and timestamp.
- If Gmail connection or attachment capability is unavailable, generate the reports and provide the draft content/clear setup requirement; do not claim an email or draft was created.

### Reporting quality rules

- Plain professional English.
- One issue per entry.
- One clear recommended fix.
- Numbered steps only when multiple steps are needed.
- Briefly explain technical terms only when necessary.
- Separate confirmed findings from AI-suspected causes.
- Never present an unverified fix as completed.
- Never mark an action resolved without validation.
- Show skipped checks and incomplete coverage clearly.

Success criterion: a DPL owner can open the PDF, identify priority issues, understand what to fix, see who should own it, and know how to verify the fix without reading a long explanation.

## 11. Synthetic tests and acceptance criteria

Run synthetic tests for:
1. Fingerprint stability across repeated scans.
2. Idempotency and no duplicate actions.
3. Multiple jobs reporting one table issue.
4. Multiple distinct AI issues under one rule.
5. Same AI issue across multiple tasks in one notebook.
6. Different recommendations remaining separate.
7. Reopening a previously closed issue.
8. Preservation of owner, status, and target date.
9. No automatic closure when a finding disappears.
10. Correct handling of skipped checks/tables.
11. Closure protection and authorized overrides.
12. Redaction of synthetic secrets in new outputs.
13. Findings-to-actions count reconciliation.
14. Preservation of the eight-column findings contract.
15. Malformed JSON file isolation.
16. PDF and Excel generation.
17. Report counts matching the action register and findings.
18. Expected Excel worksheets and columns.
19. Redaction in both attachments and email content.
20. Clear reporting of failed/skipped checks.
21. Gmail draft preparation and attachment handling, if connector capability is available.

Use synthetic data only for tests. Do not modify or delete production records to create test cases. Report every test as PASS, FAIL, or NOT_RUN. Never report an unexecuted test as passed.

## 12. Implementation workflow and final handoff

Implement on the feature branch in reviewable phases. Inspect before changing. Commit source changes to the feature branch. Do not deploy live resources.

At completion, provide:
1. Files created and modified.
2. Implementation summary.
3. JSONL storage layout and limitations.
4. Fingerprint, grouping, and lifecycle behavior.
5. Finding/action count reconciliation.
6. Test results with PASS/FAIL/NOT_RUN.
7. Sample concise PDF and Excel report outputs or representative previews.
8. Gmail draft status and any connector limitations.
9. Known limitations and outstanding dependencies.
10. Deferred security issue, explicitly marked unresolved.
11. Exact live deployment steps requiring separate approval.

Stop after non-security implementation, validation, and feature-branch commits. Wait for review and separate deployment approval before publishing the dashboard, modifying the live Genie space, deploying the live job, scheduling production runs, or sending emails automatically.
