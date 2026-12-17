# Layers

Sixteen layers every feature crosses. The master plan carries one line per
layer: a decision for this feature, or `n/a` with the reason. Done means every
line shipped, not that the screen looks like the mockup. The default in each
layer is the option with the least code that is still correct at the boundary.

This file is generic. Project rules (product language, tone, forbidden
words, tenant field names, brand constants) live in the code repo's CLAUDE.md
and the project's foundation doc, and every layer below defers to them.

Use: while drafting `00-master.md`, walk the list top to bottom against the
feature and write the decision into the `## Layers` table. A layer that needs
its own slice becomes one. Implementers and reviewers read the same table.

## 1. Data model

- Constraints live in the database: not null, foreign keys, unique, check. App
  code never re-implements what a constraint enforces.
- Indexes exist for the queries this feature writes, and for no others.
- Models follow the repo's conventions for soft delete (`deletedAt`) and an
  extensible JSON column where it has them; reads filter soft-deleted rows.
- Rows that belong to a person or a tenant carry the owner id and the tenant
  scope the repo defines.
- Sensitive content goes through the repo's encryption helper, one key per
  owner, when the repo has one.
- One committed migration; a destructive step carries a note saying why.

Default: one table per aggregate, JSON only for data nobody queries.

## 2. Server layer

- One query module per aggregate; every query takes its scope (user, tenant)
  as an argument and applies it.
- No N+1: lists load relations in the same query or one batched query.
- Lists paginate. Multi-row writes run in a transaction.
- Server actions parse input with a schema at the boundary, check role and
  ownership inside the action, and return a typed result, never a thrown string.
- Anything that sends a message, calls a model or costs money has a rate limit
  and is idempotent under retry.

Default: logic lives where the project's foundation doc puts it (a separate API
service or the framework's server layer), never in components; when the
foundation doc is silent, ask, do not assume.

## 3. Rendering and caching

- Each surface is classified: static, cached with a tag and a lifetime, or
  dynamic under Suspense.
- Personal data never enters a shared cache. Public content invalidates by tag
  on publish.
- External feeds are cached with a lifetime and serve stale data with a
  timestamp when the source fails.

Default: cache the public, stream the personal.

## 4. Performance

- Server components by default; `'use client'` only where the user interacts.
- No request waterfalls: independent loads run in parallel; slow parts stream.
- Model answers stream. Images through the framework's image component; fonts
  subset and preloaded.
- A new dependency is weighed against what is installed; the bundle is checked
  when one lands.

Default: fewer round trips beats a faster round trip.

## 5. UI

- Tokens and shared components only; no colour, radius or font outside the
  design system the repo names.
- Every async surface has loading, empty, error and success states, each with a
  next action.
- Mobile first at 360 px; touch targets 44 px; the body never scrolls sideways.
- Numbers and dates format through `Intl` with the product locale.

Default: one shared component extended by props over a local variant.

## 6. UX

- Forms validate inline, keep the input on error, block double submit, confirm
  destructive actions, and offer undo where it is cheap.
- Feedback is immediate (pending state); progress shows for anything over a
  second.
- Content the product vouches for and content it only relays carry a visible
  distinction; disclaimers appear where the project's rules require them.
- The honest state exists: "I am not sure" beats a confident wrong answer.
- No dead ends: every state has a way forward and a way back.

Default: progressive disclosure; one thing per step.

## 7. Accessibility

- Semantic HTML: headings in order, landmarks, lists, buttons that are buttons.
- Every input has a label; an error is tied to its field.
- Focus moves on route and dialog change and returns on close; async results
  announce through a live region.
- Contrast holds AA; motion respects `prefers-reduced-motion`.
- The keyboard alone completes every flow; the smoke test runs axe.

Default: a Radix-based component over a hand-rolled one.

## 8. Errors and resilience

- An error boundary wraps every widget and table so one failure cannot take the
  page down; `error.tsx` and `not-found.tsx` exist per route group.
- Calls to models and external feeds have a timeout and bounded retry with
  backoff; failure degrades to last known data with a timestamp.
- No silent catch: a caught error is handled with a user-facing message in the
  product language or rethrown, and its cause is logged.

