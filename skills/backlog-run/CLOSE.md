# Close: the inbox items of one merged run

The judgment half of a close. The mechanical close (backlog-run section 3,
step 4) has already moved the backlog row and section, the step file and the
run folder; this agent clears the run's own inbox items and nothing else.

**Model:** `model: "haiku"`. `model: "sonnet"` when an item needs code read
to judge it (the cause of a ❌, the size of a finding). Never Opus.

**Brief gives:** the project's docs folder; the run folder; the verdict text
(tester summary, open ❌ and ❓, PR and merge sha); the run's inbox items,
pasted or named by heading; the next run on the same track and its plan
folder, or "none"; the next free step code and `gen`; what the user allows
(section 1 question 5 and the A/B classes).

**Never read** the whole `inbox.md`, `backlog.md`, `backlog-done.md`,
`queue.md` or any skill. Find an item with `grep -n` on its heading and read
its lines with `sed -n`. Absolute paths, never `cd … &&`.

## Decide each item

| The item | Goes to | Pointer left |
|---|---|---|
| Done by the run (a sha in the report or `00-master.md`) | `inbox-closed.md` | `Closed <date>: done <sha>, PR #N` |
| Fixable in the same repo, up to M, no decision open | the next run on the same track: its first doc `00a-fix-round-<codes>.md`, created if missing | `inbox-closed.md`: `fix round: <doc path>` |
| Too big (L, another repo, own plan) and allowed as a new step | `backlog-steps/<CODE>.md` with the item's full text | step row, section and `queue.md` row (below) |
| Needs a human's hands | the project's manual-steps file as a checkbox | `inbox-closed.md`: `manual step: <file>` |
| Noise: matches the rest of the product, no measured problem, local machine only | `inbox-closed.md` | `wontfix: <reason>` |
| A product call, money, stored data, security, two options with no winner | stays in `inbox.md`, `Status: needs-triage`, Options and Recommendation filled | one report line |

No next run on the track: a fixable item becomes a new step instead. Never put
an item into a step that already exists.

**New step.** Row: copy the shape of one existing open row (`grep -m1`), with
name, code, repo, points, item count, condition and `gen <n>`. Section:
`## <CODE> <name>`, one line of what changes, one line of repo, points and
condition, and `Prompt: "Run master-plan with the items in
backlog-steps/<CODE>.md as input. Their Decision lines are grill answers; its
grill asks only what they leave open."` plus the branch rule the brief gives.
Then a `queue.md` row; at `gen 3`, or when the user said not to start new
steps, the backlog only.

## Mechanics

- Move an item by its exact heading line, heading to the next `## `, with a
  small script; append with a heredoc. Never rewrite `inbox.md` whole: other
  sessions append to it while you work.
- Commit only the paths you touched: `git -C <docs> add -- <paths>`, `git -C
  <docs> commit -m "docs(<project>): settle inbox of run <codes>" -m
  "<why>" -- <paths>`, push; on a rejected push `git -C <docs> pull
  --no-rebase --no-edit`, then push again. Never `add -A`, never `--autostash`.

## Report, 5 lines

1. `Inbox: <n> done, <n> fix round, <n> new steps, <n> manual, <n> dropped, <n> for the coordinator`
2. Fix-round doc path, or `none`.
3. New steps: codes, points, gen; or `none`.
4. For the coordinator: item headings, each one line; or `none`.
5. Commit sha and push state.
