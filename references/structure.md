# Semantic Structure

## Heading Hierarchy

One `<h1>` per page. Do not skip levels.

```html
<!-- Good -->
<h1>Page Title</h1>
  <h2>Section</h2>
    <h3>Subsection</h3>

<!-- Bad - skips h2 -->
<h1>Page Title</h1>
  <h3>Subsection</h3>
```

## Landmark Regions

Use HTML5 landmarks so screen reader users can navigate by region:

```html
<header>      <!-- site header -->
<nav>         <!-- navigation -->
<main>        <!-- primary content, one per page -->
<aside>       <!-- supplementary content -->
<footer>      <!-- site footer -->
```

Label multiple nav/aside elements:
```html
<nav aria-label="Main navigation">
<nav aria-label="Breadcrumb">
```

## Skip Links

Always include a skip-to-main-content link as the first focusable element:

```html
<a href="#main-content" class="skip-link">Skip to main content</a>
...
<main id="main-content">
```

```css
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: #000;
  color: #fff;
  padding: 8px;
  z-index: 100;
}
.skip-link:focus {
  top: 0;
}
```

## Lists

Use `<ul>`, `<ol>`, `<dl>` for actual list content — not `<div>` rows:

```html
<!-- Good -->
<ul>
  <li>Item one</li>
  <li>Item two</li>
</ul>

<!-- Bad -->
<div class="list">
  <div class="item">Item one</div>
</div>
```

## Links vs Buttons

- `<a href>` — navigates somewhere
- `<button>` — performs an action

Never use `<a>` without an `href`. Never use `<div>` or `<span>` as interactive elements.

## Images

```html
<!-- Informative image: describe the content -->
<img src="chart.png" alt="Bar chart showing 40% increase in Q2 revenue" />

<!-- Decorative image: empty alt, no description needed -->
<img src="divider.png" alt="" />

<!-- Icon with adjacent text: hide icon from AT -->
<button>
  <svg aria-hidden="true"><use href="#icon-save"/></svg>
  Save
</button>

<!-- Icon button with no text: label required -->
<button aria-label="Save document">
  <svg aria-hidden="true"><use href="#icon-save"/></svg>
</button>
```
