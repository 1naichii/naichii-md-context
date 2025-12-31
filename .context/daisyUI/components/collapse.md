# Collapse · daisyUI

Collapse is used for showing and hiding content.

[Official Documentation](https://daisyui.com/components/collapse/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `collapse` | component | Collapse container |
| `collapse-title` | part | Collapse title |
| `collapse-content` | part | Collapse content |
| `collapse-arrow` | modifier | Show arrow indicator |
| `collapse-plus` | modifier | Show plus indicator |
| `collapse-open` | modifier | Start in open state |
| `collapse-close` | modifier | Start in closed state |

## Basic Syntax

```html
<div tabindex="0" class="collapse {MODIFIER}">
  <div class="collapse-title">{title}</div>
  <div class="collapse-content">{CONTENT}</div>
</div>
```

## Examples

### Basic Collapse

```html
<div tabindex="0" class="collapse collapse-arrow border border-base-300 bg-base-200 rounded-box">
  <div class="collapse-title text-xl font-medium">
    Click me to show/hide content
  </div>
  <div class="collapse-content">
    <p>Hidden content is revealed when you click the title.</p>
  </div>
</div>
```

### Collapse with Plus Icon

```html
<div tabindex="0" class="collapse collapse-plus border border-base-300 bg-base-200 rounded-box">
  <div class="collapse-title text-xl font-medium">
    Click me to show/hide content
  </div>
  <div class="collapse-content">
    <p>Hidden content is revealed when you click the title.</p>
  </div>
</div>
```

### Open by Default

```html
<div tabindex="0" class="collapse collapse-open border border-base-300 bg-base-200 rounded-box">
  <div class="collapse-title text-xl font-medium">
    I'm open by default
  </div>
  <div class="collapse-content">
    <p>This content is visible by default.</p>
  </div>
</div>
```

### Closed by Default

```html
<div tabindex="0" class="collapse collapse-close border border-base-300 bg-base-200 rounded-box">
  <div class="collapse-title text-xl font-medium">
    I'm closed by default
  </div>
  <div class="collapse-content">
    <p>This content is hidden by default.</p>
  </div>
</div>
```

### Collapse without Icon

```html
<div tabindex="0" class="collapse border border-base-300 bg-base-200 rounded-box">
  <div class="collapse-title text-xl font-medium">
    No icon collapse
  </div>
  <div class="collapse-content">
    <p>This collapse has no indicator icon.</p>
  </div>
</div>
```

### Colored Collapse

```html
<div tabindex="0" class="collapse collapse-arrow bg-primary text-primary-content rounded-box">
  <div class="collapse-title text-xl font-medium">
    Primary collapse
  </div>
  <div class="collapse-content">
    <p>Primary colored collapse content.</p>
  </div>
</div>
```

### Nested Collapse

```html
<div tabindex="0" class="collapse collapse-arrow border border-base-300 bg-base-200 rounded-box">
  <div class="collapse-title text-xl font-medium">
    Parent Collapse
  </div>
  <div class="collapse-content">
    <p>Parent content here.</p>
    <div tabindex="0" class="collapse collapse-arrow border border-base-300 bg-base-100 rounded-box mt-4">
      <div class="collapse-title text-lg font-medium">
        Nested Collapse
      </div>
      <div class="collapse-content">
        <p>Nested content here.</p>
      </div>
    </div>
  </div>
</div>
```

### Accordion (Multiple Collapses)

```html
<div class="space-y-4">
  <div tabindex="0" class="collapse collapse-arrow border border-base-300 bg-base-200 rounded-box">
    <div class="collapse-title text-xl font-medium">
      Section 1
    </div>
    <div class="collapse-content">
      <p>Content for section 1.</p>
    </div>
  </div>
  <div tabindex="0" class="collapse collapse-arrow border border-base-300 bg-base-200 rounded-box">
    <div class="collapse-title text-xl font-medium">
      Section 2
    </div>
    <div class="collapse-content">
      <p>Content for section 2.</p>
    </div>
  </div>
  <div tabindex="0" class="collapse collapse-arrow border border-base-300 bg-base-200 rounded-box">
    <div class="collapse-title text-xl font-medium">
      Section 3
    </div>
    <div class="collapse-content">
      <p>Content for section 3.</p>
    </div>
  </div>
</div>
```

### Collapse with Checkbox Control

```html
<div class="collapse collapse-arrow bg-base-200 rounded-box">
  <input type="checkbox" />
  <div class="collapse-title text-xl font-medium">
    Controlled by checkbox
  </div>
  <div class="collapse-content">
    <p>This collapse is controlled by a checkbox input.</p>
  </div>
</div>
```

### Collapse with Rich Content

```html
<div tabindex="0" class="collapse collapse-arrow border border-base-300 bg-base-200 rounded-box">
  <div class="collapse-title text-xl font-medium">
    Rich Content
  </div>
  <div class="collapse-content">
    <div class="flex gap-4">
      <div class="avatar">
        <div class="w-24 rounded">
          <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
        </div>
      </div>
      <div>
        <h3 class="font-bold">User Name</h3>
        <p class="text-sm">User description and details go here.</p>
      </div>
    </div>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier class names
2. Instead of `tabindex="0"`, you can use `<input type="checkbox">` as a first child
3. Can also be a details/summary tag
4. Use `collapse-arrow` for arrow indicator
5. Use `collapse-plus` for plus indicator

## Related Components

- [Accordion](./accordion.md) - For accordion where only one can be open
- [Details/Summary](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details) - Native HTML element
