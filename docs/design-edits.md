# prohibitions — Design: edit guards

### Off-project note drops pass without asking

The prose draws its own line: other repos are never *edited in place*,
but "dropping a note or brief in that repo is permitted". The hook
originally asked on every out-of-project `Write`/`Edit`, so the
permitted case — the typical one — paid a confirmation prompt every
time. It now passes a `Write` whose target does not yet exist and ends
in `.md` (excluding `CLAUDE.md` and anything under `.claude/`, the two
`.md` locations that change behaviour); `Edit`, `Write` over an
existing file, and new non-`.md` files still ask.

The alternative was dropping the hook and relying on the sandbox plus
the auto-mode classifier. The sandbox does cover Bash-path writes (its
write allowlist is the working directory plus scratch), but `Write`/
`Edit` are not sandboxed, and probing showed the classifier allows an
unprompted `Edit` of a pre-existing file in a sibling repo — with no
rule, with the prose in `CLAUDE.md`, and with a custom
`autoMode.soft_deny` naming exactly that case. It reads a one-line edit
as task-serving and non-destructive; "being right does not authorize
it" is not a safety property it scores. In `default` and `acceptEdits`
modes Claude Code already prompts for out-of-cwd edits, so the hook's
value is confined to `auto` and `bypassPermissions` — which is exactly
where its `ask` is the only prompt the user sees. A hook `ask` always
prompts the user, never the classifier, so narrowing the trigger was
the only way to remove the prompt from the permitted case.

### Abbreviated shas, with a closed exclusion list

The volatile-state hook shipped scoped to full 40-hex shas, justified in
its header by the claim that abbreviated hex would false-positive on
ordinary prose. Measured, that claim is wrong in both directions: over a
real 165-file memory store the 40-hex pattern had *zero* true positives
available to it — the store contains no full shas at all — while missing
four abbreviated commit ids that are live violations of the rule.
The dictionary surface the narrow scope was protecting against is a
closed set: words spellable in `a`–`f` alone number 47 at length ≥ 5, and
`\b[a-f]{7,40}\b` returns nothing at all over the corpus. So the matcher
is now `\b[0-9a-f]{5,40}\b` — five being git's floor for a usable
abbreviation — with five exclusions: an all-digit run (file modes,
byte budgets, token counts), the 47-word hex list, the YAML frontmatter
block, UUIDs, and any line carrying `<!-- hygiene-ok`. On that corpus the
composed rule yields 4 hits, 4 true positives, 0 false positives. The
residual is stated rather than implied: a sha split across a line break
or abbreviated below five characters passes, and so does the ~4% of
seven-character shas that happen to be all digits — `(10/16)**7`.

Lowercase only, because git never emits an uppercase sha while `FDA` and
`EBCDIC` are ordinary acronyms; the old `[0-9a-fA-F]` bought nothing and
cost precision. Content is read raw, no code-span or fence stripping,
because every real hit in the corpus sat inside backticks — a sha's
natural habitat in prose — so a code-stripped scan finds none of them.
The rule deliberately mirrors gitlore's `check-memory-hygiene.py`
`volatile-state` check, matcher and word list and suppression marker
alike, so the write-time gate here and the commit-time gate there agree
on what a violation is. One divergence is intentional: this hook also
blanks UUIDs inside the body, not just inside frontmatter, because an
`Edit.new_string` fragment carrying `originSessionId:` arrives with no
frontmatter boundary to detect — gitlore always sees the whole file and
does not need it.

A second divergence is deliberate: a frontmatter fence is an exact `---`
line here, where gitlore `strip()`s before comparing. Matching exactly
costs one case — a `--- ` closer never closes, so the blanking runs to
EOF and a sha in the body goes unreported — and buys the symmetric one,
where a `--- ` line does not open a block whose contents would then be
blanked away. The under-report is the cheaper failure: gitlore's
commit-time gate still catches it, while a spurious open silently
disarms the hook over a whole file. Both directions are asserted in
`tests/deny-volatile-memory-state-test.sh`.

### Tree-root anchoring by `.git` adjacency

`deny-plugin-dev-edit.sh` and `deny-volatile-memory-state.sh` both key on
a path *segment* — `plugin-dev`, `memory` — and both originally spelled it
`*/<segment>/*`. That glob is wrong at both ends. It misses the segment at
string start, so a bare relative `plugin-dev/release.just` passed silently;
relative `file_path` values are ordinary traffic, not a corner case. And it
matches the segment at any depth, so a `vendor/thing/plugin-dev/x` that has
nothing to do with the vendored subtree false-denied.

What both rules actually mean is that the segment sits at the root of a git
tree. That is tested by `.git` adjacency:

```sh
case "$file_path" in
  "$seg"/*)   parent="." ;;
  */"$seg"/*) parent="${file_path%%/"$seg"/*}"; [ -n "$parent" ] || parent=/ ;;
  *) exit 0 ;;
esac
[ -e "$parent/.git" ] || exit 0
```

`%%` takes the outermost occurrence, which is the tree root by construction.
`-e` rather than `-d`, because a linked worktree carries `.git` as a gitlink
*file*; the suite proves this distinction is load-bearing rather than
defensive — swapping `-e` for `-d` reds the worktree case and nothing else.

Not `CLAUDE_PROJECT_DIR`. `EnterWorktree` chdirs without moving
`projectRoot`, and Claude Code's worktrees live at
`.claude/worktrees/<name>` *inside* the launch repo, so a comparison
anchored on the project root would silently stop guarding in every
worktree — the environment where an unreviewed edit is most likely.

Not `git rev-parse --show-prefix`. It returns the path relative to the
*submodule's* root, so a gitlore store mounted at `<root>/memory/` yields
`''` and the segment vanishes. Testing the *parent's* `.git` sidesteps that
entirely, and costs no subprocess.

