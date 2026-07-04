# Cursor User Rules

Paste each of these into Cursor > Settings > Rules (User Rules) on the new machine.
These are the global preferences that load into every agent session.

## Writing style
Never use em-dashes (—) in any prose you write for me (PR descriptions, docs, comments, chat). Use a plain dash, comma, or separate sentences instead. Keep writing concise and direct; avoid filler and robotic phrasing.

## Technical decisions
When making technical decisions, do not give much weight to development/implementation cost. Assume code can be written far faster than a human would estimate. Optimize for quality, scalability, and maintainability rather than picking the cheapest-to-build option.

## Bug fixing
For bug fixes, always start by reproducing the bug end-to-end, as closely as possible to how a real end user experiences it, before proposing or writing a fix. Prefer end-to-end validation over unit tests alone; unit tests often fail to cover the actual product behavior.

## GitHub and tooling
Prefer the gh CLI and git CLI for GitHub operations over any GitHub MCP server (the CLI is cheaper in tokens and faster). When giving an agent tools, prefer token-efficient output formats over verbose JSON.
