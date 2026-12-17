---
name: master-plan
description: Plan and execute substantial work end to end, unattended. Reads the project's foundation doc, grills for requirements, researches the codebase twice, plans every feature against the sixteen layers in LAYERS.md, writes a master plan plus sub-plans with tests first for crucial logic, then hands the run to a conductor agent through orchestrate (implementers, done gates, review, tester, PR with Copilot and the Claude reviewer, one fix round) and closes it with the backlog, the inbox and a wrap-up. When the request is for mockups, it stops after the mockups and waits for feedback instead of running to a PR. Use when starting a feature, refactor, migration, or any multi-step change that should run for an hour or more without supervision, or when the user says "master plan".
disable-model-invocation: false
---

# Master Plan

This chat plans; a `conductor` agent runs the build; subagents write every line
of code. **From the plan gate in phase 5 until the wrap-up you write no prose**,
whichever phase you entered from and whether or not you came through
`orchestrate`: no "starting now", no status, no recap of the approved plan. The
one exception is a blocker that needs the user's decision, in one short
paragraph.

**Mockup request?** Read [MOCKUPS.md](MOCKUPS.md) before anything else: it
changes where the run ends.

Run folder: `<DOCS_DIR>/<repo-name>/<plans dir>/<YYYY-MM-DD>-<slug>/`
Doc shapes: [TEMPLATES.md](TEMPLATES.md). Layers: [LAYERS.md](LAYERS.md).

## 0. Project conventions and foundation

Read `<DOCS_DIR>/<repo-name>/CLAUDE.md` if it exists. It fixes:

- **Plans dir**: the one already holding plans, else `plans/`.
- **Language** of the run's docs and of everything you write to the user: the
  language of the user's request. A shared file you append to (backlog, inbox)
  keeps its own.
- **Docs commits**: if it says to check with the user first, the run folder
  stays uncommitted and the wrap-up says so.

Then the foundation doc: the file either `CLAUDE.md` names as the foundation,
else the first `{architecture,design}/*foundation*.md`, else the code repo's
`CLAUDE.md`. It holds the durable decisions: stack, environments, conventions,
scope. Never re-ask what it answers; a run that changes one says so in the
wrap-up and updates the file.

Note whether it has a **Tester** section: base URLs, starting the stack, how
each role logs in and where its mail lands, what cannot be walked locally, which
env file each background worker reads and how it gets the local one (a worker
loading `.env` before `.env.local` can talk to the remote database). Without it
the tester skips every login step, and the wrap-up asks for the section in one
line.

Read LAYERS.md. Every feature is planned against all sixteen layers and is done
when each has a shipped decision or an `n/a` with a reason. Language, tone,
forbidden words, tenant fields and brand constants come from CLAUDE.md and the
foundation, never from LAYERS.md.

**Mockup input**: name its exact files in `00-master.md`; its widgets are the
acceptance list, rethought against the layers, and what it leaves implicit
(states, errors, limits, who may do what) is decided in the plan.

**Follow-ups input**: inbox items handed over by a `/follow-ups` sweep are the
scope and their Decision lines are grill answers already given. List them on the
`Input:` line. In the wrap-up move each finished one to `inbox-closed.md` as
`done <sha>`, and set an unfinished one back to `ready-for-agent` with why.

## 1. Recon research

If the docs hold `architecture/repo-map.md` touched during this wave, read it
and skip the recon agent; brief one only on what the map does not cover, and
have it append the difference to the map. Otherwise one subagent,
`model: "sonnet"`, writes `research.md` (cap 50 lines, returns ≤10): the files
owning this behaviour, existing helpers and patterns, the nearest similar
feature, the repo's commands, relevant schema; the durable half goes into the
repo map. Use context7 yourself for any library that decides feasibility. Never
ask an agent for file contents. A claim about how a server behaves (status,
error shape, parser) is confirmed on the running built API before the plan
relies on it: a wrong claim buys tests that test nothing.

