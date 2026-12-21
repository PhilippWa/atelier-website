# Issue tracker

Issues and specs live in GitHub Issues for `PhilippWa/atelier-website`. Use the `gh` CLI. Create or modify issues only when the user explicitly requests it.

## Conventions

- Use `gh issue view <number>` to fetch a ticket and `gh issue list` to search.
- Use `gh issue create --title "..." --body-file <file>` to publish a ticket or spec. Verify the destination with `gh repo view --json nameWithOwner` before publishing.
- Use GitHub sub-issues to record parent relationships and native issue dependencies to record blockers. A ticket is unblocked when all its blockers are closed.
- Use `gh issue edit` to apply or remove labels, `gh issue comment` to comment, and `gh issue close` to close an issue.

**PRs as a request surface: no.**
