# gowic-stash-scan design notes

These design notes explain why gowic-stash-scan keeps its stash scan report sorted, small and free of runtime dependencies.

Scope: stash scan for Git repositories, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Commit dates and author dates differ after a rebase, so the parser treats that case explicitly.