## 2. grill-me

First draft the layer table from `research.md`, the foundation and LAYERS.md:
technical layers are decided there, not asked. The user answers product
questions: what a person sees, what is in or out, what the copy promises, what
a role may do.

**Architectural questions are always asked**, with alternatives and costs, when
the run introduces or changes one and the foundation does not answer it: where
server logic lives and how it splits per system; where each service runs and
deploys; how clients talk to the server (server calls, browser calls,
streaming, cookies across hosts); background jobs and queues; contracts and
type sharing; the database engine, the auth model, anything storing personal
data. A missed one can cost the rewrite of a project's first features.

Invoke `grill-me`, grounded in `research.md`. Add two questions:

- Branch off the project's base (its integration branch when it has one, else
  `main`), or off the current branch because this needs its unmerged commits?
- Anything nearby you want explicitly kept out of scope?

Ask about an issue-tracker ticket only when the user already mentioned one;
otherwise write `Issue: none`.

## 3. Resolution research

One subagent appends ≤60 lines to `research.md`: exact paths, verbatim snippets
to change, exact API signatures via context7 for the chosen approach, the test
files covering the area. This is what makes sub-plans self contained. If it
contradicts a grill answer, re-ask now: the last moment the user is present.

**Preflight now**, for the same reason: the project's own preflight script
when it has one, otherwise free disk, the container runtime, the local
database and the worktree slot's ports. Every blocker is asked together with
any re-ask, before the gate, never after it.

## 4. Master plan

Write `00-master.md`, then call `vibe_check` (the vibe-check MCP server, when
installed) with the layer table included.

- The `## Layers` table: one line per layer, a decision or `n/a` with the
  reason, never an empty cell.
- Each slice is vertical, independently verifiable, and touches files no other
  slice touches.
- At most 5 slices per stage. More become stage B, branched off stage A, its own
  PR, run straight after with no second gate.
- `model: "opus"` per slice; `sonnet` only for mechanical work.

## 5. Gate

`ExitPlanMode` with the slice breakdown only. **Approval authorises the whole
run**: commits, push, PR, reviewer requests, fix rounds, and the merge into an
integration branch where the project merges runs there. Never ask for any of it
again, and ask for nothing else at the gate.

## 6. Sub-plan docs

Write `01-*.md` … `NN-*.md` per TEMPLATES.md, each with `## Tests first`,
`## States` and `## Copy`. Crucial logic (the kinds LAYERS.md lists under Tests)
is test first: the sub-plan names the behaviours in order and the implementer
works red, green, refactor. Everything else gets the one check LAYERS.md asks for, or none.
`Tests first` lists every block the slice adds, with a count; the implementer
adds nothing beyond it.
A doc that mixes kinds of work (code, a data import or generated data,
documents) becomes one doc per kind, `06a` code, `06b` data, `06c` documents:
a mixed doc can run one implementer past its 120-turn cap with no report.

**One planner, one stage.** A planner agent writes the sub-plans of one stage,
commits them and hands over: at about 80 turns it finishes the doc it is on,
writes what is left into `00-master.md` and reports, and a fresh planner takes
the next stage. Planners that write whole runs take 150 to 330 turns in one
context.

**What slices share goes into one `00-contract.md`**: names, types, API shapes,
copy used twice, files a slice must not touch. At most 150 lines, and only when
at least two slices need it. An implementer reads its own doc and this file,
nothing else from the run folder, so a fact from `research.md` or
`00-master.md` that a slice needs is copied into its doc. Run documents are
otherwise the largest part of everything agents read.

**Commit the run folder now**, in the docs repo, staging only its paths (never
`git add -A`). Commit again whenever a doc changes. When the project has
`<DOCS_DIR>/<project>/backlog.md`, the same commit marks the step in progress:
its row gets `— in progress: <run folder>` and its section a status line above
the prompt ending "Do not paste the prompt.".

