# prohibitions — Design

Living design document. Updated when meaningful design decisions land
or get overturned. Not a changelog of features — a record of *why this
project has the shape it has*.

## Motivation

ddaanet behavioural rules — "never call `AskUserQuestion`", "never
`--no-verify`", "GitHub bodies are not hard-wrapped", and others — live
as always-on prose in `shared-claude.md`, the tier every ddaanet repo's
`CLAUDE.md` imports. Every line there is paid by every session in every
one of those repos, whether or not the situation it addresses ever
arises.

A subset of those rules has a clean mechanical detection: a specific
tool call, a specific command shape, a specific setting. For that
subset, a hook that acts at the moment of action — `PreToolUse` except
where noted — is paid only when the situation arises, and its denial
message teaches more reliably than remembered prose.

Roughly two thirds of `shared-claude.md` is judgement with no
mechanical trigger and stays prose — this plugin does not aim to
replace the whole file, only the rules with a clean detection. Full
scoping rationale: `plans/brief-prohibitions-plugin-bootstrap.md`.

The same economics hold for a workflow or harness hazard that no
`shared-claude.md` rule names, when its failure is silent and its
trigger mechanical: a gate piped into `tail` reports `tail`'s exit
status, a `git checkout -- <file>` issued to undo a probe discards
every uncommitted edit that file held, whoever made it, and an edit
under a directory the session loads as a plugin fails in auto mode with
no reason the agent can act on. Prose there would be a new always-on
line rather than a converted one, so such a hazard gets a hook directly
or nothing.

## Requirements

### Functional

- One hook per rule in scope — `PreToolUse` except where noted —
  denying, asking or warning per the rule's own contract (the current
  set is the manual's [rule table](../manual/rules.md)).
- Each hook carries the recovery detail the prose it replaces used to
  carry — e.g. the `--no-verify` block names the stale-push-hook
  recovery (`(cd <repo> && claude -p ping)`), not just "no." Where that
  detail is instruction rather than verdict it rides
  `additionalContext`, which reaches the agent without rendering.
- `ask` decisions use the `PreToolUse` permission-decision output, never
  a bare `exit 2` — `exit 2` is deny-only and cannot produce an `ask`.

### Non-functional

- **Every guard is verified against a real command expecting ALLOW**,
  not just the commands it should block. The branching and
  `--no-verify` matchers over-match most easily: `git checkout <file>`,
  `git branch` with no argument, and `gh pr create` bodies that
  legitimately contain newlines are all real traffic a naive matcher
  would catch. `git checkout <file>` must pass the branch guard; the
  worktree-discard guard asks on it, since it overwrites that file's
  uncommitted edits.
- **Mechanical, not a shell parser.** Detection is regex/word-boundary
  matching over the command string, or a word walk over `shell_split`'s
  quote-aware split. Heredoc bodies and quoted text are kept out of the
  match, so prose mentioning a trigger word doesn't fire the guard. It
  is not a full shell grammar: expansions are not performed, and
  `$( … )`, `bash -c` and `eval` stay opaque.
- **POSIX and bash 3.2, so the hooks run on macOS as well as Linux.**
  These scripts run wherever Claude Code runs, and the plugin is
  installed from a marketplace rather than built per machine, so a
  GNU-only construct is a defect even when every machine in sight is a
  Linux one. Two contracts, both enforced by
  `tests/portability-test.sh`:

  - **Utilities are POSIX; GNU extensions are out.** No `realpath`
    or `readlink` with any option (BSD realpath has no `-m`, macOS
    before 12.3 ships no realpath at all, and `readlink -f`, `-e` and
    `-m` are GNU-only — `scripts/lib/path.sh` carries a portable
    `abspath()` built from `cd -P` and `pwd`; a bare `readlink`, one
    link at a time, exists on both), no
    `\b` in an ERE, no `sed -i` without a suffix, no `grep -P`, `date
    -d`, `stat -c`, `find -printf` or `timeout`. `jq`, `awk`, `sed -E`
    and `tr` are fair game in their POSIX subsets; awk interval
    expressions (`{n,m}`) are not, which is why the volatile-state
    matcher tests token length rather than writing the interval.
  - **`#!/usr/bin/env bash` means bash 3.2**, the version Apple has
    shipped since 2007: no associative arrays, `mapfile`, `${var,,}`,
    `wait -n`, or `inherit_errexit`.

  `\b` deserves the specific note, because it is the reason this is a
  requirement and not a preference. A GNU-only *flag* dies loudly with
  `illegal option`; `\b` has no POSIX ERE equivalent, so BSD grep does
  not reject it — the match simply stops firing, and a guard that
  silently stops guarding looks exactly like a guard with nothing to
  do. Boundaries are spelled `(^|[^A-Za-z0-9_])` and
  `([^A-Za-z0-9_]|$)` throughout.
