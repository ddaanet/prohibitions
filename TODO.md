## Remaining

- Run `just precommit` on a Mac (trigger: a Mac to run on): BSD awk has never been exercised by the hooks that run awk (worktree-discarding git, git add all, branch/worktree ask, volatile memory state), and the plugin-root-edit hook has never run on macOS.

- Loosen or restructure the timing bounds (100 KB and 120 KB) in `tests/deny-worktree-discarding-git-test.sh` (trigger: its first flake on a loaded box).

- Warn on a signal-killed `just` recipe behind a pipe (trigger: now): just 1.59.0 prints ``error: recipe `test` was terminated on line 2 by signal 9``, which `failure_re` in `scripts/warn-piped-gate-failure.sh` does not match.

- Warn on a pytest run that fails with errors only (trigger: now): a summary such as `1 error in 0.12s` or an `ERROR tests/…` line does not match `failure_re` in `scripts/warn-piped-gate-failure.sh`, which counts `failed` and `failures`. Found by review; not reproduced with pytest.
