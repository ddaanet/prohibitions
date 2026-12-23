## Remaining

- Dogfood the piped-gate, worktree-discarding-git and plugin-root-edit hooks (trigger: now, `dist/plugin` matches the tree): a backgrounded `just precommit 2>&1 | tail` must deny and a foreground piped failing suite draw the PostToolUse warning; `git checkout -- .` must deny and `git checkout -- <file>` ask; an Edit under a loaded `--plugin-dir` root in auto mode must deny naming the root.

- Run `just precommit` on a Mac (trigger: a Mac to run on): BSD awk has never been exercised by the piped-gate hooks, nor the plugin-root-edit hook on macOS.

- Loosen or restructure the piped-gate 120 KB timing bound (trigger: its first flake on a loaded box).
