# Keyboard & Focus

## Tab Order

Tab order must follow visual/logical reading order. Test by pressing Tab repeatedly — does it make sense?

```html
<!-- Bad: tabindex messes up natural order -->
<button tabindex="3">First visually</button>
<button tabindex="1">Second visually</button>

<!-- Good: natural DOM order -->
<button>First visually</button>
<button>Second visually</button>
```

Remove from tab order only when visually hidden:
```html
<div hidden>Not reachable</div>
<div inert>Children not reachable</div>
```

## Focus Indicators

Never remove focus outlines. Restore them with `:focus-visible`:

```css
/* Never do this */
*:focus { outline: none; }

/* Good - custom but visible */
:focus-visible {
  outline: 2px solid #0066cc;
  outline-offset: 2px;
  border-radius: 2px;
}
```

Focus indicator must have 3:1 contrast against adjacent colors (WCAG 2.2).

## Focus Management in Modals/Dialogs

When a modal opens:
1. Move focus to the first interactive element (or the dialog itself)
2. Trap focus inside the modal while open
3. When closed, return focus to the trigger element

```jsx
function Modal({ isOpen, onClose, triggerRef }) {
  const firstFocusableRef = useRef(null);

  useEffect(() => {
    if (isOpen) {
      firstFocusableRef.current?.focus();
    }
  }, [isOpen]);

  // On close, return focus
  function handleClose() {
    onClose();
    triggerRef.current?.focus();
  }

  // Trap focus
  function handleKeyDown(e) {
    if (e.key === 'Escape') handleClose();
    // Tab trap logic here
  }
}
```

Use `inert` attribute on background content when modal is open:
```html
<main inert={modalIsOpen}>...</main>
```

## Keyboard Shortcuts for Common Patterns

| Pattern | Keys Required |
|---|---|
| Dialog/modal | Escape to close |
| Dropdown menu | Arrow keys to navigate, Escape to close |
| Tabs | Arrow keys to switch tabs |
| Combobox | Arrow keys, Enter to select, Escape to dismiss |
| Date picker | Arrow keys for days, Page Up/Down for months |

## Scroll Into View

When keyboard navigation moves focus off-screen, scroll it into view:

```jsx
element.scrollIntoView({ behavior: 'smooth', block: 'nearest' });
```
