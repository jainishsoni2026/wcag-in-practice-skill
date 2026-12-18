# ARIA Patterns

## First Rule of ARIA

Use native HTML elements first. Only use ARIA when no native element exists.

```html
<!-- Don't do this -->
<div role="button" tabindex="0" onclick="...">Click</div>

<!-- Do this -->
<button onclick="...">Click</button>
```

## Common ARIA Attributes

| Attribute | Use |
|---|---|
| `aria-label` | Names element when no visible text label exists |
| `aria-labelledby` | Points to another element that names this one |
| `aria-describedby` | Points to element with additional description |
| `aria-hidden="true"` | Hides from AT (decorative elements, duplicates) |
| `aria-expanded` | State of disclosure widgets (menus, accordions) |
| `aria-selected` | Selection state (tabs, listboxes, grid cells) |
| `aria-pressed` | Toggle button state |
| `aria-invalid` | Form field error state |
| `aria-live` | Announce dynamic content updates |
| `aria-busy` | Content is loading |
| `aria-disabled` | Element is disabled (but remains in tab order) |
| `inert` | Remove element and descendants from accessibility tree |

## Disclosure Pattern (Accordion/Expand)

```html
<button
  aria-expanded="false"
  aria-controls="section-1-content"
  id="section-1-trigger"
>
  Section 1
</button>
<div
  id="section-1-content"
  role="region"
  aria-labelledby="section-1-trigger"
  hidden
>
  Content here
</div>
```

## Modal / Dialog

```html
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title"
  aria-describedby="dialog-description"
>
  <h2 id="dialog-title">Confirm Action</h2>
  <p id="dialog-description">This cannot be undone.</p>
  <button>Cancel</button>
  <button>Confirm</button>
</div>
```

## Live Regions

For dynamic content updates (search results, notifications, form feedback):

```html
<!-- Polite: waits for user to finish current task -->
<div aria-live="polite" aria-atomic="true">
  3 results found
</div>

<!-- Assertive: interrupts immediately (use sparingly) -->
<div role="alert">
  Error: Session expired
</div>
```

## Tab Component

```html
<div role="tablist" aria-label="Settings">
  <button role="tab" aria-selected="true" aria-controls="panel-1" id="tab-1">General</button>
  <button role="tab" aria-selected="false" aria-controls="panel-2" id="tab-2" tabindex="-1">Privacy</button>
</div>
<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">...</div>
<div role="tabpanel" id="panel-2" aria-labelledby="tab-2" hidden>...</div>
```

Keyboard: Arrow keys move between tabs. Enter/Space activate. Tab moves into panel.

## Navigation Menu with Submenu

```html
<nav aria-label="Main">
  <button aria-expanded="false" aria-haspopup="true">Products</button>
  <ul role="menu" aria-hidden="true">
    <li role="none"><a role="menuitem" href="/product-a">Product A</a></li>
  </ul>
</nav>
```

## What NOT to Do with ARIA

- Don't add `role="presentation"` or `aria-hidden` to focusable elements
- Don't use `aria-label` on non-interactive elements unless adding a role
- Don't use `aria-required` — use native `required` attribute
- Don't override semantic roles (e.g., `<button role="link">`)
- Don't use generic `aria-live="assertive"` for routine updates
