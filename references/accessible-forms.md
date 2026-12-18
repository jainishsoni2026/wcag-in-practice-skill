# Accessible Forms

## Every Input Needs a Visible Label

```html
<!-- Good: explicit label -->
<label for="email">Email address</label>
<input id="email" type="email" />

<!-- Good: wrapped label -->
<label>
  Email address
  <input type="email" />
</label>

<!-- Bad: placeholder is not a label -->
<input type="email" placeholder="Email address" />
```

Placeholder text disappears on input, has low contrast by default, and is not reliably announced by screen readers.

## Required Fields

```html
<!-- Use native required attribute -->
<input type="email" required aria-describedby="email-hint" />
<span id="email-hint">Required</span>
```

If using an asterisk, explain it:
```html
<p>Fields marked <abbr title="required">*</abbr> are required.</p>
```

## Error Messages

Errors must be:
1. Programmatically associated with the field
2. Descriptive (not just "Invalid input")
3. Not conveyed by color alone

```html
<label for="email">Email</label>
<input
  id="email"
  type="email"
  aria-invalid="true"
  aria-describedby="email-error"
/>
<span id="email-error" role="alert">
  Please enter a valid email address (e.g., name@example.com)
</span>
```

After form submission errors, move focus to the first error or an error summary:

```html
<div role="alert" aria-live="polite" id="error-summary" tabindex="-1">
  <h2>2 errors found:</h2>
  <ul>
    <li><a href="#email">Email: invalid format</a></li>
    <li><a href="#phone">Phone: required</a></li>
  </ul>
</div>
```

## Autocomplete Attributes

Use `autocomplete` to help users and assistive technologies:

```html
<input type="text" autocomplete="name" />
<input type="email" autocomplete="email" />
<input type="tel" autocomplete="tel" />
<input type="text" autocomplete="street-address" />
<input type="text" autocomplete="postal-code" />
<input type="password" autocomplete="current-password" />
<input type="password" autocomplete="new-password" />
```

## Disabled vs Read-Only

```html
<!-- Disabled: excluded from tab order, not submitted -->
<input disabled />

<!-- Read-only: in tab order, submitted with form -->
<input readonly aria-readonly="true" />
```

For elements that look disabled but need to be discoverable by AT:
```html
<button aria-disabled="true" tabindex="0">Submit</button>
```

## Grouping Related Inputs

```html
<!-- Radio group -->
<fieldset>
  <legend>Preferred contact method</legend>
  <label><input type="radio" name="contact" value="email" /> Email</label>
  <label><input type="radio" name="contact" value="phone" /> Phone</label>
</fieldset>

<!-- Checkbox group -->
<fieldset>
  <legend>Notification preferences</legend>
  <label><input type="checkbox" /> Weekly digest</label>
  <label><input type="checkbox" /> Product updates</label>
</fieldset>
```

## Select / Combobox

Native `<select>` is accessible by default — prefer it over custom dropdowns unless the UX requirement demands it. If building a custom combobox, use the ARIA combobox pattern from aria-patterns.md.

## Input Font Size (iOS)

Inputs smaller than 16px cause iOS Safari to zoom on focus:
```css
input, textarea, select {
  font-size: 16px; /* Minimum */
}
```
