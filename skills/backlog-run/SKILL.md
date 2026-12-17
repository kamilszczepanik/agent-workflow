---
name: backlog-run
description: One coordinator chat works through a project's backlog.md steps from the top for hours or overnight, at the same quality as a hand-started run - every step still goes through master-plan, a conductor, the done gate, review, the tester, Copilot and the Claude reviewer. It first asks which steps are in, everything those steps will need decided, and whether the user is around or asleep, then plans and runs step after step, merges green runs into the integration branch, and ends with one report. Use when the user says "backlog run", "work on backlog", "work through the backlog", "run the backlog overnight", or wants several backlog steps done without starting a chat per step.
---

# Backlog run

This chat is the **coordinator**. It asks everything once, then runs backlog
steps one after another until they are done, blocked or the time is up. It never
writes code, never reads implementation files and never conducts: a `planner`
agent writes each run's plan, a `conductor` runs it, and this chat keeps only
their short reports and the queue file. That keeps it light enough for a night.

Quality is the point. A step run here gets exactly what a hand-started run gets:
master-plan's layers, tests first, `vibe_check`, the conductor's done gate,
review-branch, the tester, the PR with Copilot and the Claude reviewer, one fix
round, and the merge rule. Nothing is skipped to go faster; speed comes from not
waiting for the user between steps.

Run folder: `<DOCS_DIR>/<project>/<plans dir>/<YYYY-MM-DD>-backlog-run/` holding
`queue.md` (the state), `questions.md`, `decisions.md` and `parked.md`.

## 1. Pick the steps (user present)

Read `backlog.md`'s tables (not the prompts) and the project's `CLAUDE.md`. For
every open step note its condition and whether it holds now: met · waits on the
user (a manual step, a merge in another repo, an account) · waits on another
chat's run · waits on a date or budget · waits on another step in this queue.
Check live state, not the text: `git fetch`, `gh pr list`, `git worktree list`
and the last commit time of each in-flight branch.

Ask, with `AskUserQuestion`:

1. **Which steps are in.** Multi-select, top first, those waiting on the user's
   hands named as such. Steps that only wait on other steps in the queue are in
   by default.
2. **Takeovers and merges.** For each run another chat owns (e.g. a FIX stage)
   and each open PR a step waits on: may this chat finish it when its branch has
   been idle for 2 hours (a fresh conductor resumes it from its `00-master.md`),
   and may it merge it under the merge rule? A PR in another repo merges only
   with a yes here and that repo's `CLAUDE.md` allowing it.
3. **Availability.** Around until <time> · asleep or away until <time> · around
   now, away from <time>. This sets how mid-run questions are handled (section 4).
4. **When to stop.** Run until the queue is empty · until <time> · after N runs.
   In the same question: the spending limit for live AI measurements (paid
   model calls a changed prompt needs).
5. **New items too big for a fix round.** Every item a step produces is cleared
   at its close (`follow-ups`, _Sort_); this question covers only the ones too
   big for a fix round. They join the queue as new steps (default) · they go
   into `backlog.md` as steps but this run does not start them.

Write the answers into `queue.md`: the ordered steps, each with its condition
and `gen 1`, and the permissions, the answer to question 5 with them. Commit the
run folder.

## 2. Ask everything now (user present)

One read-only agent per step (in parallel, at most 6 at a time, `model:
"opus"`) gets the step's section, its `backlog-steps/<CODE>.md` when it has one,
the foundation doc and the code, and does master-plan phases 0, 1 and the
question half of 2: it drafts the layer table and lists every question the grill
would ask, plus the architectural ones master-plan always asks. Each question
comes back already researched: today, the problem, options with size, a
recommendation. It writes them to `questions.md` under the step and reports
counts only.

Then ask them all, most important first, four per `AskUserQuestion` call, as
many calls as it takes. Questions whose recommendation is obvious share one:
"accept these N as recommended?". Each answer goes onto the step: the item's
Decision line in its step file, or a `Decisions` block in its backlog section,
dated. Commit.

