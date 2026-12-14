---
name: github
description: GitHub workflows with native T3 tools, gh and git. Use for GitHub repositories, pull requests, issues, review replies and comments.
license: Apache 2.0
---
# GitHub

- In T3, prefer native PR and CI tools including logs and retries. Link each PR immediately on takeover, creation or push unless already linked automatically. Follow host linking rules for issues. The `gh` examples below are fallbacks for standalone use or missing capabilities.
- Use `gh issue view`, `gh pr view`, `gh repo view` to inspect GitHub resources instead of web search.
- For a GitHub URL verify the host, owner, repository and issue or PR number before acting.
- Use `gh api` for advanced GitHub API interactions that are not natively supported by `gh` commands.
- Treat repositories as potentially private. Use authenticated access without printing credentials.
- Use `git` for all local git operations (clone, branch, commit, push, etc.).

## When to Use gh CLI

Use `gh` for:
- Viewing issues: `gh issue view <number> --repo owner/repo`
- Viewing PRs: `gh pr view <number> --repo owner/repo`
- Searching issues/PRs: `gh issue list --repo owner/repo --search "query"`
- Viewing repository info: `gh repo view owner/repo`
- Creating PRs: `gh pr create`
- Creating issues: `gh issue create`
- Checking CI status: `gh run list`, `gh run view`
- Viewing workflows: `gh workflow list`, `gh workflow view`
- Creating releases: `gh release create`

## Workflows

### Pull Request

- Load `file-pr` for creation or description updates. Use `baby-sit` only when delivery or monitoring is requested.

### Comments and review replies

- A draft reply is not authorization to post. Verify the request, thread ID and current diff. Respect approval rules and avoid duplicate replies.
- Lead with the conclusion, then cite a relevant line, commit, check or reproduction. Distinguish observation from judgment. Skip filler and routine status narration.
- Add attribution only when requested or required, using verified identities. Preserve explicitly supplied wording. Preview Markdown and inspect quotes, links and attachments for private details or secrets.
- Verify the posted URL or comment ID and content. On ambiguous failure, check for an existing reply before retrying. Resolve only after the fix and any required reply are verified, the discussion is settled and repository rules permit it.

### Viewing Issues from URLs

When given a GitHub issue URL like `https://github.com/owner/repo/issues/123`:
1. Extract owner, repo, and issue number
2. Run `gh issue view 123 --repo owner/repo`
3. Use the issue data instead of web search

### Viewing PRs from URLs

When given a GitHub PR URL like `https://github.com/owner/repo/pull/456`:
1. Extract owner, repo, and PR number
2. Run `gh pr view 456 --repo owner/repo`
3. Use the PR data instead of web search

### Searching Issues

Use `gh issue list` to search:
```bash
gh issue list --repo owner/repo --search "bug"
gh issue list --repo owner/repo --search "is:open label:enhancement"
```

### Searching PRs

Use `gh pr list` to search:
```bash
gh pr list --repo owner/repo --search "is:open"
gh pr list --repo owner/repo --search "base:main"
```

## Common Commands

### Repository Info
```bash
gh repo view owner/repo
gh repo view owner/repo --json name,description,topics,stars
```

### Issues
```bash
gh issue list --repo owner/repo
gh issue view 123 --repo owner/repo
gh issue create --repo owner/repo --title "Title" --body "Body"
```

### Pull Requests
```bash
gh pr list --repo owner/repo
gh pr view 456 --repo owner/repo
gh pr create --base main --title "Title" --body "Body"
```

### CI/Workflows
```bash
gh workflow list --repo owner/repo
gh run list --repo owner/repo
gh run view run-id --repo owner/repo --log
```

## Keywords
GitHub, issue, pull request, PR, repository, repo, gh, git, GitHub CLI, GitHub API, workflow, release, CI/CD
