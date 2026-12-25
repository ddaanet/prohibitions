## Remaining

- Run `just precommit` on a Mac (trigger: a Mac to run on): BSD awk has never been exercised by the hooks that run awk (worktree-discarding git, git add all, branch/worktree ask, volatile memory state), and the plugin-root-edit hook has never run on macOS.

- Loosen or restructure the timing bounds (100 KB and 120 KB) in `tests/deny-worktree-discarding-git-test.sh` (trigger: its first flake on a loaded box).

- Release the piped-gate warning fixes, lowercase and signal-killed `just` lines and pytest errors-only runs (trigger: now).
