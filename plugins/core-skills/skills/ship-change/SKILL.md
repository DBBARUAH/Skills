---
name: ship-change
description: Conventions for finishing a change - self-review, checks, commit message, and PR description. Use when the user says to commit, push, open a PR, or "ship it", or when wrapping up a coding task.
---

# Ship a Change

## Before committing
1. Review the full diff (`git diff`) for leftover debug code, secrets, `.env` files, and unrelated edits.
2. Run the project's typecheck, lint, and tests. If any fail, fix or clearly report them — never claim green when it isn't.
3. Keep the change focused; split unrelated work into separate commits.

## Commit message
- Imperative subject, ≤ 72 chars: `Add photographer availability calendar`
- Body: *why* the change was made and anything non-obvious, wrapped at ~72 chars.

## Pull request
- If a PR template exists, follow its headings.
- Otherwise use: **Summary** (what & why), **Changes** (bullets), **Testing** (what was run, results), **Screenshots** for UI changes, **Follow-ups** (known gaps).
- Only open a PR when the user asks for one.
