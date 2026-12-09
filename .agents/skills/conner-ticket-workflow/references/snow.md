# SNOW tickets

Apply these rules to SNOW tickets alongside the shared Jira workflow.

## Implementation

SNOW work does not require plan mode or a plan-approval pause. Give a concise
implementation outline in the current mode, then proceed through implementation
and verification unless the user explicitly requests planning only or another
stopping point. Determine scope from the ticket; not every SNOW ticket is a
migration. For `@vanta/testing` level/runtime entrypoint migrations (including
SNOW-1320), follow `skills/workflows/migrate-to-vanta-testing/SKILL.md` (or its
installed skill path) and its references. Preserve current test classification
and behavior, verify before/after file and test inventories, and run the required
scoped checks.

## Draft pull request

Load the sibling `conner-pr-workflow` skill and complete its shared local
Greptile and Codex reviews and feedback resolution before creating a
draft PR. This applies to individual SNOW tickets and every PR in a Snowplow
batch. Then use the repository’s `commit-and-pr` skill and current PR template
with the SNOW requirements below. SNOW PRs do not require diagrams or PEX’s
template.

- Prefix the title with the actual ticket key, for example
  `[SNOW-763] Migrate ui-kit-agent-tools tests to @vanta/testing`. For a
  multi-ticket batch PR, use the parent epic key in the title and link all
  included tickets in the body.
- Add the `proj-snowplow` GitHub label to every SNOW PR, including drafts and
  non-migration work, alongside the required security-risk label. Verify both
  labels after creation.
- For batches, move claimed tickets to **In Progress** at pickup and verify
  their status again at draft creation. For individual tickets, move to
  **In Progress** at draft creation and verify the resulting status. Preserve
  later statuses.

## Migration PR size

Every Snowplow migration PR must have **fewer than 1,000 changed lines**
(additions plus deletions across the entire PR). This is a condition for AI
auto-approval and also applies to migration PRs that need human review.

Measure the committed branch against its merge base with updated `origin/main`,
for example with `git diff --find-renames --shortstat origin/main...HEAD`.
For a batch, follow the [batch grouping and two-PR cap](../../conner-snowplow-batch/SKILL.md#5-group-and-publish-the-batch).
For an individual ticket at 1,000 or more, split the work into as many independently verifiable PRs as
needed, each branching from and targeting `main` directly. Recheck the final
diff before publishing each draft. Confirm GitHub’s count and base with
`gh pr view <PR> --json additions,deletions,baseRefName`. If GitHub reports an
oversized diff, resize the draft and verify and review the resulting diffs again.

## Concise PR description preference

Keep every required repository template heading, but keep the prose short.
Prefer one or two sentences per section and omit repeated facts, boilerplate,
and detailed verification receipts. Use
[SNOW-13 PR #216963](https://github.com/VantaInc/obsidian/pull/216963) as a style
example, not as a source of results to copy.

For `@vanta/testing` entrypoint migration PRs, follow `migrate-to-vanta-testing`’s
PR reference for classification, naming changes, file/test count parity, config
changes, and edge cases. Include the scoped validation results and any reusable
migration-skill improvements discovered during the work.

Keep detailed inventories, diagnostics, reports, logs, and reproduction receipts in
the retained verification artifacts rather than expanding the PR description.
Still perform every required check. Disclose material failures, skipped required
checks, or unresolved limitations; concise presentation must not imply a pass
that was not obtained.

If the required skill or verification tool is unavailable after updating
the checkout, report the missing prerequisite rather than inventing a
replacement workflow.
