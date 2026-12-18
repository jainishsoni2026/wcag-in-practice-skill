# Controls & Interaction Patterns

Playground links: https://wcaginpractice.com/playground

---

## Icon Button (WCAG 4.1.2)

**Common mistake:** Icon-only button with no `aria-label` — screen readers announce only "button."

**Accessible pattern:**
```html
<!-- Option 1: aria-label -->
<button aria-label="Delete item">
  <TrashIcon aria-hidden="true" />
</button>

<!-- Option 2: visually hidden text -->
<button>
  <TrashIcon aria-hidden="true" />
  <span class="sr-only">Delete item</span>
</button>
```

Always `aria-hidden="true"` on the icon itself — the label is on the button, not the SVG.

Playground: https://wcaginpractice.com/playground#button

---

## Carousel (WCAG 2.1.1)

**Common mistake:** Auto-rotating carousel with div controls — cannot pause, Tab skips controls, slide changes are silent.

**Accessible pattern:**
```html
<section aria-label="Featured products" aria-roledescription="carousel">
  <!-- Pause control FIRST -->
  <button aria-label="Pause slideshow">⏸</button>
  
  <div aria-live="off">  <!-- off while playing, polite when paused -->
    <div role="group" aria-label="Slide 1 of 4" aria-roledescription="slide">
      <!-- Slide content -->
    </div>
  </div>
  
  <button aria-label="Previous slide">←</button>
  <button aria-label="Next slide">→</button>
  
  <!-- Dot indicators -->
  <button aria-label="Slide 1" aria-pressed="true"></button>
  <button aria-label="Slide 2" aria-pressed="false"></button>
</section>
```

- Pause button must come first in tab order
- `aria-live="off"` while auto-playing (too noisy), `"polite"` when paused
- Each slide labeled with position ("Slide 1 of 4")

Playground: https://wcaginpractice.com/playground#carousel

---

## Progress Indicator (WCAG 4.1.3)

**Common mistake:** Styled div progress bar, color-only current step, no live region when steps advance.

**Accessible pattern:**
```html
<!-- Progress bar -->
<div
  role="progressbar"
  aria-valuenow="60"
  aria-valuemin="0"
  aria-valuemax="100"
  aria-label="Upload progress"
>
  60%
</div>

<!-- Step indicator -->
<ol aria-label="Checkout steps">
  <li aria-current="step">Shipping</li>
  <li>Payment</li>
  <li>Review</li>
</ol>

<!-- Announce step changes -->
<div aria-live="polite">Step 2 of 3: Payment</div>
```

Playground: https://wcaginpractice.com/playground#progress

---

## Drag and Drop (WCAG 2.5.7)

WCAG 2.5.7 (2.2): All drag operations must have a pointer-alternative (click/keyboard equivalent).

**Common mistake:** HTML draggable cards with no keyboard Move control — keyboard users cannot reorder at all.

**Accessible pattern:**
```html
<!-- Each draggable item needs a keyboard-operable Move control -->
<div draggable="true" aria-roledescription="draggable item">
  Task name
  <button aria-label="Move 'Task name' to another column">Move</button>
</div>

<!-- Announce moves -->
<div aria-live="polite" aria-atomic="true">
  Task moved to In Progress column
</div>
```

- Keep drag-and-drop for pointer users
- Add explicit Move button/menu as keyboard equivalent
- Announce every move via live region
- Screen reader users shouldn't need to use drag at all

Playground: https://wcaginpractice.com/playground#dragdrop

---

## Infinite Scroll / Load More (WCAG 4.1.3)

**Common mistake:** Silent DOM appends on scroll, no loading indicator, no way for keyboard users to load new items.

**Accessible pattern:**
```html
<!-- Prefer "Load more" button over automatic scroll -->
<ul aria-label="Search results" aria-busy="false">
  <!-- items -->
</ul>

<button aria-label="Load more results (showing 20 of 47)">
  Load more
</button>

<!-- Status announcements -->
<div aria-live="polite">
  Loading more results...
</div>
<div aria-live="polite">
  20 more results loaded. Now showing 40 of 47.
</div>
```

If using automatic infinite scroll:
- Still provide a keyboard-operable Load More as fallback
- Set `aria-busy="true"` on the list while loading
- Announce load completion and end of results
- Keep focus stable (don't move focus on load)

Playground: https://wcaginpractice.com/playground#infinitescroll

---

## Search (WCAG 4.1.2)

**Common mistake:** Placeholder-only input, icon button with no name, div results, no announcement for result counts.

**Accessible pattern:**
```html
<search> <!-- or role="search" in older HTML -->
  <label for="site-search">Search</label>
  <input
    id="site-search"
    type="search"
    aria-controls="search-results"
    aria-autocomplete="list"
    aria-expanded="false"
  />
  <button aria-label="Submit search">
    <SearchIcon aria-hidden="true" />
  </button>
</search>

<ul id="search-results" role="listbox" aria-label="Search suggestions">
  <li role="option">Result 1</li>
</ul>

<!-- Result count -->
<div aria-live="polite">5 results for "modal"</div>
```

Playground: https://wcaginpractice.com/playground#search
