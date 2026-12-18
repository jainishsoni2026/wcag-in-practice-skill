# Navigation Patterns

Playground links: https://wcaginpractice.com/playground

---

## Navigation Menu (WCAG 2.4.1)

**Common mistake:** Div-based nav items — not focusable, no landmark, no skip link.

**Accessible pattern:**
```html
<a href="#main-content" class="skip-link">Skip to main content</a>

<nav aria-label="Main navigation">
  <a href="/" aria-current="page">Home</a>
  <a href="/about">About</a>
  <a href="/contact">Contact</a>
</nav>

<main id="main-content">...</main>
```

- Real `<nav>` landmark
- Real `<a>` links (not divs)
- `aria-current="page"` on current page link
- Skip link as first focusable element on the page

Playground: https://wcaginpractice.com/playground#navigation

---

## Dropdown Menu (WCAG 2.1.1)

**Common mistake:** Div-based trigger — Tab skips it, screen readers announce only "group."

**Accessible pattern:**
```html
<button aria-haspopup="listbox" aria-expanded="false" aria-controls="menu-list">
  Options
</button>
<ul id="menu-list" role="listbox" aria-label="Options">
  <li role="option" tabindex="-1">Edit</li>
  <li role="option" tabindex="-1">Duplicate</li>
  <li role="option" tabindex="-1">Delete</li>
</ul>
```

Keyboard:
- Enter/Space opens menu
- Arrow keys navigate options
- Escape closes and returns focus to trigger
- Tab closes menu (don't trap focus in menus)

Playground: https://wcaginpractice.com/playground#dropdown

---

## Tabs (WCAG 2.1.1)

**Common mistake:** Div tabs with color-only selection — not focusable, arrow keys do nothing.

**Accessible pattern:**
```html
<div role="tablist" aria-label="Account settings">
  <button role="tab" aria-selected="true" aria-controls="panel-general" id="tab-general">
    General
  </button>
  <button role="tab" aria-selected="false" aria-controls="panel-privacy" id="tab-privacy" tabindex="-1">
    Privacy
  </button>
</div>

<div role="tabpanel" id="panel-general" aria-labelledby="tab-general">
  General content
</div>
<div role="tabpanel" id="panel-privacy" aria-labelledby="tab-privacy" hidden>
  Privacy content
</div>
```

Keyboard:
- Tab moves into the tablist, then into the active panel
- Arrow keys move between tabs (roving tabindex — only selected tab has `tabindex="0"`)
- Home/End jump to first/last tab

Playground: https://wcaginpractice.com/playground#tabs

---

## Accordion (WCAG 4.1.2)

**Common mistake:** Div trigger with `display:none` panel — not keyboard focusable, content hidden from screen readers.

**Accessible pattern:**
```html
<button
  aria-expanded="false"
  aria-controls="section-1"
  id="accordion-trigger-1"
>
  Shipping information
</button>
<div
  id="section-1"
  role="region"
  aria-labelledby="accordion-trigger-1"
  hidden
>
  Content here — use hidden attribute, not display:none, to allow animation
</div>
```

- Use `hidden` attribute (not `display:none`) so animation libraries can work with it
- `role="region"` on panels with more than ~6 items (otherwise omit to reduce noise)
- Each trigger is a `<button>`, never a heading with a click handler

Playground: https://wcaginpractice.com/playground#accordion

---

## Breadcrumb (WCAG 2.4.8)

**Common mistake:** Div-based trail with inline `›` characters, no `aria-current`.

**Accessible pattern:**
```html
<nav aria-label="Breadcrumb">
  <ol>
    <li><a href="/">Home</a></li>
    <li><a href="/products">Products</a></li>
    <li><span aria-current="page">Keyboard</span></li>
  </ol>
</nav>
```

- `<ol>` conveys ordered structure to screen readers
- Separators via CSS `::before` content or `aria-hidden="true"` span — never inline text that gets read aloud
- `aria-current="page"` on the current location (not a link)

Playground: https://wcaginpractice.com/playground#breadcrumb

---

## Pagination (WCAG 2.4.1)

**Common mistake:** Div page numbers, color-only current page, Tab skips controls.

**Accessible pattern:**
```html
<nav aria-label="Search results pages">
  <button aria-label="Previous page">←</button>
  <button aria-label="Page 1">1</button>
  <button aria-label="Page 2, current page" aria-current="page">2</button>
  <button aria-label="Page 3">3</button>
  <button aria-label="Next page">→</button>
</nav>

<!-- Announce page change -->
<div aria-live="polite" aria-atomic="true">
  Showing results 11–20 of 47
</div>
```

Playground: https://wcaginpractice.com/playground#pagination

---

## Focus Management on Route Change (WCAG 2.4.3)

**Common mistake (SPAs):** Focus stays on nav link after route change — screen reader users are left behind.

**Accessible pattern:**
```jsx
// On route change, move focus to the new page heading
useEffect(() => {
  const heading = document.querySelector('h1');
  if (heading) {
    heading.setAttribute('tabindex', '-1');
    heading.focus();
  }
  
  // Announce page change
  liveRegion.textContent = `Navigated to ${pageTitle}`;
}, [pathname]);
```

Playground: https://wcaginpractice.com/playground#focus
