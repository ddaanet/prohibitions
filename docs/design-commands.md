# prohibitions — Design: command-text guards

### Strip quoted and heredoc regions before matching

A commit message that *mentions* `--no-verify`, `checkout -b` or `git
add -A` in prose must not trigger the hook that refuses it. A heredoc
body (`<<'EOF' … EOF`) isn't wrapped in quote characters at all, and
this project's own commit-message convention uses heredocs for
multi-line messages — so a real commit documenting these hooks (e.g.
"Document that `--no-verify` is refused by the new hook")
false-triggered `deny-no-verify.sh` and `ask-branch-worktree-bash.sh`,
including a hard **deny** blocking a safe commit. Every script that
reads command text, except `deny-hardwrapped-gh-body.sh`, therefore
strips heredoc bodies first (`strip_heredocs`,
`scripts/lib/shell-text.sh`: the opener, its optional `-` tab-stripping
mode, and its terminator line).

What follows differs by script. `deny-no-verify.sh` and the piped-gate
detector (`scripts/lib/piped-gate.sh`) delete `'...'`/`"..."` spans and
match what is left; `deny-sandboxed-excluded-command.sh` drops quoted
text in its own scan. The three git-walking hooks —
`deny-git-add-all.sh`, `deny-worktree-discarding-git.sh` and
`ask-branch-worktree-bash.sh` — split the text quote-aware with
`shell_split` instead and walk the words, so a quoted argument stays an
argument while prose inside a `-m` message is one word that is never a
command word.

### Check every `--body-file` match, not just the first

`deny-hardwrapped-gh-body.sh` originally extracted the `--body-file`
argument with `grep -Eom1` (first match only). A compound command
chaining two `gh` body-posting calls — e.g. creating a linked issue
then a PR — only had its first file linted; a hard-wrapped second file
silently passed the gate. The extraction now walks every
`--body-file` match in the command and denies on the first violation
found among them.

### Deny, not ask, for whole-tree `git add`

Across 45 days of transcripts, 77% of `git add` segments already named
their paths and only 0.4% used `-u`, so the disciplined form is the
norm and the remedy for the other 23% is purely mechanical: name the
paths. An `ask` would therefore be pure latency — the correct answer to
the prompt is always the same — so this rule denies. `git add -u` stays
allowed: it is bounded to already-tracked files and cannot stage
something the author never told git about, which is the whole failure
mode. The deny does not *offer* it, though: `-u` stages every tracked
edit, a half-finished sibling included, so a redirect naming it would
recommend the very spill the refusal exists to stop. The redirect is to
name the paths, on `additionalContext` per "A deny splits three ways by
audience" in [design.md](design.md). `-A` with a pathspec (`git add -A src/`) is still denied and
nothing is lost by that: since git 2.0 a plain `git add <pathspec>`
already behaves as `-A` within that pathspec, so the flag is redundant
wherever it is safe.

Detection walks words rather than pattern-matching the raw string: the
command is split quote-aware by `shell_split`, `git_walk` finds `git`
as the command word and skips its global options, the subcommand must
be exactly `add` or `stage`, and then a whole-tree word is looked for
among the rest. That is what keeps `git add-something -A`, `git log --
.`, `git diff .` and `echo git add -A` passing. Because quotes are
removed the way the shell removes them, a quoted pathspec or flag is
the same word as its bare spelling — `git add '*'`, `git add "."` and
`git add "-A"` are all denied — so any spelling the rule denies bare,
it denies quoted. Deleting quoted spans, as `deny-no-verify.sh` does,
would delete the very argument this rule exists to catch, and a list
of quoted spellings to unwrap first can only trail the bare ones. A
word whose value is unknown never denies: `"$f"`, and also `-A"$x"`,
where a whole-tree token is joined to an expansion. That under-denies,
the safe direction; the value is not available before the command
runs.

### Deny bulk discards, ask per-file restores

`deny-worktree-discarding-git.sh` guards a workflow hazard, not a
converted prose rule: git can discard uncommitted edits with no record
to recover them from. The bulk forms in the
[rule table](../manual/rules.md) are denied.
`reset --merge` is among them because it reverts a staged-only change
and the transcript corpus held no use of it; a glob or `:`-magic
pathspec, because it is often narrow but never names its files, and
the redirect is to name them. A restore of named files asks instead:
it is often right, and only the edits' owner knows. A clean path is not
exempt, since a restore runs because the path is dirty.

