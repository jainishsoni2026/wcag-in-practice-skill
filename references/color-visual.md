# Color & Visual

## Contrast Ratios (WCAG 2.1 AA)

| Content Type | Minimum Ratio |
|---|---|
| Normal text (< 18pt / < 14pt bold) | 4.5:1 |
| Large text (≥ 18pt / ≥ 14pt bold) | 3:1 |
| UI components and graphical objects | 3:1 |
| Decorative elements | No requirement |
| Disabled elements | No requirement |

**Quick check tools:**
- https://webaim.org/resources/contrastchecker/
- browser DevTools accessibility panel
- Figma plugins: Contrast, A11y Annotation Kit

## Color Is Never the Only Indicator

Never use color alone to convey information:

```html
<!-- Bad: only red color indicates error -->
<input style="border-color: red" />

<!-- Good: color + icon + text -->
<input aria-invalid="true" aria-describedby="email-error" />
<span id="email-error">
  <ErrorIcon aria-hidden="true" />
  Please enter a valid email address
</span>
```

Other examples:
- Required fields: don't use red asterisk alone — add "Required" text or aria
- Charts: don't rely on color to distinguish data series — add patterns or labels
- Links: don't distinguish from body text by color alone — add underline

## Text Sizing

- Minimum body text: 16px (also prevents iOS zoom on inputs)
- Text must resize up to 200% without loss of content or functionality
- Avoid fixed pixel heights on containers that hold text

## Text Spacing (WCAG 1.4.12)

Users must be able to override:
- Line height to 1.5× font size
- Letter spacing to 0.12× font size
- Word spacing to 0.16× font size
- Paragraph spacing to 2× font size

Test: apply this bookmarklet or user stylesheet and ensure no content is lost.

## Reflow (WCAG 1.4.10)

Content must reflow at 320px wide (400% zoom on 1280px screen) without horizontal scrolling, except for content that requires 2D layout (maps, data tables, complex UI).

## Checking Contrast in Practice

Quick tools:
- https://webaim.org/resources/contrastchecker/
- Browser DevTools → Accessibility panel → Color Contrast
- Figma: Contrast plugin, A11y Annotation Kit
- VS Code: WCAG Lens flags color contrast issues inline

For design systems: document the contrast ratio for each color token pair. This makes audits fast and gives you proof of compliance.