The relative branch resolves `.` against the hook process's cwd. That is
the live session cwd, which is the best available answer for a path the
model emitted relative to it — there is no payload field carrying a
worktree root.

Verdicts the tests encode:

| path | verdict |
| --- | --- |
| `plugin-dev/release.just` | deny |
| a worktree root's `plugin-dev/release.just` (gitlink `.git` file) | deny |
| `vendor/nested/plugin-dev/x.sh` | pass |
| `plugin-dev/` under a directory that is no git tree | pass |
| `plugin-dev-notes/x.txt` | pass |
| `memory/ddaanet/x.md` | deny |
| `plugin-dev/memory/x.md` | pass |

### Deny edits under a loaded plugin root in unattended modes

Claude Code treats every path at or below a directory it loads a plugin
from as a sensitive file for `Write`, `Edit`, `MultiEdit` and
`NotebookEdit`. Read from the 2.1.293 bundle: the roots are the
`--plugin-dir` list, the hidden `--plugin-dir-no-mcp` list and
`CLAUDE_CODE_PLUGIN_DIRS`, resolved against the launch directory and
through `realpath`; the test is at-or-below and case-folded, with no
manifest filter, so a "folder of plugins" root covers everything under
it. In `default` and `acceptEdits` CC asks, with no reason line, and the
human can approve. In `auto` the edit fails as "(it skipped this
action)", in the branch that calls it a hard failure not to retry; why
the server skips it is inferred, not traced. The agent sees an opaque
refusal and retries, renames, or drops the edit without saying why.

`deny-plugin-root-edit.sh` names the cause. In `auto` and `dontAsk` it
denies: the reason says the path is under a root this session loads as
a plugin and names the source; `additionalContext` says every edit there
fails the same way, to edit the source tree when the root is a generated
copy of one, and otherwise to tell the user the edit needs a session
that does not load the root; `systemMessage` names root and source,
which tells the human what to drop on relaunch. The relaunch is withheld
from the agent: told to relaunch without `--plugin-dir`, it may spawn
`claude` itself. In `default`, `acceptEdits` or an absent mode the hook
only notes on `systemMessage`, explaining the prompt CC is about to
show — a deny there would take away an approval the human can give.
`plan`, `bypassPermissions` and unknown modes are silent: whether
`bypassPermissions` skips CC's check was not traced, and a deny there
could block an edit CC allows.

Two root sources, because neither sees every launch.

- **The environment.** `CLAUDE_CODE_PLUGIN_DIRS` reaches the hook, and
  the dogfood shim sets it. Split on `:` by parameter expansion, since
  entries hold spaces; each entry trimmed of leading and trailing spaces
  and tabs, as CC trims it, with inner spaces kept; `~` expanded against
  `HOME`; relative entries dropped, as CC drops them.
- **The `claude` process's argv.** CC creates the variable only when it
  was already set, so a flag-only launch leaves it absent. The hook
  walks its ancestors by the `PPid:` line of `/proc/<pid>/status` to the
  first whose `comm` is exactly `claude` — two hops in production, hook
  `bash` under `/bin/sh` under `claude`, one where `sh` execs its last
  command; it gives up after eight — and
  reads that process's NUL-separated `cmdline`, `--flag value` and
  `--flag=value` alike, stopping at `--`. The walk is builtins only.
  The first `claude` is what gives a nested `claude -p` its own argv
  rather than its parent's; it inherits the outer variable, but CC loads
  that value too, so the env source stays truthful.

A relative argv root resolves against `CLAUDE_PROJECT_DIR`, falling back
to the claude process's `/proc/<pid>/cwd`. CC resolves against its
original cwd, which the project dir keeps and the process cwd leaves on
`EnterWorktree`; the gitlore shim's `--plugin-dir .` makes relative
roots real traffic. Unverified for a `claude --worktree` launch.

Both sides of the match go through `abspath` (`scripts/lib/path.sh`),
and a target that is itself a symlink is also followed through its link
chain with a bare `readlink`, at most 16 links, since CC resolves the
leaf too. A target matches at the root or below `root/`, never on a bare
string prefix.

Composition. `plugin-dev/dogfood.sh pre-tool` (project settings) denies
edits into the `dist/plugin` copy this repo loads and names the source
path; this hook denies the same edit with a recovery that agrees, and
passes the source tree beside the copy, which the suite pins.
Special-casing `dist/plugin` was rejected: it couples to the toolkit's
layout and leaves another project loading that copy unexplained. With a
root outside the project, `ask-write-edit-outside-project.sh` asks and
this hook denies, and in auto the deny wins, which is right since the
edit cannot land. A root holding `plugin-dev/` or `memory/` can draw two
denies; either reason may render, and both contexts arrive. CC's
`.claude`-segment sensitivity is a separate trigger this hook does not
detect, so the deny names only the root it found.

Cost: every edit-tool call pays bash, one `jq` and the walk, about
50 ms on the common no-root path; a second `jq` and one `cd -P` per
root come only under a root.

Residuals. CC case-folds and this does not, so it under-fires on a
case-insensitive volume. `..` in a non-existent tail is not collapsed.
A `.zip` root matches only a `Write` to the zip itself. A path holding
`:` cannot be expressed in the variable, for CC either. Without `/proc`
— macOS included — only the env source exists, because `ps -o args=`
space-joins argv and a spaced root would be unrecoverable; a
`--plugin-dir` launch there under-fires and leaves CC's own opaque
outcome, the status quo rather than a new failure. An npm/Node install,
whose `comm` may be `node`, and a direct exec of the versioned binary
fall back to env-only the same way.
