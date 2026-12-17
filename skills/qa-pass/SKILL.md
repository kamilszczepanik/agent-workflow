---
name: qa-pass
description: Plans and runs a deep QA pass over a scope - a phase, a wave, a release, or a slice the user describes - the way a senior QA engineer would. Writes a persistent per-area case suite (priorities P0-P2, preconditions, steps, observable expectations, edge cases, negative paths), has the tester agent walk it in a real browser, and delivers a ranked findings report that a fix run can start from. Two modes - full after a phase closes, regression after fixes. Use when the user says "qa pass", "regression", "test the phase / wave / everything", or wants the product tested before or after a round of changes; not for the shallow per-run check, which master-plan does on its own.
---

# QA pass

One chat plans and conducts. The `tester` agent presses every button. Nothing
here fixes code: the report is the input of a fix run, never its substitute.

Two things the pass is not: a test suite in the repo (that is the diet in
LAYERS.md), and a pass that trusts the builder (the case says what should
happen, the screen says what does).

Templates: [TEMPLATES.md](TEMPLATES.md).

## 0. Conventions

Read the project's docs `CLAUDE.md` (plans dir, language, commit rule) and the
foundation doc, as `master-plan` phase 0 does. Two things this pass fixes:

- **Suite dir**: the docs folder that already holds cases; `testing/` for a
  project with none. Case files are **persistent**: a pass adds verdict lines, it never
  starts a new suite for the same product.
- **Pass folder**: `<plans dir>/<YYYY-MM-DD>-qa-<slug>/` for recon and report.

**The Tester section is mandatory.** The foundation doc must say how to start
the stack, where mail lands, how each role logs in, what cannot be walked
locally. Without it the pass writes one from recon, then proves it with one
`tester` on a five-step login probe before a single case is written, and folds
what the probe reports back into the section. This is the only time the pass
edits the foundation doc.

## 1. Scope and mode

Scope comes from the argument: a run-queue range ("waves 1-3"), plan folders,
a branch or diff range, or the user's paragraph. Nothing given → one question,
then proceed. Write the resolved scope into `00-scope.md`: what is in, what is
out, which branch and environment, who the roles are.

Mode:

- **full** - every case in scope, written fresh where the suite has none.
  Default after a phase closes.
- **regression** - no new cases unless the diff adds behaviour. Select: every P0
  in scope ∪ every case whose last verdict was ❌ or ❓ ∪ every case in an area
  the diff touches. Default after a fix or UX round; the argument names the
  range.

## 2. Recon

One `Explore` agent (or `sonnet` general-purpose) writes `recon.md` per
TEMPLATES, cap 80 lines: every screen and flow in scope with route, roles,
states, forms and their validation, copy promises, the plans and mockups that
specify them, the earlier test files (`manual-steps.md` and the like) that
already cover them. Read `recon.md`; never read implementation files yourself.

## 3. Cases - written by this chat

Case writing is the senior-QA half of the job and it is not delegated. One file
per area in the suite dir, per TEMPLATES, in the docs language. An area is a
user's job, not a module: "account", "checkout", "content editor".

What every area must contain before the gate passes:

- every screen recon lists has at least one case; every role boundary has a
  denial case; every form has one invalid submit with the exact message
  expected; every state change has its confirmation checked; every copy promise
  in the plans is checked verbatim;
- negative paths sit inside the case where the user already is, not in a list
  at the end;
- one keyboard-only flow and one 360 px pass per area; one "second device"
  case where sessions exist;
- the observable result is a quote, a status or a row - "works" is not an
  expected result;
- cross-area needs are stated (`needs CODE-01`) so the dispatch order follows.

Method rules borrowed from a real QA engineer, kept because they held up:

- **Baseline set by hand, not read off the screen.** A placeholder in an empty
  field reads like a value. Cases that depend on settings say what to set.
- **A claim needs its control.** "The model invents facts" is reported only
  after inputs that name no such fact ran in the same sitting. Any case about AI
  output, ranking or heuristics names its control case.
- **Repeats measure the rate.** An intermittent case says how many runs; `1 of
  4` is a finding, and for the user usually a worse one.
- **Withdraw what a control disproves**, in writing, in the report.

Gate: read every area file once against the list above. Then commit the suite
and `00-scope.md` in the docs repo (its `CLAUDE.md` rules; only the pass's
paths).

## 4. Environment

The worktree for the branch under test, on the project's terms (the Tester
section: its own port slot, its own database, no real mail). **This chat sets
it up** - worktree, slot, install, seed - because those steps carry project
pitfalls the tester should not burn turns on. The tester starts and stops the
stack itself so the log is its own.

## 5. Execution

One `tester` per area file (`subagent_type: "tester"`, its definition sets the model, Sonnet),
**sequential** - they share one Playwright server, and this chat does not
touch `mcp__playwright__*` while one runs. Brief: the area file, the Tester
section, the worktree and ports, the verdict prefix `<date> <mode>:`, the
notes file of the tester whose artefacts this area needs, budget 120 turns.
An area above ~15 cases is split into two files before dispatch, never given
a bigger budget.

Read only the ≤10-line report. Never open the area file to "check" - the file
is the record, the report is the signal.

Rough baseline from real passes: ten cases take about 13 minutes, 120 tool
calls and 150k tokens. Plan a hundred-case full pass as 2 to 3 hours of agent
time, and say so before starting.

## 6. Report

`report.md` in the pass folder, per TEMPLATES. Resolve every ❓ yourself
from plans and mockups: update the case, or promote it to ❌. Ask the user only
when neither is defensible. The ⏭ list is the user's manual list; ❌ ranked by
user harm is the fix list; 💡 stays out of both.

Then `wrap-up`, with a **Run cost** line (testers, turns, tokens, wall-clock)
and the next step named: a fix run on the report, or a regression pass after
the user's round of changes. Commit the pass folder and the suite on the docs
repo's terms.

## Never

- Never fix code, never propose the fix in the report beyond one line of
  hypothesis per finding.
- Never write a verdict yourself. The browser or the human does that.
- Never run two testers at once on one Playwright server.
- Never let a ❓ die: every one ends as a corrected case or a ❌.
- Never turn a suite into repo tests. If a case deserves automation, say so in
  the report and let the project's test policy decide.
