# Databricks Workflow Optimization Framework — Approved Implementation and Validation Prompt

## Purpose

You are acting as a senior Databricks implementation engineer. The existing Databricks Workflow Optimization Framework (POC v1) has already been inspected. A separate remediation plan and standard action-management requirements have been prepared.

Your task is to implement the **approved remediation plan** against the existing framework, preserve working functionality, and validate every change.

This is an implementation prompt, not a request to rebuild the framework or repeat the full audit.

## 1. Required inputs and approval gate

Before changing anything:

1. Locate and read the latest approved baseline/inspection report, technical audit, remediation plan, and the standard remediation action-management requirement.
2. Inspect the current repository branch, latest commit, bundle configuration, notebooks, job definition, dashboard source, Genie configuration, output paths and relevant dependencies.
3. Identify which remediation phases and exact changes have been explicitly approved by the user.
4. If there is no clear approval for implementation, stop after producing a concise execution checklist and ask for approval. Do not infer approval from the existence of this prompt.
5. If the approved plan conflicts with the live workspace or repository, stop the affected change and explain the discrepancy before proceeding.

Do not assume that a prior successful job run proves every task or analytical output is correct.

## 2. Non-negotiable safety and change controls

- Work only in the approved feature branch. Never commit directly to the default branch unless explicitly authorized.
- Preserve the existing working implementation and history.
- Make small, reviewable changes, preferably one phase or component at a time.
- Before editing a file, inspect its current contents and dependencies.
- Do not overwrite or redeploy the live dashboard or Genie space using outdated deployment notebooks.
- Do not delete existing Delta history tables, JSONL files, dashboards, Genie spaces, jobs or other resources unless separately and explicitly approved.
- Do not change production jobs, schedules, clusters, tables, permissions or live resources without explicit approval for that exact action.
- Do not expose passwords, tokens, secret values, connection strings or sensitive configuration values in code, logs, notebook output, findings, action records, dashboard content, Genie responses or reports.
- Do not rotate credentials yourself. Identify the credential owner and provide the required rotation/removal steps. Credential rotation must be performed by the authorized owner or security team.
- Do not claim a change is complete, tested, published or deployed unless the relevant operation actually succeeded and evidence is available.
- If a required tool, permission or environment is unavailable, stop that operation, report the limitation, and provide the exact proposed change or manual steps.
- Keep implementation, validation and deployment as separate stages.

## 3. Implementation order

Follow the approved plan's dependency order. Unless the approved plan explicitly specifies otherwise, use this sequence.

### Phase 1 — Security remediation

- Locate all affected code-review evidence and downstream artifacts.
- Add redaction before evidence is sent to AI or persisted.
- Ensure secret-like Spark configuration values are not copied into findings or action records.
- Replace plaintext credentials in code/configuration with approved secret references where authorized.
- Identify historical outputs that may contain exposed values.
- Do not purge or rewrite historical data without approval.
- Request credential rotation from the credential owner/security team and record the status without recording the secret itself.

Validate using safe synthetic secret markers. Confirm they do not appear in AI input, notebook output, JSONL, history data, dashboard or Genie-accessible content.

### Phase 2 — Core scanner corrections

Implement only the approved corrections to Notebook 01, including where applicable:

- Fault-tolerant extra JSON ingestion.
- Explicit reporting of missing, corrupt and unreadable input files.
- Correct task-to-cluster attribution for multi-cluster tasks.
- Safe treatment of shared-cluster metrics.
- Avoidance of unnecessary repeated timeline joins.
- Evidence-based wording for spot churn and other heuristic rules.
- Review of parallel task cost allocation, retries and failed runs.
- Consistent issue-count definitions and aggregation grain.

Preserve the original eight-column findings contract:

`workspace_id, job_name, task_key, rule_id, severity, cost_usd, evidence, recommendation`

Do not silently change rule IDs, severity semantics or output field meanings. Document any approved changes.

### Phase 3 — Supporting notebooks

**Notebook 04 — Table health**
- Preserve existing checks.
- Distinguish healthy, skipped, inaccessible and unsupported tables.
- Document history-window limitations.
- Do not classify an uninspected table as healthy.

**Notebook 05 — Skew and shuffle**
- Configure event-log delivery only where approved and supported.
- Use an explicit job parameter for `event_log_root`.
- Do not invent or assume event-log locations.
- Correct stage/task mapping and stage-attempt handling.
- Deduplicate repeated events.
- Distinguish stage-level spill from task-level evidence.
- Treat shuffle imbalance as an indicator unless evidence establishes data skew.

If real event logs are unavailable, report the analysis as unvalidated rather than fabricating test results.

**Notebook 06 — AI code review**
- Preserve the existing AI review workflow and model configuration unless changes are approved.
- Exclude irrelevant Markdown content where appropriate.
- Redact secrets before model invocation and persistence.
- Keep AI suggestions separate from deterministic measured findings.
- Report coverage, inaccessible notebooks and review limits.

**Notebook 07 — Job configuration**
Implement approved checks for paused jobs, schedules, timeouts, retries, event-log delivery, compute availability and spot configuration. Preserve existing AQE and shuffle checks. Use authoritative API/configuration fields and report unsupported or unavailable values as unverified.

### Phase 4 — Standard remediation action management

