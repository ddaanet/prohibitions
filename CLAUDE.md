# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`prohibitions@ddaanet` — a Claude Code plugin, published in the `ddaanet`
marketplace (`ddaanet/claude-plugins`), that holds hooks (PreToolUse, plus
one SessionStart check) intercepting ddaanet behavioural rules at the moment
of action instead of carrying them as always-on prose. The rules being
converted currently live in
`/Users/david/code/gitlore/memory/ddaanet/shared-claude.md`, the tier every
ddaanet repo's `CLAUDE.md` imports; every line there is paid by every session
in every one of those repos, while a hook is paid only when the situation
arises.

**Status: implemented.** `hooks/hooks.json` wires up the seven PreToolUse
hooks from the bootstrap brief plus later ones — among them
`deny-git-add-all`, `deny-worktree-discarding-git`, the piped-gate pair and
the `SessionStart` check `warn-sandbox-excluded-commands` — each with a
script in `scripts/` and an end-to-end test in `tests/`. The full matcher
table is the user manual's `manual/rules.md`. The living design — design
decisions with rationale, rejected alternatives — is
`docs/design.md`; read it before touching a hook here. The original
bootstrap brief is `plans/brief-prohibitions-plugin-bootstrap.md`. The
rationale for *which* rules convert to hooks vs. stay prose is in
`/Users/david/code/gitlore/plans/context-rules-vs-hooks-audit.md`.

## Commands

Release tooling comes from the vendored `plugin-dev/` toolkit (see below).

```sh
just precommit    # commit gate: lint plugin.json/hooks.json, shellcheck, bash -n, run every tests/*-test.sh
just prerelease   # release gate, defaults to precommit
just release [patch|minor|major]   # bump plugin.json, commit, tag, push, gh release
just update-plugin-dev dist-vX.Y.Z # pull a newer plugin-dev/ toolkit version (dist tag, never the bare vX.Y.Z)
```

## Layout

- **`.claude-plugin/plugin.json`** — the plugin manifest. Its `.version`
  field holds the *last released* version and can only be changed by `just
  release`; a PreToolUse hook (`plugin-dev/version-guard.sh`, wired in
  `.claude/settings.json`) refuses direct edits to it.
- **`plugin-dev/`** — the `claude-plugin-dev` toolkit, vendored via `git
  subtree` from `/Users/david/code/claude-plugin-dev`, pinned to a dist
  tag — `jq -r .version plugin-dev/.claude-plugin/plugin.json` for which one. Read-only: never
  hand-edit it. Changes go to the
  source repo, get tagged, then pulled in here with `just
  update-plugin-dev`.
- **`hooks/hooks.json`**, **`scripts/`**, **`tests/`** — the rules'
  wiring, one script per hook, one end-to-end test per script. Full matcher
  table: `manual/rules.md`; rationale: `docs/design.md`.
- **`manual/`** — user documentation, shipped: the rule table. A hook change
  that alters what it matches or decides updates its row there.
- **`docs/design.md`** — living rationale for every design decision. States
  what the plugin *is*; update when a design choice changes. Decisions are in
  `design-commands.md` (command-text guards), `design-sandbox.md` (sandbox and
  pipe guards) and `design-edits.md` (edit guards), beside it.
- **`plans/`** — prospective content only: the bootstrap brief and any
  future implementation plans. `docs/` holds what is true now.
- **`inbox/`** — where a brief arriving from a session in *another*
  repository goes, never the repo root, where it reads as a tracked project
  document. `inbox/README.md` has the triage rule.
- **`memory/`** — the `ddaanet` shared memory tier, mounted as a submodule
  via gitlore; includes `shared-claude.md`, the prose these hooks are
  converting rule-by-rule. This plugin's installation (via the marketplace)
  and the tier's mounting (via gitlore) are independent — nothing here
  couples them, so the prose in `shared-claude.md` must not be trimmed
  until the corresponding hook exists here and is verified; that pairing
  check itself belongs in gitlore's SessionStart, not in this repo.

@memory/ddaanet/shared-claude.md
