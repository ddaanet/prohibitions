# prohibitions — Design: sandbox and pipe guards

### A SessionStart check for sandbox exclusions

The prohibition is "never run sandboxed `git`, `find`, `ls`, `claude
-p` or `just release`": sandboxed, the first three see phantom dotfiles
— user-home dotfiles bind-mounted to `/dev/null` show up as untracked
character devices — and a sandboxed `claude -p` silently drops every
SessionStart hook. The harness's own `sandbox.excludedCommands` runs
those commands unsandboxed, while the auto-mode classifier still vets
them for danger, so the first half of the rule is checking that setting
is present, once, at session start, and saying what is missing. This
replaces the retired `unsandbox-git-status` plugin. The setting covers
only part of the traffic, so a `PreToolUse` deny backs it (next
section).

The exclusion is `git *`, not `git status`-shaped patterns. Mutating
git commands must run unsandboxed to succeed at all; the
dotfile-sensitive reads (`status`, `add`, `ls-files`) must run
unsandboxed to be *truthful*; and the remaining harmless git commands
pay only an unnecessary auto-classifier call. That is the price of a
prefix exclusion, and it buys coverage of every subcommand and argument
an enumerated list would miss — though not of `git -C X status`, which
the harness keeps sandboxed whatever the entry (next section).

`just release` is on the list for a different reason, and it does not
inherit the `git *` entry. A recipe body is invisible to the harness,
which matches `excludedCommands` statically against the segments of the
Bash call — so `git *` never reaches the `git push` and `gh` calls
`release.sh` makes *inside* the recipe, and the release path needs its
own top-level entry. The pattern is `just release *`, space included,
not `just *`: unsandboxing every recipe in every repo is far more than
the prohibition asks for, and the same prefix-over-enumeration argument
above covers the bump arguments (`just release minor`) for free.
Verified empirically rather than assumed, since a two-word prefix is not
obviously parseable: two recipes with identical bodies writing outside
the sandbox's write allowlist, `just probe` refused with a read-only
filesystem error and `just release` succeeded, with `$TMPDIR` expanding
empty on the unsandboxed run.

Each pattern counts in either spelling. The documented form is `cmd *`
— a trailing ` *` makes the arguments optional, so `git *` also matches
a bare `git` — and the legacy `cmd:*` is still parsed as the same prefix
(Claude Code permissions docs; bundle parser, CC 2.1.289). Accepting
both keeps a settings file written before the docs changed from warning
spuriously; a missing pattern is named in the documented form.

The exclusion reaches far less than this section originally assumed.
Since CC 2.1.277 *every* segment of a Bash call must match an entry —
before, one matching segment unsandboxed the whole call, which the
changelog calls a bug — so `git log | head` stays sandboxed. A `cd`
anywhere in the call, a redirection to a file, a subshell or command
substitution, a non-allowlisted `VAR=` prefix, and (#95455, open)
git's value-taking global options `-C`, `-c`, `--git-dir`,
`--work-tree` all keep the call sandboxed too. Observed on 2.1.289:
`ls -la <path>` ran unsandboxed, while `ls -la <dir> | head`, `cd <dir>
&& ls -la .bashrc` and `git -C <dir> status` ran sandboxed and showed
phantom dotfiles. The setting is necessary but no longer sufficient.

Silence is the pass signal, so the failure paths are loud: an
unparseable `settings.json` warns instead of passing, because a check
that could not run must not look like one that ran clean. The warning
reaches both channels — `additionalContext` tells the agent to pass
`dangerouslyDisableSandbox` until the setting is fixed, `systemMessage`
tells the human who owns the file, naming only the patterns actually
missing. Residual: only the user-level `~/.claude/settings.json` is
read; project or managed settings that set the same key are not
consulted.

### Deny any sandboxed excluded command

`deny-sandboxed-excluded-command.sh` denies a `Bash` call that leaves
`dangerouslyDisableSandbox` unset when *any* of its subcommands matches
an entry of `sandbox.excludedCommands`. The entries name the commands
that misbehave sandboxed, and they misbehave wherever they sit in the
call: `git commit | tail` still cannot write, `git status | sort` and
`ls | head` still list phantom dotfiles. The harness excludes a call only
when every subcommand matches and none of its refused shapes is present,
so such calls run sandboxed with nothing to say so. Re-issued with the
flag, the whole call leaves the sandbox and goes through the full
permission checks, which is the correct outcome; the hook makes the
failure early and explicit instead of silent.

A call the harness already excludes passes — a bare `git status`, `ls a
&& ls b`, `git log | ls`. My human partner asked for this: denying them
cost a refused call and a re-issue on the commonest commands. The hook
cannot read the harness's decision: in the 2.1.289 bundle the PreToolUse
payload's `dangerouslyDisableSandbox` is only the model's flag, and the
exclusion is computed after the hook runs. So it recomputes the decision,
leaning the other way from the harness: the call passes only when every
non-empty subcommand matches an entry *and* none of these shapes is
present.

- unquoted `<` or `>`, including `2>&1` and a heredoc's `<<` — `2>&1` was
  observed sandboxed although the docs exempt fd duplication;
- a `$` outside single quotes — unquoted `$HOME` observed sandboxed,
  double-quoted untested;
- unquoted glob characters `*`, `?`, `[` (a glob observed sandboxed), and
  tilde or brace expansion by analogy, untested;
- `(`, `)`, or a lone `&` (`&&` is fine);
- a backslash-newline continuation;
- any leading `VAR=` assignment — `LANG=C` was observed excluded, but the
  harness strips only a short allowlist of variables, so every assignment
  denies;
- a skipped keyword or brace (`{ } ! if then elif else fi do done while
  until`);
- a command word of `cd`, `pushd`, `popd`, `sudo`, `eval` or `xargs`;
- for git, any option between `git` and its subcommand (`-C`, `-c`,
  `--git-dir`, `--no-pager`, …), or a `clone`, `init`, `worktree` or
  `bundle` subcommand.

Observed unsandboxed, and pinned as passes in the suite: `&&`, `|` and
`;` chains, a quoted argument, a `\.` escape, a trailing `# comment`
after a double space, and bare `git status --porcelain`. The asymmetry is
the point. A shape wrongly refused costs one re-issued call; a shape
wrongly let through runs silently sandboxed — the failure this hook
exists to stop. So anything not observed or documented as excluded counts
as refused, `git --no-pager` included although the bundle exempts boolean
flags, and the list can only shrink on evidence. Tracking an
undocumented, version-specific matcher is the cost; when the harness
narrows its exclusion again, a call this hook passes runs sandboxed, as
every such call did before the hook existed.

What counts as a subcommand is deliberately simple. Quoted text and
heredoc bodies are arguments, never subcommands. A call carrying a
command or process substitution is not matched at all: quoting inside
`$( … )` defeats a flat scan, and the call is left as it is. Leading
`VAR=value` tokens and shell keywords are skipped, so `FOO=1 git
status` and `if …; then ls; fi` still match. The patterns are read from
`~/.claude/settings.json` in the harness's own syntax, so the deny
tracks whatever the user excludes rather than a hard-coded list; with
the sandbox off, or the file unreadable, it passes and the SessionStart
check is what reports. Residual: wrappers (`timeout 5 git …`) and
commands reached through `xargs`, `sudo` or `sh -c` are not matched, so
the deny under-fires there.

### Piped gates: deny where the status is the verdict, warn elsewhere

Without `pipefail`, `just precommit | tail -40` exits with `tail`'s
status, so a failing gate reports success. Transcripts show it is the
habitual form, not a slip: of `just precommit` calls with the runner at
a command start, 864 were piped and 667 bare, and 85 of the piped ones
carried failure text in a result marked successful. The brief that
proposed this hook came from a backgrounded run whose completion notice
read `exit code 0` over a failed recipe.

A blanket deny on every piped runner was rejected. It would fire on
about 3,700 calls in that corpus, some 6% of all `Bash` calls, and its
redirect — run it bare — floods context everywhere but gitlore, whose
`run-bats.sh` prints only failures; raw `bats`, `pytest` and a `just`
recipe echo everything, which is why agents pipe them. The deny is
scoped to the two shapes where the masked status *is* the verdict: a
call run in the background, whose notice is all the agent sees, and a
pipeline followed by `&&` or `||`, which commits or pushes on it (124
`<gate> | tail && git commit` calls in the corpus). A foreground pipe
with nothing chained passes, and a `PostToolUse` hook reads its output
instead: a piped call that exits 0 arrives there, and when the output
carries a failure line the hook quotes it back as `additionalContext`.
That costs nothing on a green run.

`pipefail` or `PIPESTATUS` anywhere in the command passes, since either
keeps the gate's own status. So do probes that report no verdict
(`--version`, `--collect-only`, `--list` and kin). The redirect names
the act — drop the pipe, or start with `set -o pipefail;` — rather than
"run it bare". A piped `just release` is also refused by
`deny-sandboxed-excluded-command.sh`, whose redirect keeps the command
as it is; the two compose rather than conflict, since one adds the
sandbox flag and the other the `pipefail`.

Runners match by name: `just` recipes named precommit, prerelease,
release, lint or test, alone or with a `-`/`_` suffix, and `pytest`,
`bats`, `run-bats.sh` by basename, behind `VAR=` prefixes, `(`,
`timeout`, `uv run` or `python -m`. Residual: other gate names (`just
check`, `make test`), runners inside `bash -c` or `$( … )`, and masking
without a pipe (`just precommit > log; tail log`) go unmatched; the
`PostToolUse` half recognises only the listed output formats. The
detector lives in `scripts/lib/piped-gate.sh`, the first shared
library here. `strip_heredocs` lives in `scripts/lib/shell-text.sh`,
shared by every script that strips heredocs, and the git global-option
walk in `scripts/lib/git-command.sh`.
