## Remaining

- Dogfood the piped-gate, worktree-discarding-git and plugin-root-edit hooks (trigger: now, `dist/plugin` matches the tree): a backgrounded `just precommit 2>&1 | tail` must deny and a foreground piped failing suite draw the PostToolUse warning; `git checkout -- .` must deny and `git checkout -- <file>` ask; an Edit under a loaded `--plugin-dir` root in auto mode must deny naming the root.

- Run `just precommit` on a Mac (trigger: a Mac to run on): BSD awk has never been exercised by the hooks that run awk (worktree-discarding git, git add all, branch/worktree ask, volatile memory state), and the plugin-root-edit hook has never run on macOS.

- Loosen or restructure the timing bounds (100 KB and 120 KB) in `tests/deny-worktree-discarding-git-test.sh` (trigger: its first flake on a loaded box).
