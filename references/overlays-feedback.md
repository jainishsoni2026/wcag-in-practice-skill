# Overlays & Feedback Patterns

Playground links: https://wcaginpractice.com/playground

---

## Modal / Dialog (WCAG 2.1.2)

**Common mistake:** No focus trap or `role="dialog"` — Tab escapes behind the modal, Escape does nothing.

**Accessible pattern:**
```html
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title"
  aria-describedby="dialog-desc"
>
  <h2 id="dialog-title">Confirm action</h2>
  <p id="dialog-desc">This cannot be undone.</p>
  <button>Cancel</button>
  <button>Confirm</button>
</div>
```

Rules:
- Move focus to first interactive element on open
- Trap focus inside while open (`inert` on background content is the cleanest approach)
- Escape closes and returns focus to the trigger
- Use Radix/Shadcn Dialog — it handles all of this correctly

```js
// Return focus on close
function handleClose() {
  onClose();
  triggerRef.current?.focus();
}
```

Playground: https://wcaginpractice.com/playground#modal

---

## Alert Dialog (WCAG 2.1.2)

For destructive confirmations — same as modal but with stricter semantics.

**Common mistake:** Generic `role="dialog"`, focus on the destructive button, Escape that confirms the harm.

**Accessible pattern:**
```html
<div
  role="alertdialog"
  aria-modal="true"
  aria-labelledby="alert-title"
  aria-describedby="alert-desc"
>
  <h2 id="alert-title">Delete item?</h2>
  <p id="alert-desc">This action cannot be undone.</p>
  <button autofocus>Cancel</button>  <!-- Safe default focus -->
  <button>Delete</button>
</div>
```

- `role="alertdialog"` (not `dialog`) — announces immediately to screen readers
- Focus Cancel first, not the destructive action
- Escape = Cancel, never Confirm

Playground: https://wcaginpractice.com/playground#alertdialog

---

## Tooltip (WCAG 1.4.13)

**Common mistake:** Tooltip on `mouseenter` only, no Escape to dismiss, disappears when pointer moves over it.

WCAG 1.4.13 requires tooltips to be: hoverable, dismissible (Escape), and persistent.

**Accessible pattern:**
```html
<!-- Button with accessible name + supplementary tooltip -->
<button aria-label="Delete item" aria-describedby="tooltip-1">
  <TrashIcon aria-hidden="true" />
</button>
<div role="tooltip" id="tooltip-1">
  Permanently removes item from your account
</div>
```

- Show on both `focus` and `hover`
- Escape dismisses without moving focus
- Tooltip stays visible when pointer moves over it
- Don't put interactive content inside tooltips

Playground: https://wcaginpractice.com/playground#tooltip

---

## Toast / Alert (WCAG 4.1.3)

**Common mistake:** Visual toast only — no live region, screen readers stay silent.

**Accessible pattern:**
```html
<!-- Polite: doesn't interrupt current task -->
<div aria-live="polite" aria-atomic="true">
  File saved successfully
</div>

<!-- For urgent errors -->
<div role="alert">
  Session expired. Please sign in again.
</div>
```

- `aria-live="polite"` for success/info
- `role="alert"` (assertive) for errors only — use sparingly
- Include a dismiss button if toast persists
- Don't rely on auto-dismiss alone for important messages

Playground: https://wcaginpractice.com/playground#toast

---

## Skeleton / Loading State (WCAG 4.1.3)

**Common mistake:** Silent skeleton divs, unlabelled spinners, no announcement when content loads.

**Accessible pattern:**
```html
<div aria-live="polite" aria-busy="true" aria-label="Loading results">
  <!-- Skeleton placeholders, hidden from AT -->
  <div aria-hidden="true" class="skeleton-row"></div>
  <div aria-hidden="true" class="skeleton-row"></div>
</div>

<!-- When loaded, update aria-busy and swap content -->
<div aria-live="polite" aria-busy="false">
  <!-- Real content -->
</div>
```

- `aria-hidden="true"` on skeleton shapes (decorative)
- `aria-busy="true"` on the container while loading
- Announce completion via the live region
- Label spinners: `<div role="status" aria-label="Loading...">` 

Playground: https://wcaginpractice.com/playground#skeleton