- **`shared-claude.md` itself is untouched by this plugin.** Trimming
  its prose once a hook exists is a separate, later change — deleting a
  rule from the tier before its hook is installed and verified in every
  consuming repo would leave that repo unguarded with no visible
  symptom. The pairing check that enforces this belongs in gitlore's
  `SessionStart`, not here — this repo and the tier's mounting are
  installed independently, with nothing coupling them.

## Architecture

- **`.claude-plugin/plugin.json`** — the plugin manifest. Its
  `.version` reflects the *last released* version; a `PreToolUse` hook
  from the vendored toolkit (`plugin-dev/version-guard.sh`) refuses
  direct edits to it, so only `just release` can bump it.
- **`hooks/hooks.json`** — wires twelve rules to fifteen scripts
  (branch/worktree creation needs two scripts to cover both its `Bash` and
  `EnterWorktree` matchers, the sandbox rule two — a
  `SessionStart` check and a `Bash` deny — and the piped-gate rule two,
  a `PreToolUse` deny and a `PostToolUse` warning). The rule, matcher,
  decision and script of each are listed in the manual's
  [rule table](../manual/rules.md).
- **`scripts/*.sh` + `tests/*-test.sh`** — one script per hook, one
  end-to-end test per script, driven by synthetic hook JSON payloads
  through `jq`. `scripts/lib/` holds helpers shared between hooks,
  sourced rather than run: command-text parsing for the `Bash` guards,
  path resolution for the edit guards. `just precommit` runs
  `shellcheck`, `bash -n`, and every `tests/*-test.sh`. One test is not
  paired with a hook:
  `tests/portability-test.sh` is a static scan of every script and
  test for the GNU-only constructs the platform contract above rules
  out, since a suite that only ever runs on Linux is green on those by
  construction. A line that names a banned construct on purpose opts
  out with a trailing `# portability-ok`.
- **`plugin-dev/`** — the `claude-plugin-dev` release toolkit, vendored
  via `git subtree`, pinned to a tag. Read-only; see its own
  `docs/design.md` for why.
- **`plans/`** — prospective content: the bootstrap brief and any
  future implementation plans.
- **`docs/`** — the living design: what the project *is*, now.
- **`manual/`** — user documentation, shipped with the plugin: the rule
  table, what each hook matches and decides.
- **`memory/`** — the `ddaanet` shared memory tier, mounted as a
  submodule via gitlore. Includes `shared-claude.md`, the prose this
  plugin's hooks are converting rule-by-rule.

## Design decisions

- [Command-text guards](design-commands.md)
- [Sandbox and pipe guards](design-sandbox.md)
- [Edit guards](design-edits.md)

### Ask, not deny, for branch/worktree creation and off-project edits

The branch/worktree and off-project rules cannot be `deny`: merging onto
a base my human partner named is executing their instruction, not
originating a branch switch, and filing a brief in another repo is
legitimate — only *edits* there are forbidden. A hook that denies
either blocks legitimate work, so both use the `ask` permission
decision instead.

### Deny output is stdout + exit 0, never stderr + exit 2

All fifteen scripts emit their `hookSpecificOutput` JSON on stdout with
exit 0, including deny decisions. `exit 2` is a valid deny mechanism but
carries no `ask` capability and no `systemMessage` channel for a
human-facing summary distinct from the agent-facing reason — using the
JSON channel uniformly keeps every script's shape identical regardless
of its decision, and matches
[[hook-output-channels]] in the shared memory tier.

There is no exception. A hook that cannot read the command is failing,
not deciding, and a failure never blocks. The three git-walking hooks
capture `shell_split`'s output and, if its awk fails, `shell_split_failed`
(`scripts/lib/shell-text.sh`) prints only a `systemMessage` naming the
hook and the failure, with no `permissionDecision`, and exits 0: the call
proceeds, and the human sees that it went unchecked. Each hook's test
forces the failure with an `awk` stub on `PATH`, the route production
takes.

