# Doc shapes

## `00-master.md`

```md
# <Feature>

Repo: <name> · Branch: <type>/<slug> · Base: origin/<base>
Commands: lint `<cmd>` · build `<cmd>` · test `<cmd>` · dev `<cmd>` · smoke `<cmd>`
Tester: <foundation doc path> § `## Tester`, or none (the project has no Tester section)
Issue: <issue tracker url or none>
Input: <mockup files and docs this feature is planned from, or none>

## Goal

Two sentences. What is broken or missing, and what is true once this ships.

## Durable decisions

Decisions every slice must respect: routes, schema shape, model names, the
boundary with third parties. Not file names. The foundation doc's decisions are
not repeated here, only referenced.

## Layers

One line per layer from LAYERS.md: the decision for this feature, or `n/a`
with the reason. Never an empty cell.

| Layer | Decision for this feature |
|---|---|
| Data model | |
| Server layer | |
| Rendering & caching | |
| Performance | |
| UI | |
| UX | |
| Accessibility | |
| Errors & resilience | |
| Security | |
| Privacy | |
| Observability | |
| Tests | |
| Ops | |
| Content & legal | |
| Docs | |
| Cost | |

## Out of scope

What the user explicitly excluded, and anything tempting nearby that this run
must not touch.

## Slices

| # | Title | Files | Depends on | Model | Verified by |
|---|-------|-------|------------|-------|-------------|
| 01 | ... | ... | - | opus | `<test cmd>` |

## Stage B

Only if more than 5 slices. Branched off this stage. Slices 06+.

## Progress

- [ ] 01 <title>
- [ ] 02 <title>
```

Build before test: a test may need what the build makes (a spec that boots the built server).

Tick each line as `- [x] 01 <title> — <sha>` only after the done gate passed
in this chat. A skipped slice becomes `- [~] 01 <title> — SKIPPED: <reason>`.

## `NN-<slug>.md`

Self contained. The agent reads this and the shared contract it names, nothing
else from the run folder.

```md
# <Slice title>

Part of <run folder>. Shared contract: <path to 00-contract.md | none>.

## Decisions this slice rests on

The durable decisions and layer rows from `00-master.md` that this slice needs,
copied here. The implementer does not open `00-master.md`.

## Goal

One paragraph. What behaviour changes.

## Files

- `path/to/file.ts` — what changes here
- `path/to/other.ts` — what changes here

## Do not touch

- `path/to/tempting.ts` — why, and which slice owns it instead

## Current state

Verbatim snippets of the code as it stands today, with paths and line numbers.
Never make the agent go find these.

## Change

Exact description per file. Real names, real signatures, real call sites.

## Tests first

Crucial logic only (LAYERS.md, Tests). One line per behaviour, in the order to
write them, with the test file path and the command. The implementer writes
each test before the code it covers, one at a time, red before green. Write `none` when the
slice has no crucial logic, and say which single check it leaves behind instead.

## States

Per surface this slice renders: loading, empty, error, success. What each
shows and what the user can do from it. `none` for a slice with no UI.

## Copy

Every user-facing string this slice introduces, verbatim, in the product
language, following the repo's content rules in CLAUDE.md. The content linter
runs on it where the repo has one.

## Conventions

CLAUDE.md is in your context already; before you create a file, Read a neighbour
in its folder, so the path-scoped rules load. No comments in code. Named
exports, arrow functions, files under 200 lines.

## Commits

One per logical step. A slice this size is 2-4 commits. Never one per file.
Conventional commits, with a short body saying why. Do not push.
A commit to another repo (the docs repo) and every push belong to the
gatekeeper or the planning chat, never to this slice: the implementer never
pushes, and the commit waits unpushed.

## Verify

