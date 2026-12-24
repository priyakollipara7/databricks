# Prompt 5 — Security and Deduplication Clarifications

## Purpose

Use this prompt to update the approved implementation plan for the Databricks Workflow Optimization Framework POC. This is a clarification and planning document. **Do not begin implementation, create tables, modify records, rotate credentials, or deploy resources solely because this prompt is provided.** Wait for the explicit approvals described below.

Preserve all existing working components, historical data, and the original eight-column findings contract.

## 1. Security exposure: expand the remediation inventory

The latest audit evidence reports:

- 7 rows in `wfo_findings` containing credential-related exposure.
- 6 rows in `wfo_code_reviews` containing credential-related exposure.
- 7 rows in `code_review.json` containing credential-related exposure.
- The deployed dashboard and Genie space also read affected tables.

Treat these as an initial inventory, not proof that all copies have been found. Identify all affected records, files, historical copies, derived outputs, and downstream surfaces without printing or reproducing secret values.

Before any cleanup, provide:
1. The affected locations and record identifiers, with sensitive values redacted.
2. The proposed redaction/purge scope, including any historical or derived copies.
3. The credential rotation dependency and the authorized security/platform owner.
4. A verification plan that checks all relevant evidence and outputs for remaining secret patterns.

Do not delete, overwrite, purge, or alter records or historical data, and do not rotate credentials, until the required security approval is explicitly provided. Do not treat a code change alone as confirmation that exposed credentials have been contained.

## 2. Source-specific action fingerprints

Implement distinct, deterministic fingerprint strategies for the three finding sources:

### Measured job/task findings
Use workspace + normalized job name + task key + rule ID.

### Table findings
Use workspace + fully qualified table name + rule ID. Do not include the reporting job in the identity, because the same table issue can be reported by multiple jobs.

### AI code findings
Use workspace + notebook/task identity + rule ID + an additional normalized issue discriminator. The discriminator must distinguish genuinely different AI findings under the same rule and must be stable across repeated scans when the underlying issue is unchanged.

Document normalization rules and collision handling. Do not merge unrelated issues merely to reduce action counts.

## 3. Reconcile latest-run counts

Use the following latest-run evidence as reconciliation inputs:

- 46 measured job/task finding rows, reported as unique on workspace + job + task + rule.
- 113 table finding rows, representing 99 distinct table + rule pairs.
- 368 AI code finding rows, representing 282 distinct job + task + rule combinations before applying the additional AI issue discriminator.

Explain the difference between raw finding rows, distinct fingerprint groups, and created actions. Report counts by source and explain any exclusions, grouping, or non-actionable findings. Do not force action totals to equal raw finding totals.

## 4. Preserve existing contracts and history

- Keep the existing eight-column `wfo_findings` schema unchanged:
  `workspace_id, job_name, task_key, rule_id, severity, cost_usd, evidence, recommendation`.
- Do not delete, rewrite, or migrate existing history tables or findings as part of action-management implementation.
- Keep AI-sourced root causes explicitly labelled as suspected until verified.
- Keep measured findings, configuration findings, AI code-review findings, and AI failure explanations distinguishable by detection source.
- Do not automatically close an action when a finding disappears. Preserve the distinction between `NOT_DETECTED` and `NOT_EVALUATED`.

## 5. Action storage is a separate architecture approval

The proposed Delta design consists of:
- `wfo_actions` for the current action state.
- `wfo_action_events` as append-only action history.

This is a proposed change from the original JSONL-only POC design. Do not create these tables, migrate existing data, or change the existing storage architecture until the user explicitly approves this decision. If approval is not provided, retain the approved storage design and clearly document its limitations.

## 6. Grouping and ownership

- Group AI findings only when they share the same underlying normalized issue and remediation path.
- Keep distinct issues separate when they need different fixes, owners, or validation.
- Use role-based team names such as DPL owner team, platform team, table owner, and security team.
- Do not invent individual owners. Leave individual assignment configurable.
- Require an authorized approver for closure overrides and false-positive decisions.

## 7. Filters and terminology

Keep DPL and workflow/job as separate dimensions:
- DPL filter: the DPL bundle or deployment grouping.
- Workflow/job filter: the individual Databricks job.

Do not use “workflow” ambiguously to mean both.

## 8. Implementation and deployment safeguards

- Work on a feature branch.
- Preserve existing production resources and historical data.
- Do not overwrite or publish changes to the live dashboard or Genie space without explicit deployment approval.
- Do not run stale dashboard or Genie deployment notebooks as a shortcut.
- Run synthetic tests first, including fingerprint stability, deduplication, table findings reported by multiple jobs, multiple AI findings under one rule, action reopening, state preservation, no auto-close, coverage tracking, and secret redaction.
- Report test results and any remaining limitations before deployment.
- Do not claim a security issue is resolved until the approved remediation and verification are complete.

## 9. Required revised-plan response

Before implementation, return:
1. The revised architecture and source-specific fingerprint specification.
2. A count reconciliation using the latest-run evidence above.
3. The complete security exposure inventory and proposed remediation scope, with values redacted.
4. The storage decision still requiring approval, if not yet approved.
5. The remaining approvals and dependencies.
6. The exact files, notebooks, tables, job configuration, dashboard, and Genie resources proposed for change.
7. The synthetic test plan and acceptance criteria.

Stop after presenting the revised plan. Do not start implementation until the user explicitly approves the applicable changes and deployment scope.
