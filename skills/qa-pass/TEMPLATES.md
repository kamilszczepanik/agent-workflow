# Templates - qa-pass

Every file is written in the project's docs language. Shapes below are English;
translate labels, keep the structure.

## `recon.md`

```md
# Recon — <scope>

## Environment
Start command, base URLs per role, where mail lands, seed accounts, what is
unreachable locally. Verbatim from the foundation's Tester section, plus gaps.

## Screens and flows
| Route | Role | Purpose | States | Forms (fields, validation) | Spec (plan / mockup) | Covered by |
|---|---|---|---|---|---|---|

## Copy promises
Sentences the plans promise the user sees, verbatim, with the screen.

## Earlier coverage
Test files that already walk part of this scope, and what they got wrong last
time (stale steps, blocked cases).
```

## Area file — `<suite dir>/<area>.md`

One file per user job. Cases are stable: an id is never reused, a removed case
keeps its id with `retired <date>: <why>`.

```md
# <Area> — test cases

Tester <date> <mode> @<sha>: N ✅ · N ❌ · N ❓ · N ⏭ · N 💡   ← one line per pass, newest first

## Before you start
Shared preconditions: accounts, settings set by hand, data to seed, which other
area's artefacts this one needs (`needs CODE-01`).

## [AREA-01] <flow, as the user would name it> · P0
Preconditions: <state, role, data>
Steps:
1. <address> — <action>
2. …
Expected: <quote / status / row — observable>
Edge cases: <one per line, each with its own expected>
Control: <the case that must pass for a claim here to stand> (only where a claim
needs one)
<date> full: ✅ "…"
<date> regression: ❌ <seen> ← <expected>

## [AREA-02] … · P1
```

Priorities: **P0** money, safety, legal or data path - runs in every mode;
**P1** an important flow - full pass, regression when touched; **P2** polish
and edges - full pass only.

## `report.md`

```md
# QA pass — <scope> · <date> · <mode> · @<sha>

## Summary
| Area | ✅ | ❌ | ❓ | ⏭ | 💡 |
|---|---|---|---|---|---|

## Fix these first
Ranked by user harm, P0 first. One line each: case id, what happens, one-line
hypothesis of the cause (no code was read; say so).

## Per area
### <Area>
What works: <one line>
What breaks: <case ids, one line each>
What closes it: <one line>

## Resolved ❓
Case id → corrected step | promoted to ❌, with the source (plan, mockup).

## For the user
Every ⏭ with why, in walking order; then the dev smoke, if the project has one.

## Improvements (💡)
Not defects. One line each, with the case that surfaced it.

## Withdrawn
Claims a control disproved, so nobody re-reports them.

## Run cost
testers, median turns, tokens, wall-clock.
```