Per-package commands only, each naming the tree (`pnpm --dir <tree> --filter
<pkg> typecheck | lint | build`; tests in the repo's single-file form as its
CLAUDE.md or environment doc gives it). Never a full-repo task runner or
anything with Playwright: the implementer does not run them. Never a script the
`package.json` lacks; check it while writing the doc. Never `curl`, a server, a
scanner or a production build either: they go into the `smoke` command of
`00-master.md`, which the gate runs. Only the planner writes `smoke`; an
implementer never edits `00-master.md`, and the gatekeeper runs `smoke` exactly
as the plan wrote it.

- A package with a `test` script: `pnpm --dir <tree> --filter <package> test <file>`, optionally `-t "<name>"` after the file. Check how your test runner treats `--` before you put one in.
- Typecheck, lint, build of one package: `pnpm --dir <tree> --filter <package> typecheck` (or `lint`, `build`).
- Any other repo or package manager: the form its CLAUDE.md gives.

1. `<exact command>` — expected result
2. `<exact command>` — expected result

## Manual verification

Steps to walk in a browser as the end user, one per line: address, action, and
what must be observable afterwards - the text, the status, the row, never
"check that it works". The tester agent walks them first and a human takes what
it marks ⏭, so a step without an observable result is worthless to both.
A step that needs a state names how to reach it, with the preset, scenario or fixture id copied from the source file that defines it, never from memory: a name that looks like a preset often is not one.

## Report back

At most 10 lines: files changed, commands run with pass or fail for each,
anything you deviated from and why. No narrative. When this slice delivers a
report file, return its full text after the ten lines, in addition to them;
the conductor writes the file.
```

## `test-steps.md`

Aggregated from every slice at the end of dispatch, before review and test.
The tester walks it and writes its verdict under every step and one summary
line at the top, in the language of the file. It is the tester's working file
and the PR's Testing section, not a list for the user: at wrap-up every ❌, ❓
and 💡 in it becomes an inbox item and every ⏭ that needs human hands becomes a
step in `manual-steps.md`.

Above 20 steps or 60 screenshots the file comes in parts by area,
`## Part 1 — <area>`, `## Part 2 — <area>` and on, each at most 20 steps and
60 screenshots (orchestrate CONDUCTOR.md § 2 says how to count them), each with
its own summary line under the heading, and steps that share an account stay
in one part. A step that walks a case of a QA
suite names it as `(<ID>, <case file path>)`; the tester copies its verdict
under that case too.

```md
Tester <date> [<mode>] @<short sha>: N ✅ · N ❌ · N ❓ · N ⏭ · N 💡

# Test steps — <feature>

## How to test

Locally, on the run's worktree, in order. Each step: address → action → what
must be observable. A step that needs a state names how to reach it, with the preset, scenario or fixture id copied from the source file that defines it, never from memory: a name that looks like a preset often is not one.

1. ...
   result: ✅ "<quote>" | ❌ <seen> ← <expected> | ⏭ human: <why> | ⏭ env: <why>
2. <address> → <action> → <observable> (<ID>, <case file path>)
   result: ...
3. ...
```

## `manual-steps.md`

Only what a human must really do: migrations or env vars to set by hand,
consoles and dashboards, accounts, a step no browser can walk. No verdicts, no
"look over" items, nothing to judge (judgement goes to the inbox). Written only
when at least one such step exists.

```md
# Manual steps — <feature>

- [ ] <what to do>, with runnable commands in fenced blocks exactly as typed
```

## Loose ends: the project's `inbox.md`

A run keeps no follow-ups file of its own. Every loose end goes straight into
the project's `inbox.md`, in the item shape of the `follow-ups` skill, section
_Inbox_, with this run's folder on its `From` line. The conductor appends with
every `00-master.md` update, filling the heading, Status `needs-triage`, Kind,
From, Problem and Evidence; a resumed conductor reads the inbox for this run's
items first and never duplicates one. Writing never pauses anything: no agent
asks about an item and no run waits for an answer. The planning chat completes
Options and Recommendation and sorts each item per that skill's _Sort_ section.
`Kind` decides the wrap-up section: `not done from the plan` and `open ❌` go
under "Not done from the plan", the other three under "Found along the way".
