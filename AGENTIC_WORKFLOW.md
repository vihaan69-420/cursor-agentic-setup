# Agentic Engineering Workflow (Cursor edition)

Adapted from Kun Chen's "L8 Principal's Agentic Engineering Workflow" video, mapped
to what is actually implementable inside Cursor. The mindset: act like a captain /
engineering director. Spend your time at the **start** (planning) and **end** (quality
bar) of a task; let agents own the middle so you can run work in parallel.

## 1. Memory (done)

Global preferences live in Cursor **User Rules** (Settings > Rules). Currently set:
- No em-dashes / concise writing
- Don't over-weight development cost in technical decisions
- Reproduce bugs end-to-end before fixing; prefer e2e over unit-only tests
- Prefer gh/git CLI over GitHub MCP; token-efficient tool output over JSON

Per-project memory goes in `AGENTS.md` at each repo root (see `AGENTS.template.md`).
Build it up organically by saving corrections as learnings.

## 2. Skills (progressive disclosure)

Skills load only their description until actually needed, so they save tokens vs
stuffing everything into AGENTS.md. You already have the `superpowers` plugin
(brainstorming, writing-plans, systematic-debugging, TDD, etc.) plus Cursor skills.

- Move conditional instructions (e.g. e2e test steps) out of AGENTS.md into a skill.
- Do NOT install random high-star skills from the internet: security risk + many
  measurably degrade performance. Popularity != quality.

## 3. Planning (replaces "Lavish")

- Custom skill **`plan-visually`**: builds an interactive Canvas artifact showing
  options + trade-offs you can react to, instead of a wall of text. Say "plan this"
  or "lavish".
- Under the hood it uses **Plan Mode** + the **Canvas** skill.

## 4. Single-agent execution + validation (replaces "No Mistakes")

- Custom skill **`validate-and-ship`**: one command that runs the full pipeline
  (branch → commit → capture intent → rebase → adversarial review → e2e test with
  recorded evidence → docs/lint → PR with risk level → babysit until merge). Say
  "ship it", "no mistakes", or "take this to a PR".
- Don't manually review every diff; that bottlenecks you. Hold the bar on high-risk
  changes; trust the pipeline on low-risk ones.
- It composes the built-ins: **Bugbot** (adversarial review), **security-review**
  (security pass), **babysit** (keep PR green).

## 5. Long-running tasks (replaces "gnhf")

- Use the **/loop** skill to run a prompt/skill on a recurring interval with a stop
  condition (e.g. "act like a new user, find the first usability problem, fix it,
  repeat").

## 6. Parallel work + orchestration (replaces "Treehouse" + "First Mate")

- Custom skill **`first-mate`**: hand it a batch of independent work; it decomposes
  into tasks, dispatches parallel subagents in isolated worktrees, runs
  `validate-and-ship` on each, and reports back a single status dashboard. Say
  "first mate" or "work on these in parallel".
- Under the hood: the **Task tool** (parallel subagents), **best-of-n-runner** /
  `using-git-worktrees` for isolation, `dispatching-parallel-agents`.

## 7. Voice input (optional, outside Cursor)

Talking is ~3x faster than typing. Use macOS dictation or a local Whisper app;
fall back to typing for URLs and file paths.

## Custom skills installed (personal, ~/.cursor/skills/)
- `plan-visually` - visual planning artifact (Lavish)
- `validate-and-ship` - first-pass code to merge-ready PR (No Mistakes)
- `first-mate` - parallel multi-agent orchestration (First Mate)

## Setup status
- [x] Global User Rules configured
- [x] `gh` CLI installed and authed (account: vihaan69-420)
- [x] Custom orchestration skills created
- [ ] `git init` any real project and drop in `AGENTS.md` from the template
- [ ] Extract long e2e/test instructions into per-project skills as they grow
