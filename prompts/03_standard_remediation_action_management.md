# Additional Requirement — Standard Remediation Action Management

## Objective

Extend the existing Databricks Workflow Optimization Framework so that every actionable finding has a standardized remediation record.

The framework must not only identify problems. It must explain what action is required, why it is required, who should address it, how it should be validated, and whether the issue has been resolved.

## 1. Standard action record

Create a consistent action record with these fields:

1. `action_id` — unique and stable action identifier.
2. `finding_id` — reference to the original finding.
3. `workspace_id`.
4. `resource_type` — workflow, job, task, cluster, table, code or configuration.
5. `resource_name`.
6. `task_key` — nullable.
7. `table_name` — nullable.
8. `rule_id`.
9. `issue_title`.
10. `issue_description`.
11. `severity`.
12. `priority`.
13. `evidence`.
14. `business_or_technical_impact`.
15. `probable_root_cause`.
16. `root_cause_confidence`.
17. `recommended_action`.
18. `action_steps` — ordered steps required to resolve the issue.
19. `required_team`.
20. `assigned_owner` — nullable until assigned.
21. `approval_required`.
22. `status`.
23. `created_at`.
24. `target_date` — nullable.
25. `implemented_at` — nullable.
26. `validation_criteria`.
27. `validation_method`.
28. `validation_result`.
29. `verified_by`.
30. `closed_at`.
31. `related_job_run_id`.
32. `reference_link` — optional PR, ticket or change reference.

Keep the original eight-column findings contract unchanged. Store action records separately in JSONL.

## 2. Action generation logic

For each actionable finding:

- Generate a unique action ID.
- Link it to the original finding.
- Identify the affected workflow, job, task, cluster, table or code component.
- Explain the problem using actual evidence.
- Provide a clear, ordered remediation procedure.
- Identify likely root cause separately from confirmed root cause.
- Recommend an appropriate team.
- Provide measurable validation criteria.
- Identify whether approval is needed before implementation.
- Distinguish measured issues from AI-generated recommendations.

Do not create duplicate action records for the same unresolved finding on every scan.

When the same issue is detected again, update its evidence and last-observed information while preserving its action ID, assigned owner and progress status.

Create a new action when a previously closed issue genuinely reappears or when a distinct issue is detected.

## 3. Standard action lifecycle

Use these statuses:

- `DETECTED`
- `NEEDS_INVESTIGATION`
- `READY_FOR_ACTION`
- `IN_PROGRESS`
- `IMPLEMENTED`
- `VALIDATION_PENDING`
- `CLOSED`
- `DEFERRED`
- `REJECTED`
- `FALSE_POSITIVE`
- `UNABLE_TO_VALIDATE`

Only close an action after its validation criteria are met or an authorized reviewer approves the closure.

## 4. Resource-specific action plans

Support different action procedures for:

- Workflow reliability and failures.
- Job runtime and cost optimization.
- Task-level performance.
- Cluster sizing and utilization.
- Shuffle and data skew.
- Delta table health and maintenance.
- Notebook code optimization.
- Job configuration.
- Security and sensitive configuration exposure.

Recommendations must be relevant to the resource type and must not assume that an indicator proves a root cause.

## 5. Dashboard integration

Add a dedicated action-management view to the existing Fix list experience.

Display:

- Total detected actions.
- Open actions.
- High-priority actions.
- Actions in progress.
- Actions awaiting validation.
- Closed actions.
- Actions overdue, where a target date exists.

Allow users to filter by DPL, workflow, job, table, severity, priority, owner and status.

Provide a detailed action view with evidence, recommendations, implementation steps and validation criteria.

## 6. Genie integration

Genie should be able to answer:

- What actions are required for this workflow?
- Which jobs have unresolved high-priority issues?
- Which tables require maintenance?
- What is currently assigned to each owner?
- Which actions are overdue?
- Which implemented changes are awaiting validation?
- Which issues were resolved during the latest scan?
- Which issues have reappeared?

Genie must distinguish recommendations from completed actions and must never claim that an issue is resolved merely because a new scan did not detect it.

## 7. Action history and data persistence

Use the existing approved storage architecture.

For the JSONL POC, create a separate action register file, such as `workflow_actions.jsonl`.

Preserve action ownership, status, implementation history and validation results across scans.

Do not create additional Delta tables without approval of the architecture decision.

If JSONL persistence cannot safely support concurrent updates or reliable action history, document the limitation and propose an approved alternative.

## 8. Validation

Verify that:

- Every actionable finding can create or link to an action record.
- Repeated scans do not duplicate unresolved actions.
- Existing action statuses and owners are preserved.
- Different resource types receive relevant action steps.
- Validation is required before closure.
- Dashboard counts match the action register.
- Genie answers reflect the current action status.
- Sensitive values never enter action evidence.

## 9. Deliverables

Provide:

1. Standard action-record schema.
2. Example JSONL action records.
3. Action generation and deduplication logic.
4. Status lifecycle.
5. Dashboard integration design.
6. Genie instructions and sample questions.
7. Validation tests.
8. Documentation for assigning, updating and closing actions.

## 10. Implementation guardrails

- First inspect the current repository, deployed notebooks, dashboard, Genie space, job configuration and existing findings outputs.
- Map the current implementation against this requirement and identify what already exists, what is partial, and what is missing.
- Produce a change plan with exact files, notebooks, dashboard datasets, Genie configuration and dependencies to be updated.
- Preserve existing working functionality and the original eight-column findings contract.
- Do not overwrite or redeploy the live dashboard or Genie space using outdated deployment notebooks.
- Do not expose secrets, credentials, tokens or sensitive configuration values in findings, action records, dashboard content or Genie responses.
- Do not automatically change workflows, jobs, clusters, tables or code. Recommendations and proposed actions must remain human-reviewed.
- Do not modify the live framework until the implementation plan and storage design have been reviewed and approved.
- Clearly distinguish verified facts, inferred causes, AI recommendations and unverified assumptions.
- After approval, implement incrementally and validate each change against the acceptance criteria above.