Implement the approved standard action-management requirement.

- Keep findings and action records separate.
- Preserve the original eight-column findings contract.
- Use a separate JSONL action register, such as `workflow_actions.jsonl`, if JSONL remains the approved storage design.
- Include stable action IDs and references to originating findings.
- Include resource type/name, rule, severity/priority, evidence, impact, probable root cause and confidence, recommended action, ordered steps, team/owner, approval requirement, status, dates, validation criteria/result and related run/ticket references.
- Preserve owner, status and progress across scans.
- Do not create duplicate actions for the same unresolved issue.
- Reopen or create a new action only under documented rules when a closed issue reappears or a distinct issue is detected.
- Require validation before closure.
- Support statuses: DETECTED, NEEDS_INVESTIGATION, READY_FOR_ACTION, IN_PROGRESS, IMPLEMENTED, VALIDATION_PENDING, CLOSED, DEFERRED, REJECTED, FALSE_POSITIVE and UNABLE_TO_VALIDATE.
- Never automatically execute remediation against jobs, clusters, tables or code. The action register tracks human-reviewed work.

If JSONL cannot safely support concurrent updates or reliable history, document the limitation and request approval before introducing an alternative storage system.

### Phase 5 — Dashboard

- Use the authoritative bundle dashboard source.
- Implement the four intended pages: Where to start, Fix list, Job drill-down and Table health.
- Add action-management details to the Fix list experience.
- Correct KPI aggregation and define the grain for all issue/action counts.
- Add filters for DPL/workspace, workflow/job, table, severity, priority, owner and status where supported by the data.
- Clearly label estimated cost and its limitations.
- Keep action counts consistent with the action register.
- Do not publish until the user approves deployment and the changed dashboard has passed validation.

### Phase 6 — Genie

- Update the approved Genie configuration and data sources, not the stale deployment notebook by default.
- Explain the distinction between measured findings, indicators, AI suggestions and confirmed root causes.
- Make action status, owner, priority and validation state available from the approved action register.
- Support questions about unresolved actions, high-priority issues, table maintenance, workflow/job/task findings, overdue actions, validation-pending actions and reappearing issues.
- Prevent sensitive evidence and secrets from being exposed.
- Test representative questions against source records.
- Do not publish or replace the live Genie space until explicitly approved.

### Phase 7 — End-to-end validation and deployment readiness

Validate the complete approved flow:

1. Correct workspace/DPL scope and 30-day lookback.
2. Core scanner execution.
3. Supporting notebook execution or explicit skip reason.
4. JSONL outputs and findings schema.
5. Findings union and deduplication.
6. Action creation, stable IDs and status preservation.
7. Dashboard totals and filters.
8. Genie answers against source data.
9. Secret redaction.
10. Cost and issue-count traceability.

Compare estimated costs with billing usage where available, clearly explaining differences. Validate skew using real event logs if available. Do not enable recurring scheduling until security, correctness and end-to-end validation are complete and scheduling is explicitly approved.

## 4. Test requirements

For each code or configuration change:

- Add or update focused tests where the environment supports them.
- Use synthetic test data for corrupt JSON, missing fields, repeated findings, duplicate action detection, secret redaction and status preservation.
- Validate expected schemas and data types.
- Test null and missing-field behavior.
- Test multiple tasks, overlapping task windows and multiple cluster associations where relevant.
- Record the exact command/notebook/job used, actual result, timestamp and relevant run/commit identifier.
- Do not run expensive, destructive or production-impacting tests without approval.
- If a test cannot be run, state why and mark it unverified.

## 5. Git and review requirements

- Use the approved feature branch.
- Keep commits focused and descriptive.
- Do not commit secrets, tokens, credentials, raw sensitive findings, private workspace exports or proprietary data unless explicitly authorized by the data owner.
- Review the diff for accidental secrets and unrelated changes before committing.
- Provide changed file paths, commit SHAs and a concise summary.
- Do not merge into the default branch without explicit approval.

## 6. Required progress report after each phase

For each phase, report:

1. **Scope:** What was approved and attempted.
2. **Changes:** Exact files/resources changed and why.
3. **Preserved behavior:** Existing functionality intentionally left unchanged.
4. **Tests:** Tests actually executed and their results.
5. **Evidence:** Commit SHA, run ID, object ID or output path where available.
6. **Blockers:** Missing permissions, unavailable data, security-owner actions or unresolved design decisions.
7. **Next step:** The next approval or action required.

Use these labels accurately: NOT STARTED, IN PROGRESS, IMPLEMENTED, TESTED, DEPLOYED, BLOCKED and UNVERIFIED.

## 7. Final deliverables

At completion, provide:

- Updated requirement-to-implementation mapping.
- Change summary by notebook, configuration, dashboard and Genie.
- Standard action-record schema and sample synthetic JSONL records.
- Action deduplication and status-preservation behavior.
- Test results and remaining unverified items.
- Security remediation status without displaying secret values.
- Dashboard and Genie validation evidence.
- Deployment instructions and rollback plan.
- Remaining blockers and human approval items.
- Final POC readiness assessment.

## Final instruction

Implement only the explicitly approved plan. Work incrementally, preserve existing functionality, validate each phase, and stop at approval gates. Never silently skip a requirement, invent a successful test, or deploy a live resource without authorization.
