# Agent workflow

My Claude Code workflow as skills and agents. My agents write the code. I decide, supervise and check.

![How I build with agents](docs/workflow.png)

## Skills

- `brainstorming`: explores an idea with you and writes a short design before anything is built.
- `grill-me`: questions you about a plan until every open decision has an answer.
- `master-plan`: plans a substantial change against sixteen layers, writes a master plan and sub-plans, then hands the run to a conductor.
- `orchestrate`: the dispatch boundary. The planning chat starts one conductor, waits, and closes the run from its report.
- `tdd`: test-driven development, one failing test, then the code, then refactor.
- `review-branch`: reviews a branch diff with one agent per dimension and writes findings to files.
- `open-draft-pr`: pushes the branch, opens a PR ready for review, and requests a Copilot review.
- `qa-pass`: writes a lasting test case suite and has the tester walk it in a real browser.
- `wrap-up`: a short summary of finished work, as a checklist.
- `follow-ups`: where loose ends go, how a run clears them, and how a sweep empties the inbox.
- `backlog-run`: one coordinator chat works through backlog steps for hours or overnight.
- `systematic-debugging`: find the root cause before any fix.

## Agents

- `conductor`: runs one plan from dispatch to pull request on Sonnet. It never writes code.
- `implementer`: implements one plan document, tests first, and commits.
- `gatekeeper`: runs gates, opens PRs, collects review comments and syncs branches, and returns ten lines.
- `reviewer`: reviews a diff along one dimension and writes findings to a file.
- `tester`: walks test steps in a real browser and writes a verdict with evidence under each step.

## Prompts

- [`cloud-bill-guard`](prompts/cloud-bill-guard/README.md): one prompt for your coding agent. It finds what in your project could cause a surprise cloud bill and changes nothing until you say yes. You do not need to install anything.

## Install

1. Copy `skills/` into `~/.claude/skills/` and `agents/` into `~/.claude/agents/`. If a skill or agent with the same name already exists, compare the two first. Do not overwrite your files silently.
2. Merge `rules/CLAUDE.example.md` into your `~/.claude/CLAUDE.md`. Keep your own rules where they differ.
3. Pick a folder for your per-project docs (plans, inbox, backlog). A git repository works best, since runs commit their docs there. Replace every `<DOCS_DIR>` in the copied files with its path, for example `~/docs`. You can find them with `grep -rl '<DOCS_DIR>' ~/.claude/skills ~/.claude/agents`.
4. Start the Playwright MCP server with an output directory, for example `--output-dir ~/.playwright-output`. The tester keeps its browser lock there. If you pick another directory, change the lock path in `agents/tester.md`, `agents/gatekeeper.md` and `skills/orchestrate/CONDUCTOR.md`.
5. In each code repo, describe the commands, ports, databases and test accounts in `.claude/reference/environment.md` or in its `CLAUDE.md`. Add a Tester section to the project's foundation doc, so the tester knows how to start the app and log in.

## Requirements

- Claude Code 2.1.271 or newer (the agents use `omitClaudeMd`, `maxTurns` and `effort` in their frontmatter).
- GitHub CLI (`gh`) 2.88 or newer, logged in.
- Playwright MCP server, for the `tester` agent.
- context7 MCP server, for the `implementer` agent.
- Node.js, for the brainstorming visual companion.
- Optional: GitHub Copilot code review, a `claude-review.yml` GitHub Actions workflow that runs a Claude review on each PR, the vibe-check MCP server, and the `pr-review-toolkit` Claude Code plugin. The skills work without them and say so in their reports.

## Other agents

These files are written for Claude Code. The way of working fits Codex too, but the files need adapting: agent frontmatter, tool names and subagent dispatch differ.

## Credits

`grill-me`, `tdd`, `brainstorming` and `systematic-debugging` are adapted from other authors. See [CREDITS.md](CREDITS.md).

## License

MIT. See [LICENSE](LICENSE). Made by Kamil Szczepanik.