### A deny splits three ways by audience

Within that JSON the channels are not interchangeable, and a deny has
three audiences, not two. `permissionDecisionReason` becomes the
`tool_result` the blocked call fails with — it is what renders beside
the intercepted call, so it says only that the call is refused.
`additionalContext` is agent-only and never echoed, so it carries the
recovery — the form the question should take instead.
`systemMessage` is the human's single curt line.

Putting the recovery on the deny reason instead conflates the two: the
instructional prose renders with every block, which is noise for the
human and no better targeted for the agent. `deny-ask-user-question.sh`
is the worked example; the same split is what
`warn-sandbox-excluded-commands.sh` already does on its warn path.

That `additionalContext` survives a **deny** is verified, not assumed —
the shared-tier note covers a tool call that *fails*, which a blocked
call is not. Probed against CC 2.1.258 with a scratch `--settings` hook
under a nested `claude --print`: the field arrives as a transcript
attachment of type `hook_additional_context`, bound to the same
`toolUseID` as the denied call, and the receiving agent reported both it
and the deny reason. Re-probe before assuming a future version still
does this; the failure mode is silent, since a dropped
`additionalContext` leaves the deny working and only the teaching gone.

## Rejected alternatives

- **Hooks in gitlore's `hooks/hooks.json`.** Wrong audience: gitlore
  ships to gitlore-plugin consumers, a different population from
  ddaanet-tier mounters.
- **Keeping the prose as a fallback alongside the hooks.** Forfeits the
  whole benefit, which is removing the standing context cost — a rule
  kept in both places is paid twice, not once.
- **A guard on "refer to my human partner, never by name."** False-positive
  prone: git authorship and content written in their name for an
  external audience legitimately carry the real name. A guard that
  fires on legitimate writes trains the agent to work around it rather
  than teaching the rule.
- **A guard enforcing "Sonnet is the floor for any reviewer."**
  Mechanically possible via the `Agent` tool's `model` parameter, but
  low value relative to the false-positive risk of guessing agent
  intent from a prompt string.

## Limitations

- **The portability contract is checked statically, not exercised.**
  `tests/portability-test.sh` scans for the GNU-only constructs
  already known to bite; it cannot catch a new one nobody has listed,
  and nothing here runs the suite on a Mac. The one construct with
  behavioural coverage is path resolution, which
  `ask-write-edit-outside-project-test.sh` exercises with `realpath`
  and `readlink` stubbed out of PATH. The symlinked-scratch case in
  that same test states the invariant macOS depends on — both sides of
  the comparison resolved, so `/tmp` matching `/private/tmp` — but it
  passes on Linux either way, so it documents rather than proves.
  `shell_split`'s awk program has run only under mawk; it was reviewed
  against BSD awk, not run there, and its speed there is unmeasured.
- **The plugin-root argv source is Linux-only.** It reads `/proc`;
  elsewhere `deny-plugin-root-edit.sh` sees only
  `CLAUDE_CODE_PLUGIN_DIRS`, and that no-`/proc` path is untested, since
  the suite skips its argv cases there and nothing runs it on a Mac.
- **No pairing check yet.** A repo that mounts the `ddaanet` memory tier
  without enabling this plugin is unguarded with no visible symptom.
  The check belongs in gitlore's `SessionStart`, not here, and doesn't
  exist yet — so `shared-claude.md`'s prose stays in place alongside
  every hook shipped here, undiminished, until it does.
- **`plugin-dev/` was not audited.** The shell-gotcha audit behind
  these hooks' shape covered `scripts/` and `tests/` only.
  `plugin-dev/` is a vendored subtree of claude-plugin-dev, so a
  finding there belongs in that repo and would be undone by the next
  `just update-plugin-dev` if fixed here. Its absence from the audit is
  a scope boundary, not a clean bill.
- **Detection is co-occurrence-based in places** (e.g. `gh`/`pr|issue`/
  `create|comment|edit|review` for the hard-wrap guard), not full
  adjacency parsing. Accepted where exploiting the gap needs a
  contrived command real `gh` usage wouldn't produce; flagged, not
  fixed, where it does.
