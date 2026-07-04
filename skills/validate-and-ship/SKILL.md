---
name: validate-and-ship
description: >-
  Take first-pass agent code all the way to a clean, reviewed pull request
  without the human reviewing every diff. Use when a change is implemented and
  the user says "ship it", "validate and ship", "no mistakes", "take this to a
  PR", or when finishing a coding task that should end in a merge-ready PR.
disable-model-invocation: true
---

# Validate and Ship

A validation pipeline (inspired by the "No Mistakes" workflow) that turns
first-pass code into a merge-ready PR. The goal: the human holds the quality bar
on high-risk changes only, and trusts the pipeline for low-risk ones. Do NOT ask
the human to review every diff.

## When to run

Run this when implementation is done and the change should become a PR. Works in
the current repo. If a long task is already running in this directory, create an
isolated worktree first (see `using-git-worktrees` skill or `best-of-n-runner`).

## Pipeline

Copy this checklist and work through it in order:

```
- [ ] 1. Branch + commit
- [ ] 2. Capture intent
- [ ] 3. Rebase on latest main + resolve conflicts
- [ ] 4. Adversarial review (fresh context)
- [ ] 5. End-to-end test with recorded evidence
- [ ] 6. Docs + lint
- [ ] 7. Push + open PR (with intent, changes, evidence, risk level)
- [ ] 8. Babysit until merge-ready
```

**1. Branch + commit.** If on the default branch, create a descriptive feature
branch. Commit the current work with a clear message (no em-dashes).

**2. Capture intent.** Before touching anything else, write down the *real* intent
behind the change in one short paragraph, inferred from the session/user request.
This drives the review and testing steps and the PR body.

**3. Rebase.** `git fetch origin` then rebase the branch on the latest default
branch. Resolve merge conflicts now, up front, not at PR time.

**4. Adversarial review.** Launch the `review-bugbot` subagent (and
`review-security` if the change touches auth, secrets, input handling, or
network) on the branch changes in a fresh context. Self-correct obvious issues.
Escalate ambiguous product decisions to the human, do not guess.

**5. End-to-end test.** Test against the intent from step 2 the way a real user
experiences it (not unit-tests-only). Record concrete evidence: a screenshot,
a short screen capture, a log excerpt, or command output that proves it works.
Save evidence to reference in the PR.

**6. Docs + lint.** Update any docs/README affected by the change. Run the
project's linter/formatter and fix issues before pushing.

**7. Open PR.** Use `gh` (never a GitHub MCP server). PR body must include:
- **Intent**: what this change is for (from step 2)
- **Changes**: what changed
- **Testing**: how it was validated + link/embed the evidence
- **Risk**: low / medium / high, with one line of reasoning

Example:
```bash
gh pr create --title "..." --body "$(cat <<'EOF'
## Intent
...
## Changes
...
## Testing
...
## Risk
low - isolated UI copy change, covered by e2e screenshot above
EOF
)"
```

**8. Babysit.** Use the `babysit` skill to keep the PR merge-ready: resolve new
conflicts, fix failing CI, and triage review comments in a loop until green.

## Human handoff

When the pipeline is green, tell the human: the PR link, the risk level, and the
one-line evidence summary. For low-risk changes, explicitly say a deep diff review
is likely unnecessary. For medium/high-risk, point them at the specific files or
decisions worth their attention.
