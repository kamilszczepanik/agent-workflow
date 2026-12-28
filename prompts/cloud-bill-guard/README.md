# Cloud Bill Guard

One prompt for your AI coding agent. It reads your project, finds what could cause a surprise cloud bill, and tells you what would stop it.

I made it after my Google Cloud bill went from $68 to $4,300 in one month. Almost all of it was logs from one dev server: Redis ran out of memory, the queue workers went into an error loop, and every error printed the full raw error object. My only budget was an email alert.

## Use it in 2 minutes

1. Open your project in Claude Code, Cursor, Codex or a similar agent. Use plan or read-only mode if it has one.
2. Copy the block from [PROMPT.md](PROMPT.md) and paste it.
3. Read the report. In my tests it took the agent about 2 to 5 minutes.
4. Do the console steps yourself. Then answer with the numbers of the code changes you want, for example "1, 2 and 5".

The agent is told to change nothing until you answer, not to open secret files, and never to touch your cloud account. A prompt is an instruction, not a lock, so read-only mode is still a good idea.

## What it checks

- logs without a limit, and errors that print whole objects
- retries without a delay or a maximum
- queues and caches that only grow
- public endpoints that call a paid API
- servers that are always on, and services with no maximum number of instances
- work that starts itself: crons, triggers, polling
- database reads and storage without a limit
- spending caps you already have, and the calls they do not count
- budgets that only send an email
- dev environments nobody watches

It also opens the current docs of up to five providers to check which limits really stop spending. Many do not. My own check, with links, is in [SOURCES.md](SOURCES.md).

## Example of the report

Shortened, from a test of an earlier version on a small made-up project:

> **Verdict.** The most likely surprise is `/api/summary`, which has no login, rate limit or size cap, followed by a warehouse outage that starts an endless requeue loop. Nothing in the repository would stop it.
>
> | # | Severity | Status | Where | What goes wrong | Smallest fix |
> | --- | --- | --- | --- | --- | --- |
> | 2 | High | CONFIRMED | `src/queue.ts:9-17` | A failed order is added again at once, with no delay and no maximum. | Limited attempts, backoff, pause while the warehouse is down. |
> | 4 | High | CONFIRMED in config, CHECK the console | `infra/main.tf:46-60` | The budget filters on a label that no service has, so it will likely never fire. | Remove the filter, add thresholds. |
>
> **Worst case (ESTIMATE).** Finding 2: 400 failures per second x 1 KiB x 2,592,000 seconds = about 990 GiB of logs per instance, about $470 a month. A full Redis would probably stop it earlier.
>
> **Checked and fine.** `src/geocode.ts`: `while (true)` looks risky, but it stops after 4 attempts with growing delays.

## Tested on

Three small made-up projects and one large real one, 28 December 2026, in Claude Code. On the made-up projects each run was a fresh Claude Sonnet agent that did not know problems were planted.

| Made-up project | Planted problems found | Missed | Harmless look-alikes reported as problems |
| --- | --- | --- | --- |
| Node, BullMQ, Redis, OpenAI on Cloud Run | 8 of 8 | 0 | 0 of 2 |
| Next.js on Vercel, Python on AWS Lambda | 8 of 8 | 0 | 0 of 2 |
| Python, Pub/Sub, BigQuery, OpenAI, Twilio on Google Cloud | 8 of 8, one only in part | 0 | 0 of 2 |

The first two rows used an earlier, longer version of the prompt. The run on the large real project, with thousands of files, also used that version. It worked and took about 5 minutes, but the report was too long, "high" and "low" had no definition, and there was no rule for features that are switched off. On second look, 3 of its 9 findings were doubtful as real costs. I cannot say what it missed, because nobody knows the full list there.

So I shortened the prompt and ran the third project. It also had a daily AI spending cap that did not count one public endpoint, and a feature behind a switch that was off. The agent reported both correctly. The partial one: it said the error log prints the whole job, but not that it also prints the raw error object. The report had about 1,000 words, and the prompt asks for at most 900.

After that run I changed four short phrases (large steady costs, merged findings, a shorter last section). I did not run the final text again, and I have not run the shorter version on a large project.

I also tried the change phase once, with the earlier version, on the first project: it changed only the three things I approved, and the code passed a type check. Nobody ran it against a real queue.

Read this result with care. I planted the problems and wrote the prompt, the made-up projects had about 20 files or fewer, and there was one run per project. I have not tested Cursor, Codex or other models.

## What it cannot do

- It cannot see your console, your current bill or your traffic. Those points are marked CHECK.
- It does not stop a bill by itself. The hard limits are in the provider console, and you have to turn them on.
- The amounts are estimates with the assumptions written out, not forecasts.
- It can miss things. Turn on hard limits even if the report looks clean.
- A hard limit can take production offline. Read the warning next to each step.
