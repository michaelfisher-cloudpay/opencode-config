---
name: cloudpay-jira-migration-closeout
description: "Find CloudPay's repo-specific Jira Migrate and Validate issues, post separate cutover evidence, and resolve and verify both issues without duplicating comments on retries."
---

# CloudPay Jira Migration and Validation Closeout

Use for step 12 of [cloudpay-terraform-cutover](../cloudpay-terraform-cutover/SKILL.md) or to close out a verified completed cutover on request. Start read-only. Confirm the repo and authorization to comment and transition before writing. If evidence is incomplete or a cutover is still owned by someone else, report the gap rather than taking over or marking it resolved.

## Find the two live issues

Before each migration or closeout, confirm the current default branch of [cloudpay-dev-team/bitbucket-to-github-migration](https://github.com/cloudpay-dev-team/bitbucket-to-github-migration) and reread [jira-ticket-sync/jira-state.json](https://github.com/cloudpay-dev-team/bitbucket-to-github-migration/blob/main/jira-ticket-sync/jira-state.json), the [ticket-sync README](https://github.com/cloudpay-dev-team/bitbucket-to-github-migration/blob/main/jira-ticket-sync/README.md), and the [runbook's closeout section](https://github.com/cloudpay-dev-team/bitbucket-to-github-migration/blob/main/docs/terraform-repo-cutover-runbook.md#close-out). Links follow `main`, the default at verification; use the corresponding paths on the live default if it changes.

- Look up `cloudpay-ondemand/<bitbucket-slug>` and extract `migrate.key` and `validate.key`. The hashes describe the last sync, not live ticket status. Do not use the GitHub destination slug for the lookup.
- Open both issues in live Jira. Confirm distinct keys, expected project/parent and repo identity, `Migrate <repo> to Github` and `Validate Github pipeline for <repo>`, current statuses, prior comments and available actions. If the mapping is missing, stale or ambiguous, corroborate with live search and the owner before writing. Do not run `sync_tickets.py` for closeout: it provisions tickets and can overwrite their text.

## Post separate evidence

Use links and SHAs/IDs so someone else can verify each result. Summarize actual outcomes and flag intentionally deferred or inapplicable follow-ups. Do not paste credentials or full sensitive plan logs.

| Ticket | Evidence to record |
| --- | --- |
| **Migrate** | Bitbucket and canonical GitHub URLs and repo ID; Bitbucket baseline plan/commit; import and cutover run URLs; parity outcome and any approved LFS exception; lock dry-run and live run, README redirect, Pipelines off and push restriction; duplicate comparison and archival authorization/outcome if applicable. |
| **Validate** | Bitbucket OIDC trust PR and merge/apply evidence; GitHub plan-only and Apply-enable PRs and current-head plan runs; plan-only and final default-branch `No changes.` runs and final `Next: done`; environment, required reviewer team and checked deployment restrictions; stale-reference cleanup PR/plan and its Apply disposition. Call out that a skipped Apply did not exercise the reviewer gate. |

Read existing comments on each issue before posting. Reuse an adequate evidence comment; if there is new evidence, add only the missing information or update your own comment when appropriate. If a write times out, reread comments to confirm whether it landed before retrying. Verify both comments are present before resolving.

## Transition and verify

Expected **status** path: **Open → Awaiting Technical Review → Scheduled → To Do → In Progress → Resolved**. Start from the live status of each issue. Transition action labels can differ from destination status names: the runbook lists `Ready for Technical Review`, `Schedule`, `To Do`, `Start Progress`, and `Resolve` from Open. Inspect live available transitions and their destinations at each step; use the appropriate action and supply only verified required fields. Stop for missing actions, approval or required values instead of guessing or forcing a state.

After each transition, reread the issue and confirm the new status. On retry, resume from the live status; leave an already resolved issue resolved. Verify both issue keys, evidence comment links and final `Resolved` statuses from live Jira, report any incomplete issue separately, and share the canonical GitHub URL, plan location and deployment reviewers with the owner.
