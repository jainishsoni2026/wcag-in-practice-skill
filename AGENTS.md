# AGENTS.md

## What this is
A Claude skill (plain markdown) that gives any AI agent WCAG 2.1 and 2.2 AA knowledge: patterns, common mistakes and accessible fixes.

## Layout
- `SKILL.md`: the entry point (frontmatter `name` and `description`, then instructions and a map of the references).
- `references/*.md`: nine areas: structure, keyboard and focus, color and visual, forms, overlays and feedback, navigation patterns, controls and interaction, ARIA patterns, motion and media.

## Use it
- **Claude:** zip the folder contents as `wcag-in-practice.skill` (`zip -r wcag-in-practice.skill SKILL.md references`) and upload it in Claude settings, or copy it to `~/.claude/skills/wcag-in-practice/`.
- **Any other agent:** paste `SKILL.md` plus the relevant `references/` file into the agent's instructions.

## Rules
- Content must stay accurate to WCAG; cite the success criterion where it matters.
- No secrets or personal data. Related repos: `wcag-kit` (MCP server) and `wcaginpractice` (site).