Also ask once: which kinds of decision the user wants to be woken or stopped for,
showing the default classes from section 4. The answer goes in `queue.md`.

## 3. The loop

Repeat until the queue is empty, every remaining step is blocked or parked, or
the stop condition is met.

1. **Pick.** The highest step whose condition holds now. Several small steps on
   the same repo, ready now and touching disjoint files, may form one run of at
   most ~20 points (S = 1, M = 3, L = 8); never mix a money or data fix into a
   run of renames or refactors.
2. **Plan.** One `planner` agent (`general-purpose`, `model: "opus"`; a
   costlier model only when the user says so for this run: it takes too much
   of the usage limit) with this brief: run master-plan phases 0 to 7 for
   <step(s)>, non-interactively. The grill is answered: by the Decision
   lines, the `Decisions` blocks and `queue.md`. No `ExitPlanMode`: section 1
   was the gate. Do the research yourself rather than through further agents.
   Write one stage of sub-plans; at about 80 turns hand over as master-plan
   phase 6 says, and a fresh planner writes the next stage.
   A question still open is classified by section 4 and returned, not asked.
   Commit the run folder. Only the planner that finishes the plan cuts the
   branch and the worktree and slot and runs the preflight. Report at most 10
   lines, the first one `planning: complete` or `planning: handed over, left:
   <docs>`: run folder, branch, worktree, slot,
   gate commands, docs sharing a file, tests-first ceiling, and any class B
   or C question.
   A changed prompt gets one live measurement before and one after; a full AI
   test stays within the spending limit the user set in section 1. A
   measurement that would cost more is redesigned by the planner first, then
   asked for.
3. **Run.** `planning: handed over`: dispatch a fresh planner on the same run
   folder for what is left, and again until one reports `planning: complete`;
   never conduct a half-planned run. A class C question, or a class B one while the user is away: park
   the step (section 4) and pick the next. Otherwise dispatch one `conductor`
   with orchestrate's brief, filled from the planner's facts, and `Merge: yes,
   into <integration branch>`. The merge
   rule is unchanged: the done gate green, every tester step ✅ or a ⏭ that needs
   human hands, every review and Copilot/Claude reviewer thread answered, CI green
   where the PR has CI. A run that misses it leaves its PR open and its
   dependants wait.
   A tester ❓ is the conductor's alone only when the test step is wrong (a
   fixture missing, wording against the plan) and the screen matches the plan.
   Anything a person using the product sees differently (layout, copy, behaviour) comes back
   here; a product call goes to the user. A ❌ never becomes ✅.
4. **Close.** One `general-purpose` agent (`model: "sonnet"`) does the
   mechanical half of orchestrate's _When the report lands_ checklist: it moves
   the step's row and section to `backlog-done.md`, marks later conditions this
   step met, removes the step file, moves the run folder into `done/` (unless a
   fix round follows on it) and commits only those paths; it reports 3 lines.
   Then one agent with [CLOSE.md](CLOSE.md) and only this run's inbox items,
   the run folder and the verdict; it reports 5 lines. A fix round rides the
   next run on the same track as its first doc: one gate, one PR. You can
   replace the first agent with your own script once the backlog format is
   stable.
5. **Queue the new steps.** Items _Sort_ judged too big for a fix round, and
   that the user (or class A) sent to "new step", become new steps, written
   by the CLOSE.md agent: grouped by repo and files, at most ~20
   points, money or data never with renames; a
   `backlog-steps/<CODE>.md` per step, its backlog row and section, and a row at
   the end of `queue.md` with its condition and `gen <n + 1>`, where `n` is the
   highest `gen` among the steps its items came from. A step at `gen 3`, or any
   new step when section 1 said not to start them, goes into `backlog.md` only,
   so the loop ends. Class B items asked while the user is away wait in
   `parked.md`, never in the inbox. The closer's 5 lines name the new
   step codes.
6. **Record.** Update `queue.md`: the step's run folder, result, PR, merge sha,
   and which later conditions it met. Then the next pick.

