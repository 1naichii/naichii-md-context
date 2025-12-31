# Tooltip · daisyUI

Tooltip provides additional information when hovering over an element.

[Official Documentation](https://daisyui.com/components/tooltip/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `tooltip` | component | Tooltip container |
| `tooltip-top` | placement | Top position |
| `tooltip-bottom` | placement | Bottom position |
| `tooltip-left` | placement | Left position |
| `tooltip-right` | placement | Right position |
| `tooltip-open` | modifier | Forces tooltip to be always open |

## Basic Syntax

```html
<div class="tooltip {PLACEMENT}" data-tip="Tooltip text">
  {CONTENT}
</div>
```

## Examples

### Basic Tooltip

```html
<div class="tooltip" data-tip="Hello!">
  <button class="btn btn-primary">Hover me</button>
</div>
```

### Tooltip with Positions

```html
<div class="flex gap-4">
  <div class="tooltip tooltip-top" data-tip="Top tooltip">
    <button class="btn btn-outline">Top</button>
  </div>
  <div class="tooltip tooltip-bottom" data-tip="Bottom tooltip">
    <button class="btn btn-outline">Bottom</button>
  </div>
  <div class="tooltip tooltip-left" data-tip="Left tooltip">
    <button class="btn btn-outline">Left</button>
  </div>
  <div class="tooltip tooltip-right" data-tip="Right tooltip">
    <button class="btn btn-outline">Right</button>
  </div>
</div>
```

### Tooltip on Link

```html
<a class="tooltip tooltip-bottom" data-tip="Click to learn more" href="#">
  Learn more about daisyUI
</a>
```

### Tooltip on Icon

```html
<div class="tooltip" data-tip="Settings">
  <button class="btn btn-circle btn-ghost">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
  </button>
</div>
```

### Always Open Tooltip

```html
<div class="tooltip tooltip-open" data-tip="This tooltip is always visible">
  <button class="btn btn-primary">Always open</button>
</div>
```

### Tooltip with Long Text

```html
<div class="tooltip" data-tip="This is a very long tooltip text that wraps to multiple lines">
  <button class="btn btn-outline">Hover me</button>
</div>
```

### Tooltip on Avatar

```html
<div class="tooltip tooltip-right" data-tip="John Doe - Online">
  <div class="avatar online">
    <div class="w-12 rounded">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
</div>
```

### Colored Tooltip (using CSS)

```html
<style>
  .tooltip-primary::before {
    background-color: hsl(var(--p));
    color: hsl(var(--pc));
  }
</style>
<div class="tooltip tooltip-primary" data-tip="Primary tooltip">
  <button class="btn btn-primary">Hover me</button>
</div>
```

### Tooltip on Card

```html
<div class="tooltip" data-tip="Click to view details">
  <div class="card bg-base-100 w-80 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Card with tooltip</h2>
      <p>Hover over this card to see the tooltip</p>
    </div>
  </div>
</div>
```

### Disabled Button with Tooltip

```html
<div class="tooltip" data-tip="This feature is not available">
  <button class="btn btn-primary btn-disabled" disabled>Disabled Button</button>
</div>
```

### Tooltip with Rich Content (HTML)

```html
<div class="tooltip" data-tip="<strong>Bold</strong> and <em>italic</em> text">
  <button class="btn btn-outline">Rich content</button>
</div>
```

## Rules

1. {PLACEMENT} controls where the tooltip appears relative to the element
2. Use `data-tip` attribute to set the tooltip text
3. Tooltips can contain HTML by using proper escaping
4. The `tooltip-open` class makes the tooltip always visible
5. Use with any element (buttons, links, icons, cards, etc.)

## Related Components

- [Alert](./alert.md) - For visible alerts
- [Dropdown](./dropdown.md) - For dropdown menus
- [Popover](https://daisyui.com/components/popover/) - For rich content popovers
