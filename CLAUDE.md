# CLAUDE.md

A Claude Code skill (`/build-my-voice`, defined in `SKILL.md`) that mines the user's iMessages via an iMessage MCP server and generates a personalized writing-voice skill in `~/.claude/skills/<name>-voice/`.

Read `AGENTS.md` first; it is the canonical contributor guide (Cursor mirror: `.cursor/rules/skill.mdc`). Keep all three consistent when rules change.

## Stack
- Markdown only. No runtime code, package manifest, build, lint, or test tooling.
- Runs inside Claude Code; depends on an external iMessage MCP (e.g. jaredmoskowitz/imessage-mcp) and Full Disk Access for `~/Library/Messages/chat.db`. macOS only.

## Commands
- Install (as a user): `git clone https://github.com/jaredmoskowitz/write-like-you-skill.git ~/.claude/skills/write-like-you-skill`, then run `/build-my-voice` in Claude Code.
- No build/test/lint commands exist. Validation is manual: run `/build-my-voice` end to end, inspect the generated `SKILL.md` and `references/corpus.md` for privacy leaks, then draft a sample with the new voice skill.

## Layout
- `SKILL.md` – the skill itself (frontmatter `name: build-my-voice`); a strict 5-stage state machine: permissions → mining → analysis → review → generation.
- `templates/SKILL.md.template`, `templates/corpus.md.template` – shapes of the generated voice skill and corpus.
- `examples/README.md` – annotated good vs. bad output, fictional data only.
- `README.md` – user-facing install/usage. `AGENTS.md`, `.cursor/rules/skill.mdc` – agent guidance.

## Env vars
- None.

## Gotchas
- Privacy is the top constraint: strip phone numbers, reduce names to first names or roles, exclude medical/financial/intimate content. Never commit mined messages or generated voice skills to this repo.
- No network calls, telemetry, or remote logging, in the skill or in the templates it generates.
- Template structure and `SKILL.md` Stage 4 (generation, including its surface stub list) must stay in sync; adding a surface means editing both templates, Stage 4, and possibly the README's "Expanding to other surfaces".
- Don't reorder or skip stages; Stage 1 must STOP if iMessage access isn't working.
- Generated voice must avoid AI tells (em-dash tics, "It's worth noting", "I'd be happy to...", preamble, corporate filler).
- No LICENSE file exists.