Default: loud in logs, gentle in the UI.

## 9. Security

- Authorization runs inside every action and query: role, ownership, tenant.
- Input is validated; output is encoded by React; raw HTML only through a
  sanitizer with a reason.
- Cookies are httpOnly, secure, sameSite; secrets come from env and never reach
  the client bundle or logs.
- Security headers are set; sensitive actions write an append-only audit row.
- A new package is reviewed for maintenance and footprint before it lands.

Default: the framework's guard over a custom one.

## 10. Privacy (GDPR)

- Each stored field has a stated reason; what is not needed is not stored.
- Each table has a retention rule and the job or query that enforces it.
- A person can export and delete their data; consents are stored with a
  timestamp and a version.
- Content typed into public tools is processed and forgotten unless the user
  chose to keep it.
- No third-party script on a page where a person types sensitive text;
  analytics count events, not people.

Default: pseudonymous ids in logs and analytics, never content.

## 11. Observability

- Server-side error capture with a request id on every error.
- Structured logs without personal content.
- Every model call logs model, latency, tokens and cost; a spend cap exists and
  switches down, never off.
- Event counts feed product analytics; an alert fires on error rate and on the
  spend cap.

Default: one tool, server-side only.

## 12. Tests

Test first, only for crucial logic:

- pure rules with money, legal or safety consequences: pricing, deadlines,
  eligibility, safety triggers, aggregation floors;
- permission checks: one denial per role boundary;
- contracts: schemas a model or a client must satisfy;
- anything cryptographic: a round trip.

Then:

- one integration test per server action: the happy path and one authorization
  denial, against a real local database;
- one end-to-end smoke per critical flow, with axe;
- the eval set runs whenever a prompt changes, if the project has one.

Nothing else. No snapshot tests, no tests of the framework, no mocks of our own
modules. The test-first part goes one behaviour, then its code.

Input variants are rows of one `it.each`, never separate blocks. A predicate is
tested where it lives; schemas that wrap it, re-exports and endpoints do not
repeat its cases. A shared controller or guard is tested once, in its package.
Never test the library. A review comment asking for a test is answered with
this section, not implemented, unless the case is a regression of a shipped bug.
If the repo has a test-count ceiling, it is a fixed budget: the run never raises
it. `Tests first` lists what the slice adds and what it removes or merges in
exchange, so the balance is zero.

Default: a test that survives a refactor over a test that mirrors the code.

## 13. Ops

- Every new env var is in `.env.example`, in the build tool's env allowlist, and
  in the manual steps.
- Migrations run in CI; nobody types them against production.
- Nothing unfinished is visible: a run ships complete or stays on the branch.
- Rollback is a redeploy; backups exist and a restore has been tried once.

Default: platform feature over custom infrastructure.

## 14. Content and legal

- Copy follows the repo's content rules in CLAUDE.md and passes its content
  linter when there is one.
- Brand, legal-entity and named-person literals come from the repo's shared
  constants, never inline.
- The product language only; formatting through `Intl`; strings live next to
  the component.

Default: fewer words.

## 15. Docs

- Decisions taken alone are listed in the wrap-up with how to reverse them.
- Manual steps go to the project's manual-steps location.
- A change to a durable decision updates the foundation doc.

Default: one paragraph in the right file over a new file.

## 16. Cost

- Every paid call, cron, queue, retry loop and public endpoint the feature adds
  is named, with its normal monthly cost and its worst case if it loops or is
  abused. The project's cost-guard checklist, when it has one, is walked for
  the change.
- A paid call goes through the project's one counter or budget, has a timeout,
  an explicit retry count and a ceiling that stops it, not one that only warns.
- A public endpoint that triggers paid work has a per-IP limit, a daily budget
  in shared storage and a bot check; in-memory limits do not count.
- A loop has backoff, a bounded attempt count and no overlap; every Redis key
  has a TTL; logs go through the project's log budget guard, when it has one,
  and never print a raw error object.
- Infrastructure limits (instances, concurrency, timeouts, budgets, alerts,
  quotas) live in infrastructure as code (Terraform or similar), not in a
  console.

Default: the existing budget, counter or guard over a new one; no cost line
means `n/a` with the reason, never an empty cell.
