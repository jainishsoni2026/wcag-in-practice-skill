---
name: wcag-in-practice
description: >
  Accessibility skill powered by wcaginpractice.com, wcag-kit (MCP server), and
  WCAG Lens (VS Code extension). Use this skill for ANY of the following:
  reviewing UI components for WCAG violations, implementing accessible HTML/JSX,
  auditing color contrast, fixing keyboard navigation, applying ARIA patterns,
  making forms accessible, handling reduced motion, or answering any WCAG 2.1
  or 2.2 question. Also use when helping someone set up wcag-kit in Cursor,
  Claude Desktop, or other MCP-compatible editors, or install WCAG Lens in VS
  Code. Triggers on: WCAG, accessibility, a11y, aria, screen reader, keyboard
  nav, color contrast, focus, tab order, skip links, alt text, semantic HTML,
  accessible forms, reduced motion, prefers-reduced-motion, Section 508, AODA,
  EN 301 549, wcag-kit, wcag-lens, wcaginpractice, MCP accessibility,
  accessible components, or any mention of disabled users or assistive
  technology.
---

# WCAG in Practice

Built by Jainish Soni (CPACC Certified, May 2026) · https://wcaginpractice.com

**Core philosophy:** Show what breaks, who it affects, and how to fix it —
with copy-ready code. Not just rules, but real patterns.

---

## The Ecosystem

Three tools, one shared rule set:

| Tool | What it does | Install |
|---|---|---|
| **wcaginpractice.com** | 27+ interactive broken-vs-fixed patterns, page checker, playground | Free, no install |
| **wcag-kit** | MCP server — WCAG knowledge inside Cursor, Claude Desktop, any MCP editor | `npx wcag-kit` |
| **WCAG Lens** | VS Code extension — real-time red underlines as you type | VS Code Marketplace |

**The workflow:** Lens flags it in your editor. wcag-kit explains it in your AI assistant. The playground shows it working correctly.

---

## Setup: wcag-kit MCP

Add to your MCP config and restart your editor:

```json
{
  "mcpServers": {
    "wcag-kit": {
      "command": "npx",
      "args": ["wcag-kit"]
    }
  }
}
```

Config file locations:
- **Cursor:** `~/.cursor/mcp.json`
- **Claude Desktop:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Other editors:** check your editor's MCP documentation

Once installed, ask plain-English questions: *"I'm building a modal — any accessibility concerns?"*

---

## Setup: WCAG Lens (VS Code)

Install from the marketplace:
`Ctrl+P` → paste → `ext install jainishsoni.wcag-lens`

Or search "WCAG Lens" in the Extensions panel.

**What it catches (25+ rules, WCAG 2.1 and 2.2 AA):**
- Missing alt text on images (1.1.1)
- Inputs without labels (1.3.1)
- Non-descriptive link text like "click here" (2.4.6)
- Missing `lang` attribute on `<html>` (3.1.1)
- Autoplay on video or audio (1.4.2)
- `<div>` used as button without keyboard support (4.1.2)
- Positive `tabindex` values breaking tab order (2.4.3)
- `aria-hidden` on focusable elements (4.1.2)
- Empty buttons and links (4.1.2, 2.4.4)
- ARIA misuse — invalid roles, missing states, empty attributes

Violations appear as red underlines. Hover for the WCAG rule number, plain-English explanation, and a specific fix.

---

## Quick Decision: Which Reference to Read

```
Reviewing a component?
├── Form or input → accessible-forms.md
├── Navigation, tabs, accordion → navigation-patterns.md
├── Modal, toast, tooltip → overlays-feedback.md
└── Drag/drop, carousel, progress → controls-interaction.md

Checking visual design?
└── color-visual.md

Checking keyboard or focus behavior?
└── keyboard-focus.md

Checking animations or video?
└── motion-media.md

Starting from scratch on a page?
└── structure.md (headings, landmarks, skip links first)
```

---

## Reference Files

| File | Covers |
|---|---|
| [structure.md](references/structure.md) | Headings, landmarks, skip links, images, links vs buttons |
| [keyboard-focus.md](references/keyboard-focus.md) | Tab order, focus indicators, focus traps, scroll into view |
| [color-visual.md](references/color-visual.md) | Contrast ratios, color-only information, text sizing, reflow |
| [accessible-forms.md](references/accessible-forms.md) | Labels, errors, required fields, autocomplete, grouping |
| [overlays-feedback.md](references/overlays-feedback.md) | Modals, toasts, tooltips, skeletons, alert dialogs |
| [navigation-patterns.md](references/navigation-patterns.md) | Nav menus, tabs, accordions, breadcrumbs, pagination |
| [controls-interaction.md](references/controls-interaction.md) | Carousels, drag/drop, progress indicators, infinite scroll |
| [aria-patterns.md](references/aria-patterns.md) | ARIA roles, labels, live regions, common patterns |
| [motion-media.md](references/motion-media.md) | prefers-reduced-motion, video, autoplay, captions |

---

## WCAG Principles (Quick Reference)

| Principle | Means |
|---|---|
| **Perceivable** | All content can be perceived (contrast, alt text, captions) |
| **Operable** | All UI can be operated (keyboard, no seizure triggers) |
| **Understandable** | UI and content are clear (labels, errors, consistent nav) |
| **Robust** | Works with assistive tech (valid HTML, correct ARIA) |

Target: **WCAG 2.1 AA** for most products. WCAG 2.2 AA adds 9 new criteria — check [wcaginpractice.com/learn/wcag-22](https://wcaginpractice.com/learn/wcag-22) for what changed.

---

## Common Mistakes to Catch

| Mistake | Fix |
|---|---|
| `<div onClick>` instead of `<button>` | Use semantic `<button>` |
| Icon button with no label | Add `aria-label` |
| Placeholder as only label | Add visible `<label>` |
| Color alone conveys meaning | Add icon, pattern, or text |
| Focus outline removed | Restore with `:focus-visible` |
| Modal doesn't trap focus | Implement focus trap on open |
| Animation ignores reduced motion | Add `prefers-reduced-motion` query |
| Form error not associated | Use `aria-describedby` on input |
| Heading levels skipped (h1 → h3) | Fix heading hierarchy |
| Missing skip link | Add "Skip to main content" |
| `aria-hidden` on focusable element | Remove aria-hidden or make unfocusable |
| Positive `tabindex` | Remove or set to 0 |

---

## Links

- Playground: https://wcaginpractice.com/playground
- Page checker: https://wcaginpractice.com/page-checker
- Dev tools guide: https://wcaginpractice.com/devtools
- wcag-kit on npm: https://www.npmjs.com/package/wcag-kit
- wcag-kit on GitHub: https://github.com/jainishsoni2026/wcag-kit
- WCAG Lens on Marketplace: https://marketplace.visualstudio.com/items?itemName=jainishsoni.wcag-lens
- Suggest a pattern: https://wcaginpractice.com/contribute
- WCAG 2.2 docs: https://www.w3.org/WAI/WCAG22/
