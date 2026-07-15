# Issue tracker: GitHub

Issues and PRDs for this repo live as GitHub issues. Use the `gh` CLI for all operations.

## Conventions

- **Create an issue**: `gh issue create --title "..." --body "..."`.
- **Read an issue**: `gh issue view <number> --comments`.
- **List issues**: `gh issue list --state open --json number,title,body,labels,comments`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`.
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`.
- **Close**: `gh issue close <number> --comment "..."`.

Infer the repo from `git remote -v`; `gh` does this automatically inside the repository.

## Pull requests as a triage surface

**PRs as a request surface: yes.**

External PRs run through the same labels and states as issues:

- Read with `gh pr view <number> --comments` and `gh pr diff <number>`.
- List open PRs and retain authors with association `CONTRIBUTOR`, `FIRST_TIME_CONTRIBUTOR`, or `NONE`.
- Exclude PRs from `OWNER`, `MEMBER`, or `COLLABORATOR`.
- Comment, label, and close with the corresponding `gh pr` commands.

GitHub shares one number space across issues and PRs. Resolve an ambiguous number with `gh pr view <number>`, then fall back to `gh issue view <number>`.

## Publishing and fetching

- When a skill says "publish to the issue tracker", create a GitHub issue.
- When a skill says "fetch the relevant ticket", run `gh issue view <number> --comments`.

## Wayfinding operations

- A map is one issue labelled `wayfinder:map`; its child issues are tickets.
- Prefer GitHub sub-issues and native issue dependencies. If unavailable, use task lists and `Blocked by: #<number>` lines.
- The first open, unblocked, unassigned child in map order is the frontier.
- Claim with `gh issue edit <number> --add-assignee @me`.
- Resolve by commenting with the answer, closing the child, and adding a context pointer to the map.
