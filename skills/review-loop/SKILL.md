---
name: review-loop
description: Run an explicitly requested independent review loop on a change, optionally with a named model. Verify findings and recheck fixes within a fixed budget. Also used by /ship review.
---

# Independent review loop

Use one independent reviewer per round. A normal request to review a diff does not start this loop. For review-only requests, report findings without editing. Otherwise the parent may make focused fixes within the authorized scope. No publishing or merging.

## Freeze the review scope

Record the goal, exclusions, checkout, base SHA, current head, pending changes (including relevant untracked files), exact diff scope and checks already run. Include pre-existing failures. Review the full proposed change, not just the last commit. Do not edit reviewed files while the reviewer is working.

## Select a reviewer

- In T3, resolve available models through `orchestrator_capabilities` once per thread, following host rules. Use a fresh `delegate_task` for each review and recheck. Follow its returned next step and wait for completion events, never poll.
- In standalone OpenCode, use a fresh built-in `general` subagent with a read-only brief. Discover available models before selecting a requested model. Prefer a different model when supported and authorized; otherwise use an independent session and disclose shared model identity.
- Honor a named model or provider exactly. If unavailable, or delegation is prohibited, report the blocker. Never silently substitute, self-certify or treat a timeout as approval.

## Brief for each fresh reviewer

Supply the recorded scope and evidence directly; the child may have no history. Include this instruction:

> Review only. Do not edit, commit, push, post, watch, delegate or run mutating commands. Inspect the scoped diff, surrounding callers and relevant new files. Check the requested behavior, regressions and needless complexity. For each finding give a stable ID, severity, file:line, a concrete failure scenario and the smallest fix. Request a test only for a realistic regression existing checks miss. Return APPROVE or CHANGES and identify any gaps.

## Resolve and recheck

1. Classify findings: **blocker** (goal fails or serious risk), **should** (credible in-scope regression), **nit** (optional). Verify each against code or a reproduction. Keep a short ledger of IDs, disposition, evidence and changed paths. Reject unsupported claims with reasons.
2. Fix confirmed problems minimally when authorized. Rerun affected checks and demonstrate the corrected behavior. Don't expand scope to satisfy preferences. Use `question` for unresolved product decisions.
3. Recheck fixes and affected callers with a fresh reviewer and the ledger. Invalidate approval if behavior, scope or relevant base changes. Stop for no progress, unavailable review or an unresolved blocker that needs input.
4. Default to **three rounds total**, up to **five total** only for security, permissions, authentication or data-loss risks. Count attempts across resumes and pushes. Honor a smaller user limit. Do not run extra rounds for nits.

Report **Approved**, **Changes needed**, **Blocked** or **Budget exhausted**, with reviewer, rounds, reviewed revision/diff, fixes, checks and open items. Approval requires an explicit approving verdict covering the current change and no unresolved material findings. Return control to the caller.
