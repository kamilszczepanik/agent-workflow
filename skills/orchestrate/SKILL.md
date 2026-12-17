---
name: orchestrate
description: Use at the dispatch boundary - implementation plan docs are written and approved, and it is time to hand them to subagents. In the planning chat it dispatches one conductor agent, waits, and closes the run from its report; the conductor's own procedure is CONDUCTOR.md. The parent chat never writes the code. Invoke after planning, before the first Agent call.
---

# Orchestrate plan docs

One chat plans; one fresh `conductor` agent conducts; subagents write every
line of code. The user reads one report, at the end.

- **You are the planning chat** (you wrote or approved the plan docs): this
  file is yours.
- **You are the `conductor`** (your brief names a run folder): your procedure
  is [CONDUCTOR.md](CONDUCTOR.md). Nothing below applies to you.

Conducting moves out of this chat because a model override on a skill lasts one
turn: in practice it never switched, and every conducting turn ran on Opus at
200 to 360k of context. A conductor on Sonnet starts near 30k.

## Before the call

- What several docs share is in `00-contract.md`, named in each doc; an
  implementer reads its own doc and that file, never the whole run folder.
- A planner agent wrote one stage, not the whole run (master-plan phase 6).
- Each doc is self contained: exact paths, verbatim snippets, what not to
  change and why, tests first, states, copy, manual verification. A vague doc
  makes the implementer re-explore the repo, the biggest token leak here.
- Docs touch disjoint files, or the brief names the ones that share a file.
- Not on `main`. Working tree clean.
- **Preflight the environment the done gate runs in**: the project's own
  preflight script when it has one, otherwise free disk, the container
  runtime, the local database and the worktree slot's ports. master-plan runs
  it before its plan gate, with the branch question, while the user is still at
  the keyboard; run it again here only when time or another run passed since,
  and treat a new blocker as the one allowed blocker paragraph.

## The call

One `Agent` call, `subagent_type: "conductor"`, with this brief and nothing
else; the conductor reads the docs itself:

```
Conduct the run in <run folder>: docs <01-…md> … <NN-…md>, plan 00-master.md.
Repo: <path>. Branch: <branch>, cut from <base>. Worktree: <path>, slot <n>,
ports <list>. Gate commands: <lint / typecheck / test / build / e2e>, or read
them from the repo's .claude/reference/environment.md, else its CLAUDE.md. Tests-first ceiling: <N> blocks. Foundation doc
with the Tester section: <path> (fallback when 00-master.md has no `Tester:`
line). Eval keys: <the key file the project names | none>. Docs sharing a
file: <none | pairs>.
Inbox: <the project's inbox.md>. Merge: <yes, into <integration branch> | no>.
Mockups: <yes | no>.
Report back as your definition says.
```

The rules every run shares (absolute paths, naming the worktree in every
package-manager command, models, eval keys, live evals, red e2e, the tester,
the PR reviewer, a blocked merge) live in the conductor's definition and
CONDUCTOR.md; the brief adds a line only for what differs in this run.

`Merge: yes` only when the project merges runs into an integration branch
(for example `integration/phase-N`, merged the same day the gate is green).
Never for a PR into `main` or the release branch. The conductor merges only
when its §6 rule holds, the tester's summary included.

Then wait: end the turn, no prose, no polling. The report arrives as a task
notification. If the user writes about the run meanwhile, `SendMessage` it to
the conductor.

**This chat never conducts, not even to finish.** A conductor that stalls,
hits its turn cap, dies on the usage limit or reports the run unfinished is
replaced by a fresh one with `Resume the run in <run folder> from the state in
00-master.md` and the same brief. Finishing here costs as much as all the
planning before dispatch; resuming works.

## When the report lands

A checklist. Every item, in order; a skipped item is how finished work stays
listed as open.

1. **Inbox to zero.** Complete this run's items in `inbox.md` (master-plan
   phase 13) and clear every one per `follow-ups`, _Sort_: ask every open
   decision now, then one fresh conductor with the same brief and all fixable
   items as its fix round (on the same branch, or a new one from the integration
   branch once the PR merged), at most two rounds; what is still open is asked
   as "new step or drop". This checklist goes on only when the run has 0 items
   left in the inbox.
2. **Backlog**, when the project has `<DOCS_DIR>/<project>/backlog.md`. PR
   merged: move the step's table row (ticked, with PR number, merge sha and run
   folder) and its whole section to `backlog-done.md`, and mark any later row
   whose condition was this step as met. PR open: the row reads `— in progress,
   PR #N waiting for merge`. Uncommitted changes from someone else in the file
   are no reason to skip: make the move, commit the file, and name those
   changes in the commit body.
3. **Run folder.** PR merged: `git mv` the whole run folder into
   `<plans dir>/done/`. PR open: it stays.
4. **Commit** the run folder, `inbox.md`, `inbox-closed.md`, `backlog.md` and
   `backlog-done.md` in the docs repo on its `main`, never a branch, unless its
   `CLAUDE.md` says to check with the user first (then say so in the wrap-up).
   Stage only those paths (`git -C <docs> add -- <paths>`), commit only them
   (`git -C <docs> commit -m <msg> -- <paths>`, then `git -C <docs> show --stat
   HEAD` lists nothing else), and push when it has a remote; never
   `git pull --autostash` and never `git add -A` there: the docs repo is one
   working copy shared by concurrent sessions, and both scoop their
   uncommitted changes. A rejected push gets
   `git -C <docs> pull --no-rebase --no-edit` (a merge, which works beside
   other sessions' uncommitted edits), then the push again.
5. **Wrap-up** skill from the report, `00-master.md` and this run's inbox items,
   with its **Decisions I made for you** section (master-plan phase 13).
