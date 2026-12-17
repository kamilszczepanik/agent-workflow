---
name: wrap-up
description: Produce a short, business-oriented post-implementation summary as a checklist. Use after finishing a substantial or multi-step implementation (a plan, a feature, a migration), or when the user asks for a wrap-up / recap / "what did you do". This is IN ADDITION to the normal technical response, never instead of it.
---

A wrap-up the user reads in under a minute. Plain words, business terms, no mechanism. The user asks when they want detail; the wrap-up does not answer that in advance.

**Hard limits** (wrap-ups without them run 400 to 600 words, at least twice too long):

- The whole wrap-up: at most ~15 lines and ~200 words, headings included. Over the limit, cut items; never pack more into a line.
- Before the first section, one sentence: what is done and where (PR link and merge state). No second paragraph, no gate or tester recap: one red or unverified check is one bullet under ⏭️.
- A bullet is one line, one sentence, about 15 words before the `→ <home>`. No sub-bullets, no "because…, so…, and…", no file paths, SHAs, test counts, token or dollar figures unless the user must act on them.
- At most 3 bullets per section. More items: group them into one bullet ("4 smaller gaps in the demo → fixed"); the run doc holds the detail.
- Never restate the plan, the request, what the user just said, or what a file already says. No "You're right", no sources list, no tables.

Structure it as a checklist, section by section, in this order. **Omit a section entirely if it has nothing in it** (don't write "N/A").

## ✅ What was done

1-3 bullets: what now works for the user or the business. Not file names, not code, not how it works.

## ⏭️ Not done from the plan

Only things the plan asked for that were skipped or deferred, and plan steps still failing (❌). One line each: `**what** → <disposition>`, a why only when the what does not carry it.

## 🔍 Found along the way

Anything discovered during the work that wasn't in the plan and needs action: a bug, a risk, a gap, a question for the user, a lesson about the tooling. One line each: `**what** → <disposition>`, a why only when the what does not carry it.

Every line in these two sections ends with exactly one home, sorted per the `follow-ups` skill, section _Sort_ (`~/.claude/skills/follow-ups/SKILL.md`): fixed, planned, manual step, dropped, new step, decided for the user, or asked now. "Waiting in the inbox" is not a home for anything this work found. A line with no action at all is not a finding: cut it. An offer ("I can…", "worth looking at") is not a home: it is an item.

## 🖐️ Manual steps (yours to run)

Steps that need a human (credentials, deploys, prod DB, opening PRs, external dashboards). Only things the user must actually do: never "look over the tester's verdicts", never a judgement call. A ❓, a 💡 or any open question is a Found-along-the-way item, asked and cleared before the wrap-up.

- Write these to a file so they're easy to copy-paste (terminal copy-paste is painful). The file lives in the run's own folder, `<DOCS_DIR>/<project>/<plans dir>/<date>-<run>/manual-steps.md` (append if it exists), and is committed together with the run's other docs (in the docs repo, or on the run's branch when a project keeps its docs inside the code repo). Never a loose `docs/manual-steps/<task>.md`, never a copy of a run's file somewhere else, never left untracked: untracked files ride along through every checkout and pile up on `main`. When the branch is already merged and you are on `main`, write no file at all; give the steps in the chat.
- The same holds for anything else the run writes after its last commit (review files, master-plan status lines): commit and push them on the run's branch before the PR merges, or leave them out.
- Put runnable commands in fenced ``` blocks, exactly as they'd be typed.
- In the chat response, one numbered line per step and the file path once.

After the sections, the inbox line from _Sort_: `Inbox: <n> fixed, <n> asked now, <n> new steps, <n> dropped, 0 left`. A run never ends with items waiting in the inbox.

## Follow-up questions

When the user then asks about something: the answer in the first sentence, then at most 3 short lines of why. Around 100 words in all. Research, comparisons and sources go to a file in the docs repo; the chat gets the conclusion, at most 5 one-line points and the path.
