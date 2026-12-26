# AGENTS.md

This repo is a single agent skill, `hk-written-chinese`, that rewrites Chinese into natural Hong Kong written Chinese. It is Markdown only: no build, no tests, no dependencies.

## Files

- `SKILL.md`: the skill. Its frontmatter `description` decides when agents load it.
- `references/hk-terms.md`: mainland/Taiwan to Hong Kong term tables, loaded only when needed.
- `README.md`: for users. Covers what it does, installation and usage.
- `CLAUDE.md`: imports this file. Edit `AGENTS.md`, not `CLAUDE.md`.

## Rules

- Keep `SKILL.md` at the repo root and `name: hk-written-chinese` unchanged. Install commands and paths depend on both.
- Write `SKILL.md`, `references/` and `README.md` in Hong Kong written Chinese, following the skill's own rules. Before finishing, check your text against the checklist in `SKILL.md`.
- The skill's core stance is to preserve meaning and change as little as possible. New rules must not encourage rewriting text that is already natural.
- Give each new rule a before/after example, and state when it does not apply.
- Put vocabulary in `references/hk-terms.md`, not `SKILL.md`. Note the contexts where a term should stay unchanged.
- Keep `SKILL.md` short; it is loaded in full every time the skill runs.
- Verify a tool's skills directory against its official docs before changing the README install table.
