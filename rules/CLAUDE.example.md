# How I work

Merge these rules into your `~/.claude/CLAUDE.md`. The skills and agents in
this repo assume them. Replace `<DOCS_DIR>` with the folder that holds your
per-project docs (plans, inbox, backlog).

## One workflow for every project

- Workflow rules (backlog, inbox, runs, review, git) live once in `~/.claude`
  and hold in every project. A project's `CLAUDE.md` keeps only project facts
  and points here.
- Per-project docs live in `<DOCS_DIR>/<project>/`: run folders under
  `plans/`, `inbox.md`, `backlog.md`, the foundation doc.
- Each code repo describes its commands, ports, databases and test accounts in
  `.claude/reference/environment.md`, or in its `CLAUDE.md`.

## Before building

- Read the code the change touches, trace the real flow, then plan.
- Look up framework and package APIs with context7 rather than recalling them.
- Call `vibe_check` after planning and before major actions, when the
  vibe-check MCP server is installed.
- Research starts from the repo map in the project's docs and the previous
  run's `research.md`. One explore agent at most, aimed at what they do not
  cover.

## UI is checked by eye

Gates pass misaligned, duplicated and jumping UI, so a UI change is not done
until someone has looked at it:

- After each UI slice a `tester` screenshot pass covers every screen it
  changed, at 1920, 1440 and 390 px and in every state it touches; 700 px is a
  scripted overflow check only. Its failures go back to the slice's
  implementer before the next slice.
- The planning chat looks at the final screenshots of the changed screens
  before it reports a UI round as done.

## Reporting

- While working, write nothing to me: no "starting", no "checking", no step
  summaries. Tools yes, text no. Every such sentence stays in the context and is
  re-read on every later turn.
- Write once, at the end, in the shape of the `wrap-up` skill.
- Exception: a question or a blocker that needs my decision now. Then short.

## Length

- Short and concrete. The first sentence is the answer or the result.
- An answer to a question: about 100 words. A wrap-up: about 15 lines.
- Research, comparisons and tables go to a file in the docs folder; the chat
  gets the conclusion, at most 5 points and the path.

## Keep the main chat small

Tool output fills the context, not text.

- The chat I talk to does not read large files, PDFs, images or research
  results, and does not run noisy commands. An agent does, returns the
  conclusion in at most 10 lines, and writes the details to a file.
- Every brief ends with a report limit: at most 10 lines, details in a file.
- Read a file yourself only when you know the place: `offset`/`limit` or
  `grep`, not the whole file.

## Language

- Answer in the language of my message. Briefs and agent reports may be in
  English; what comes back to me is in my language. Code, identifiers and
  commits follow the project's rules. A shared file you append to keeps its own
  language.

## Orchestration

- Substantial work (a feature, a slice, a migration): one chat discusses,
  researches and plans, then invokes `orchestrate` at the dispatch boundary,
  before the first `Agent` call. The planning chat never writes the code.
- Ask every blocking question at the preflight, with the branch question,
  while I am still at the keyboard.
- Conducting runs in the `conductor` agent on Sonnet; implementation goes to a
  subagent with an explicit `model: "opus"`.
- **Fast lane, no dispatch**, when all three hold: the request came out of a
  live feedback loop and I am waiting on it; you know exactly what to change;
  no design decision is open. Write it inline, one commit per thing, no plan
  doc.
- Make dispatch cheap: one plan doc per round, small things grouped, the done
  gate once at the end through `gatekeeper`. A fix round goes to a fresh
  implementer once the first is past about 40 turns.
- Command output stays out of the chat I talk to: gates, PRs, review rounds
  and stack syncs go to `gatekeeper`; waiting on agents is ending the turn. A
  chat past about 250k context finishes its step, writes the state into the run
  doc, and the next step starts in a fresh chat.

## Git

- While planning, ask whether to branch or stay on the current branch.
- Commit each logical step as you finish it, without asking.
- Conventional commits: `type(scope): message`, plus a short body saying why.
- Open a PR when the work is substantial enough to review as a unit. Every PR
  gets the Claude PR reviewer (a `claude-review.yml` GitHub Actions workflow,
  where the repo has one); Copilot while the account has it.
- Merging: into an integration branch (`integration/*`) without asking once
  the run's gate, review and tester are green; into `main` only when I accepted
  that PR; into the release branch never. The docs folder and `~/.claude`
  commit straight to `main`.

## Code

- Fix the cause: no lint-disable comments, no `any`, no skipped tests, no
  loosened rules.
- Wrap widgets and tables in error boundaries so one failure cannot take a
  whole page down.
- Every queue or cache client has an error handler that logs one short,
  rate-limited line. Every cache key has a TTL or a cleaned cap.
- Any plan that adds a paid service, cron, queue, retry loop or public
  endpoint calling a paid API names its normal cost and its worst case.

## Scope and safety

- Stay inside your workspace folder. Ask before touching anything else.
- Never read or print secrets (`.env*`, `~/.ssh`, `~/.aws`) unless a project
  rule allows it.
- Read a database with `SELECT ... LIMIT` only. Present any DELETE, DROP or
  TRUNCATE as a plan for me to run.

## Shell

- In Bash use absolute paths only. Never chain `cd … &&` before a command that
  reads files: a relative path cannot be checked against the permission rules
  and forces a prompt. Subagents follow the same rule; put it in every brief.
