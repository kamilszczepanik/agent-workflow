---
name: open-draft-pr
description: Push the current branch and open a pull request, ready for review rather than draft, with a Summary, Changes, Testing and Closing issues body, then request a GitHub Copilot code review. Use when branch work is finished and reviewed and it is time to open the PR, or when the user says "open a draft PR" or "open a PR".
---

# Open PR

The skill name still says draft for muscle memory. It opens a PR **ready for
review**, because Copilot is unreliable at picking up drafts and the review is
the point of opening it.

## Preflight

- Not on `main`. Tests and lint pass. Everything committed.
- Base is the branch this one was cut from: the caller's base (an integration
  branch such as `integration/phase-N`), a stacked parent, else `main`.
- `git push -u origin <branch>`, never force.

## Body

Write it to a file and pass `--body-file`. Plain language, no em dashes, no code
identifiers in the Summary.

```md
## Summary

What was wrong and what now happens instead, in prose. Name the user-visible
behaviour, not the function. Say why the old behaviour was wrong. Mention it
where the fix matches something that already worked correctly elsewhere.

## Changes

One line per real change. What changed, not which file.

## Testing

- [ ] Manual testing completed

On dev:

1. <step a person runs, and what they should see>
2. <the negative case, and what they should see instead>

## Closing issues

<issue URL>
```

Rules:

- Leave `- [ ] Manual testing completed` **unticked**. An agent must never tick a box claiming testing a human has not done. The steps beneath it are how the human ticks it.
- Testing steps come from the run's `test-steps.md`, or from the branch's own verification steps.
- Omit **Closing issues** entirely when there is no issue. Never invent a URL.
- No Screenshots section.
- Title in conventional commit form: `fix(scope): what changed`.

## Create

Ready for review, not draft. Copilot is unreliable at picking up drafts, and a
review nobody runs is the whole cost of opening the PR for nothing.

```
gh pr create --base <base> --title "<title>" --body-file <path>
```

Open a draft only when the user asks for one in this run. If you do, tell them
in the report that Copilot may not review it until it is marked ready.

## Request Copilot

**Once per PR**, right after it opens ready for review. Never re-request it
after a fix push or on a later round: every Copilot review costs credits and
Actions minutes. Skip this section entirely when the base is the release
branch: those PRs only aggregate work already reviewed on its way into `main`,
and the report says `Copilot skipped (base <branch>)`.

Needs a recent `gh` (2.88.0 or newer). **Exit code 0 is not evidence.** GitHub
can accept a request with exit 0 and drop it, and a run then reports "Copilot
requested" for a review that never comes. The only evidence is a
`review_requested` event for Copilot on the PR timeline.

First check that the account still has Copilot at all:

```
gh api /copilot_internal/user --jq '{sku: .access_type_sku, chat: .chat_enabled}'
```

An `sku` of `access_revoked` (or `chat: false` with no plan) means the account
has no Copilot entitlement: GitHub drops every review request without a trace.
Skip the methods and report "Copilot access revoked on the account (check
github.com/settings/billing)". The endpoint is internal; if the call itself
fails, ignore it and go on.

Try the methods in order. After each one, wait 30 s and read the timeline:

```
sleep 30
gh api repos/<owner>/<repo>/issues/<n>/timeline --paginate \
  --jq '[.[]|select(.event=="review_requested")|.requested_reviewer.login]'
```

Where the harness blocks a foreground `sleep`, run the wait and the check as
one background Bash loop instead.

A login matching `copilot` (any case; GitHub shows `Copilot`) means the request
landed: stop there and remember which method did it. No such login means the
request was dropped: go to the next method.

1. `gh pr edit <n> --add-reviewer "@copilot"`
2. `gh api -X POST repos/<owner>/<repo>/pulls/<n>/requested_reviewers -f "reviewers[]=copilot-pull-request-reviewer[bot]"`

Do not read `requested_reviewers` either way. It stays empty after a request
that landed, because Copilot arrives as a submitted review, not as a pending
reviewer; the timeline event is what counts.

When no method produced the event, do not retry and do not block. The report
then says, in the user's language, **"GitHub ignored the Copilot request (check
the Copilot settings)"**, and never "Copilot requested". Add a manual step:
Copilot code review enabled and premium requests left at
github.com/settings/copilot, and at Repository Settings > Copilot > Code review.

**Review depth.** Copilot code review has a depth setting at **Repository
Settings > Copilot > Code review**. When the Copilot review is your remote gate
(PRs into `main` run no CI in this workflow), use the deeper level. The
setting is a settings-page toggle only, not exposed through the API or `gh`. If
a repo shows the lighter level, put the switch in the manual steps once rather
than repeating it every run.

## Claude review

Repositories with `.github/workflows/claude-review.yml` get one Claude review
per PR next to Copilot, started by GitHub on open. Nothing to request; only
check that it started, about 30 s after the PR opened:

```
gh run list --workflow claude-review.yml --branch <branch> --limit 1 \
  --json status,conclusion,url --jq '.[0]'
```

An empty result after two minutes means the workflow did not start. Check
`gh pr view <n> --json mergeable`: GitHub fires no `pull_request` workflow
while a PR has a merge conflict, so `CONFLICTING` is reported as
`claude-review did not start (merge conflict)` and the caller merges the base
in first. Otherwise, when the workflow accepts a manual start, start it once
with `gh workflow run claude-review.yml -f pr-number=<n>` and report
`claude-review dispatched`.
When the Copilot check above found the access revoked, or no method produced
a Copilot event, the report says **"Copilot unavailable, review from Claude
only"**.

## Report

The PR URL, and the Copilot result from the timeline: `Copilot requested
(timeline event after <method>)`, the ignored sentence above, or `Copilot
skipped (base <branch>)`. Then the Claude review: `claude-review started
(<status>)` or `claude-review did not start`. One line each.
