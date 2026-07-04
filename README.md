# Agentic Setup Export

A portable copy of the agentic engineering setup. Use this to move it to another
machine or share it.

## What's inside
- `skills/` - 3 custom Cursor skills: plan-visually, validate-and-ship, first-mate
- `rules.md` - the 4 global User Rules (paste into Cursor settings)
- `AGENTS.template.md` - project-memory template to copy into each repo
- `AGENTIC_WORKFLOW.md` - the full workflow guide

## Install on a new machine

1. **Skills** - copy them into your personal skills folder:
   ```bash
   cp -R skills/* ~/.cursor/skills/
   ```

2. **Rules** - open Cursor > Settings > Rules and paste each section from
   `rules.md` as a User Rule.

3. **gh CLI** - install and log in:
   ```bash
   brew install gh && gh auth login
   ```
   (Install Homebrew first if needed: https://brew.sh)

4. Done. Use trigger words: "plan this", "first mate", "ship it".
