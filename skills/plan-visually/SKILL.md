---
name: plan-visually
description: >-
  Plan a feature or change by producing an interactive visual artifact instead
  of a wall of text, so the human can see options and give targeted feedback.
  Use before implementing anything non-trivial or with multiple approaches, or
  when the user says "plan this", "show me options", "let's discuss the design",
  or "lavish".
disable-model-invocation: true
---

# Plan Visually

Replaces the "wall of text in the terminal" planning experience with a visual,
reviewable artifact (inspired by the "Lavish" editor). The human should be able
to see each option laid out and comment on specific parts rather than reading
prose.

## Workflow

1. **Explore silently.** Investigate the codebase enough to propose 2-3 real
   options. Do not dump this exploration as prose to the human.

2. **Build a Canvas.** Create a `.canvas.tsx` artifact (read and follow the
   `canvas` skill) that visually lays out:
   - each option as a card with a short name and a preview/mock of the result
   - trade-offs per option (pros/cons, effort, risk)
   - open decisions the human needs to make, as explicit choices
   Match the current project's design system where relevant so mocks look real.

3. **Get targeted feedback.** Let the human react to specific options/parts
   rather than re-reading everything. Capture their decisions.

4. **Write the plan.** Once decisions are made, follow the `writing-plans` skill
   to record the agreed approach as an implementation plan.

5. **Hand off.** Implement directly, or dispatch via `first-mate` / execute via
   `executing-plans`, then finish with `validate-and-ship`.

## Notes

- If a Canvas is overkill (tiny change), fall back to Plan Mode + a short plan.
- Spend real time here: planning at the start is where you shape quality, and it
  lets the middle of the task run autonomously.