## 7. Branch

One `gatekeeper` does the git mechanics and returns the shas: `git fetch
origin`, merging a previous run's PR when this one needs it, cutting
`<type>/<slug>` from `origin/<base>` (the base phase 2 chose, never `main`
itself when the project has an integration branch), the worktree and slot when
the project uses them. `00-master.md` records that base; the PR targets it.

## 8–12. Dispatch and conduct

Invoke `orchestrate`: it dispatches one `conductor` with the run folder, branch,
base, worktree, gate commands, the merge rule and, for a mockup run,
`Mockups: yes`, and this chat waits for its report. Everything up to the merged
or open PR is the conductor's, in `orchestrate/CONDUCTOR.md`.

## 13. Wrap-up

Close the run with orchestrate's *When the report lands* checklist, every item:
inbox, backlog, run folder, commit, wrap-up. What each needs from this chat:

**Inbox.** The conductor appended this run's items as it went. Add this chat's
own, and complete Options and Recommendation for every item of the run: this
chat holds the context and no later chat will. Every ❌ still open, every ❓ and
every 💡 worth doing is one item per distinct cause; a ⏭ that needs human hands
is a plain step in `manual-steps.md`. Then clear them per `follow-ups`, section
_Sort_: ask every decision now, one fix round for everything fixable, "new step
or drop" for the rest. The wrap-up waits until the run has 0 items left in the
inbox. If the report counts items and the inbox holds none, say so.

**Wrap-up skill**, within its limits, plus **Decisions I made for you**: at most
3 one-line calls the user may want to reverse, each with how; the rest stay in
`00-master.md`. Include the PR link and merge state, any check
red or unverified, and the ⏭ steps left for the user. Skipped slices, skipped
findings and open ❌ are cleared by _Sort_; their lines end in the home they were
sorted into. No paste line and no offer to do more: nothing from this run waits
in the inbox. If a durable decision changed, update the foundation doc.

End with one **Run cost** line: subagents, median turns per agent, median
starting context, the conductor's peak context and model (from its report),
and this chat's peak (the largest `cache_read_input_tokens` in this session's
`.jsonl` under `~/.claude/projects/<cwd slug>/`; each agent's `usage` records
are in `<session id>/subagents/agent-*.jsonl`). An agent far above the median
turn count had an underspecified sub-plan; name it.

If the docs hold a run queue, tick this run's entry once its PR is merged, or
say in the wrap-up that it stays unticked until the merge.

## 14. Stage B

If the master plan has one, repeat 6 to 13 branched off stage A.

## Autonomy contract

The user approves once and leaves.

- **Decide alone**: naming, file placement, which helper to reuse, error
  handling shape, microcopy, test granularity, and scope the plan needs that is
  simple or clearly recommended by the research. Each goes in the wrap-up.
- **Stop only for irreversible real-world actions**: production migrations,
  deleting data, sending or publishing externally, money, credentials you lack.
  Reversible in code is never a reason to stop, auth and billing logic
  included, as long as the master plan covers it.
- **Record, never ask mid-run**: a follow-up found mid-run goes into `inbox.md`
  and the run carries on; the close asks and clears it (phase 13).

## Never

- Write implementation code in this chat, read implementation files, or let a
  diff, test log or build log in. Agents fetch their own.
- Run the repo's test, lint, typecheck or build commands here, for any reason,
  or debug a red CI run here: a `gatekeeper` with the PR number does that.
- Conduct here, even to finish a stalled run: a fresh conductor resumes from
  `00-master.md`.
- Relay an agent's success claim, or your own limitation ("cannot run here",
  "needs credentials"), unverified. Reproduce it or do not write it.
- Turn a tester's ⏭ or ❌ into ✅ by reasoning.
- Write the wrap-up while an inbox item from this run is still open.
- Settle an architectural question by silence.
