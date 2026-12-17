# Mockup gate

Applies whenever the deliverable is something to **look at and react to**:
mockups, wireframes, designs, "show me options". The user is not
absent for this run; they are its point.

**The run ends at the mockups.** No branch review, no PR, no Copilot, no
`manual-steps.md`: all of that belongs to something that is not about to change
shape on the user's next message.

Order:

1. Recon research (phase 1), grill (phase 2), resolution research (phase 3)
   aimed at the direction the answers picked.
2. Plan the mockups as phases 4 to 7 describe and dispatch them through
   `orchestrate` with `Mockups: yes` in the brief: the conductor runs
   implementers and the done gate only, no review, tester, PR or merge.
   Approval authorises the mockups and the commits carrying them, nothing
   downstream.
3. **Stop and report** within the `wrap-up` limits: what to open and where,
   the decisions waiting on the user, and what you would pick, one line each.
   Then wait.

**Mockups are cheap or they are not mockups.** For mockup slices only:

- Three verify steps, never more: it opens, the console is clean, one
  screenshot.
- No axe, keyboard traversal, contrast measurement, screenshot diffing or
  content-rule greps per slice: the mockup is rewritten in the real framework,
  where accessibility is done again anyway.
- One slice per file unless files genuinely share context.
- The rigour stays in the done gate, where it pays: on the measured run the
  gate caught every real defect while nine-step agent checks reported nothing.

For code the agent verifies and the parent confirms; for mockups the agent
ships and the parent judges.

**Iterate**, one to three rounds: take the feedback, dispatch the changes,
report, stop. Never creep into review or a PR because a round felt small. When
the user says the mockups are settled, the build is a **separate run** with its
own gate. An approved mockup plan approves mockups, not the implementation.
