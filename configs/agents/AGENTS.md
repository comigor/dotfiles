# User-level agent instructions

## Working style

- If I ask for an explanation or prefix a message with `[QUESTION]`, answer without making changes.
- If you're stuck, revisit your assumptions and ask a specific question instead of trying fixes blindly.
- If you say you'll take an action, do it in the same turn. Otherwise, state what's blocking you.
- Follow the host's delegation policy. When delegation is allowed, parallelize independent read-only work and run implementation workers sequentially.

## Git and files

- Never commit or push on `main` or `master`. Use concise, imperative commit messages. No emoji in code or commits.
- Use the checkout the host provides, including managed worktrees. Ask before creating another worktree.
- Preserve unrelated changes, including staged and untracked files. Ask before stashing or running Git commands that could discard work.
- Use file-editing tools instead of `echo`, `cat` or `sed` to modify existing files.
- Scope commands to the project or explicitly referenced projects, never the filesystem root.

## Code

- Prefer the simplest solution. Fix lint errors at the source instead of suppressing them.
- Default to no comments, even on exported Go symbols. Use at most one line to explain a non-obvious constraint. Skip restatements of code, conventions and session history.
- Validate inputs at the boundary and fail loudly there. Trust those guarantees downstream. If one breaks, fix the boundary rather than adding a fallback.
- In Go, use `replace` in `go.mod` for local dependencies instead of `go.work`. Prefer `samber/lo` for transforms (`Map`, `FilterMap`, `MapErr`) and counts (`Count`, `CountBy`).
- Verify changes with the relevant diagnostics, build and tests before claiming they work.

## Tool use

- If a Decade service denies access or reports an expired token, run `cosmo good-morning` and retry the failed request once. If access is still denied, report the error.
- In Delta, use the embedded `browser` tool for browser interactions instead of launching Chrome. If the tool is unavailable, ask before launching an external browser.
