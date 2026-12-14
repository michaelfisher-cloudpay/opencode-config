---
name: cloudpay-jira-migration-closeout
description: "Find CloudPay's repo-specific Jira Migrate and Validate issues, post separate cutover evidence, and resolve and verify both issues without duplicating comments on retries."
---

# CloudPay Jira Migration and Validation Closeout

Use for step 12 of [cloudpay-terraform-cutover](../cloudpay-terraform-cutover/SKILL.md) or to close out a verified completed cutover on request. Start read-only. Confirm the repo and authorization to comment and transition before writing. If evidence is incomplete or a cutover is still owned by someone else, report the gap rather than taking over or marking it resolved.

## Find the two live issues

Load `cloudpay-repo-migration` and follow its live-source check. At the verified upstream SHA, reread `jira-ticket-sync/jira-state.json`, `jira-ticket-sync/README.md`, and the closeout section of `docs/terraform-repo-cutover-runbook.md`. Verify that the upstream completion gates are met before posting evidence or resolving tickets.

- Look up `cloudpay-ondemand/<bitbucket-slug>` and extract `migrate.key` and `validate.key`. The hashes describe the last sync, not live ticket status. Do not use the GitHub destination slug for the lookup.
- Open both issues in live Jira. Confirm distinct keys, expected project/parent and repo identity, `Migrate <repo> to Github` and `Validate Github pipeline for <repo>`, current statuses, prior comments and available actions. If the mapping is missing, stale or ambiguous, corroborate with live search and the owner before writing. Do not run `sync_tickets.py` for closeout: it provisions tickets and can overwrite their text.

## Post separate evidence

Use links and SHAs/IDs so someone else can verify each result. Summarize actual outcomes and flag intentionally deferred or inapplicable follow-ups. Do not paste credentials or full sensitive plan logs.

| Ticket | Evidence to record |
| --- | --- |
| **Migrate** | Bitbucket and canonical GitHub URLs and repo ID; current source default-branch baseline plan/commit, including any source-side drift repair; import and cutover run URLs; ancestry and strict parity evidence, including diagnostic refs or any approved LFS exception; lock dry-run and live run, README redirect, Pipelines off and push restriction; duplicate comparison and archival authorization/outcome if applicable. |
| **Validate** | Bitbucket OIDC trust PR and merge/apply evidence; GitHub plan-only and Apply-enable PRs and current-head plans; module redirect, pin and CI evidence when applicable; legacy pipeline cleanup PR or verified no-op if required; plan-only and final default-branch `No changes.` runs and final completion result; each Apply environment, required reviewers and deployment restrictions. Call out that skipped Apply did not exercise the reviewer gate. |

Record post-cutover follow-ups separately: link the stale-reference PR and plan and record its actual Apply disposition (including deferred or not run). Link any existing issue that tracks an unrelated pre-existing finding and record the owner's disposition. Reuse existing work; do not create or resolve optional issues as part of the two-ticket closeout without a separate request. A deferred tag Apply or unrelated finding does not stand in for, or automatically block, verified cutover evidence. An in-flight plan-only PR is not evidence of lock, Apply enablement or completion.

Read existing comments on each issue before posting. Reuse an adequate evidence comment; if there is new evidence, add only the missing information or update your own comment when appropriate. If a write times out, reread comments to confirm whether it landed before retrying. Verify both comments are present before resolving.

## Transition and verify

Expected **status** path: **Open → Awaiting Technical Review → Scheduled → To Do → In Progress → Resolved**. Start from the live status of each issue. Transition action labels can differ from destination status names: the runbook lists `Ready for Technical Review`, `Schedule`, `To Do`, `Start Progress`, and `Resolve` from Open. Inspect live available transitions and their destinations at each step; use the appropriate action and supply only verified required fields. Stop for missing actions, approval or required values instead of guessing or forcing a state.

After each transition, reread the issue and confirm the new status. On retry, resume from the live status; leave an already resolved issue resolved. Verify both issue keys, evidence comment links and final `Resolved` statuses from live Jira, report any incomplete issue separately, and share the canonical GitHub URL, plan location and deployment reviewers with the owner.