**Side by side.** At most two runs in flight, and only when they are on
different repos, or on one repo in different worktrees and slots with disjoint
areas and no shared files. Two runs on one repo merge one at a time, the second
merges the first into its branch. When in doubt, one at a time.

**A run that fails** (a conductor dies, stalls or reports unfinished) gets one
fresh conductor with `Resume the run in <run folder> from the state in
00-master.md`. If that one also fails, the step is parked with what failed, and
the loop moves on to steps that do not depend on it.

**Staying the coordinator.** Every turn of this chat re-reads its whole context,
so what enters it is rationed; the agents carry the weight.

- It reads only `queue.md`, the backlog tables (by `grep`, never the whole
  file), `questions.md` one step at a time while asking, and agent reports.
  Never a plan doc, a step file, code, a diff or a log.
- It runs only state checks: `git fetch`, `git log -1`, `git worktree list`,
  `gh pr list` and `gh pr view --json state,mergedAt`. Anything louder goes to an
  agent.
- Briefs stay short and point at files. The conductor's brief is orchestrate's
  template, read once at the start and reused; the skills are not re-invoked per
  run, since each invocation loads their text again.
- Reports are capped in every brief: planner 10 lines, conductor 20, closer 3
  and 5.
  `queue.md` gets at most 3 lines per run.
- Waiting is ending the turn. No polling, no `Monitor` on CI here: the conductor
  waits on its own PR.

One coordinator chat stays the rule: the user answers in one place. The saving
comes from short briefs and capped reports; a new chat only past the context
limit in the user's global rules. That holds the chat near 5k tokens per run.
If it is compacted anyway, it re-reads `queue.md` and carries on. If the session ends (a usage limit, a closed
terminal), running `/backlog-run` again finds `queue.md` and resumes from
it without re-asking. A run whose agent died on the usage limit is resumed by a
fresh conductor, which does not count as its one retry.

## 4. Questions that come up mid-run

Every new question, from a planner, a conductor's report or the inbox, is
classified before anything else:

| Class | What it is | User around | User away |
|---|---|---|---|
| A, decide | Reversible in code and changes no money flow, stored data, security, architecture or a promise a customer reads; the recommendation is clear | decide, log in `decisions.md` | same |
| B, ask | A product call a customer will notice, pricing or billing behaviour, the shape of stored data, a security or access rule, an architectural question master-plan always asks, or two options with no clear winner | `PushNotification`, then ask; work on an independent step while it waits | park the step, carry on with independent ones |
| C, never | Irreversible in the real world: a production migration, deleting data, sending or publishing outside, spending money, a credential this chat does not have, a push or merge into `release`, or into `main` without the user's yes for that PR or repo | park, list for the user | same |

The user's answer in section 2 can move kinds between A and B. A parked step
goes into `parked.md` with the question written as _Sort_ asks it (today, the
problem, options, recommendation), and anything that depends on it waits.

## 5. Report

When the loop ends, one wrap-up in the `wrap-up` skill's shape and limits:

- merged: steps, PRs, merge shas;
- queued from the inbox: new steps, their items, and which ran;
- open: PRs that missed the merge rule, and why;
- parked: the questions in `parked.md`, ready to answer;
- **Decisions I made for you**: at most 5 from `decisions.md` worth a second
  look, each with how to reverse it;
- blocked: steps waiting on the user's hands, with the step name;
- next: what a new `/backlog-run` would pick up first.

Plus one **Run cost** line as master-plan phase 13 describes, and a
`PushNotification` when the user said they would be away.

## Never

- Write code, read implementation files, run the repo's gates, or conduct here.
- Merge into `release`, ever, or into `main` or any PR the user did not allow in
  section 1.
- Take over another chat's run while its branch moved in the last 2 hours.
- Lower the merge rule, skip the tester or the reviewers, or mark a ⏭ or ❌ as ✅.
- Put a new loose end into an existing backlog step, or leave one in the inbox:
  _Sort_ clears it at the close, as a fix or a new step (section 3, step 5).
- Start a step whose condition does not hold, because it is next in the list.