**What the ask does**, read from the CC 2.1.292 bundle, with the
deciding code present in 2.1.284 and 2.1.290 under renamed
identifiers. A hook `ask` reaches `canUseTool` as a forced decision, so
the permission engine and the auto-mode classifier never see it; the
main session, a foreground subagent and a background subagent under an
interactive parent get the dialog. Where nobody can answer it becomes
a deny. Probed on 2.1.292 with a scratch `--settings` hook asking on
`git checkout -- f.txt` under `claude -p`: the reason came back as an
`is_error` `tool_result`, `additionalContext` arrived, and the file was
untouched. When a deny rule, an ask rule or a safety check also
applies — `dangerouslyDisableSandbox` is the common case — the call
takes the engine's floor path instead, where a classifier allow
re-surfaces as the ask and a context that avoids prompts denies. No
traced path turns an `ask` into an allow; its cost is prompt volume,
up to 436 per-file restores in the corpus. The reason is the human's
dialog text and, headless, the agent's `tool_result`, so it names the
paths and holds no imperative; the ask carries no `systemMessage`,
since the dialog is the human's channel.

**Branch or path.** `git checkout <x>` without `--` is ambiguous, and
`git_checkout_parse` (`scripts/lib/git-command.sh`) is the one rule
that decides it. A word is a path candidate when it exists under the
effective directory or has a `:`-magic or glob shape, which is what
lets `git checkout :/` deny. A candidate is a path only if it does not
resolve as a commit, because the rev wins: probed on git 2.47.3, branch
`foo` plus a dirty file `foo` switched branch carrying the edit, and
tag `t` plus file `t` detached HEAD. The test is `git rev-parse
--verify --quiet`, run only for a candidate, so `git checkout main`
spawns nothing. It is the only `git` subprocess in these hooks, kept
because the subprocess-free test, "exists on disk means path",
false-denies `git checkout docs` where branch `docs` and directory
`docs/` both exist. Force beats create: probed on git 2.47.3,
`checkout -f -b x`, `checkout -B x -f` and `switch -f -c x <start>`
each discarded a dirty edit, so they are denied; a bare `switch -f -c
x` keeps it and is denied anyway, an accepted over-deny. The parser
also tells `git checkout main` from `git checkout <file>`, which makes
"never switch unprompted" detectable; no hook asks on a plain switch,
a separate call with prompt volume to weigh.

**Effective directory.** Path tests run where the command will: the
payload `cwd`, moved by each `cd <literal>` in segment order and by
git's `-C` operands. Any other `cd`, `pushd` or `popd`, an expanded
`-C` operand, `--git-dir`/`--work-tree`, or a chdir by `env -C` or
`sudo -D` makes it unknown. Then a bare one-operand checkout counts as
a switch and a pathspec is bulk by its shape alone: the hook
under-denies rather than guesses.

**Words, not text.** The command is split quote-aware by `shell_split`
(`scripts/lib/shell-text.sh`), one POSIX awk program, so a quoted
pathspec is a word, a redirection is dropped with its target, and a
100 KB command stays fast — appends are buffered, so the split is
linear in practice. `git` must be the command word, by basename
(`/usr/bin/git` counts), reached past assignments, the shell's reserved
words and the wrappers `git_walk` lists (`sudo`, `env`, `xargs`,
`timeout <dur>` and kin, each with its own option arity), so `echo git
checkout -- .` passes, here and in `deny-git-add-all.sh`, which shares
the split and the walk. Against matching `git` anywhere in a segment,
the command-word rule gives up a `git` behind an unlisted wrapper
(`busybox`, `watch`, `chronic`, `eval`) or reserved word (`function f {
git …; }`); `echo git add -A` passing is the point of it.

**Trusted root for the commit test.** The `rev-parse` runs before the
command is approved, in a directory the command names. It runs only
when that directory is inside `CLAUDE_PROJECT_DIR` (else the payload
`cwd`), compared as physical paths. Outside it no `git` is spawned and
an existing or pathspec-shaped operand is taken as a path, so the hook
asks or denies rather than passes. On git 2.47.3 `rev-parse --verify`
was probed not to run `core.fsmonitor` or hooks from a hostile
repository's config; the root check is defence in depth against other
versions, and so is running it with `GIT_CONFIG_NOSYSTEM=1`, `-c
core.fsmonitor=false` and `-c core.hooksPath=/dev/null`, inside the
root too. Residuals: outside the root, a branch named like an existing
file asks; the root is a directory, not a repository, so a repository
nested under it, such as one cloned there, is inside.

Residuals: subshell scoping of `cd` is not modelled; `$VAR`, `~`, globs
and braces are not expanded; discards through `$( … )`, backticks,
`bash -c` and `eval` are opaque, as is anything `xargs` feeds a `git`
command; a word holding `\036` or `\037`, `shell_split`'s separators,
mis-splits. Out of scope: `-c clean.requireForce=false clean`, `git rm
-f` on a modified file, `git worktree remove --force`, and non-git
overwrites (`cp`, `sed -i`, `rm`). Any `shared-claude.md` line for this
hazard is proposed to the tier's own repo, never edited from here.
