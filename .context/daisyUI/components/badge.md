# Badge · daisyUI

Badges are used to inform the user of the status of specific data.

[Official Documentation](https://daisyui.com/components/badge/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `badge` | component | Badge element |
| `badge-outline` | style | Outlined badge style |
| `badge-dash` | style | Dashed border badge style |
| `badge-soft` | style | Soft colored badge style |
| `badge-ghost` | style | Ghost badge style |
| `badge-neutral` | color | Neutral colored badge |
| `badge-primary` | color | Primary colored badge |
| `badge-secondary` | color | Secondary colored badge |
| `badge-accent` | color | Accent colored badge |
| `badge-info` | color | Info colored badge |
| `badge-success` | color | Success colored badge |
| `badge-warning` | color | Warning colored badge |
| `badge-error` | color | Error colored badge |
| `badge-xs` | size | Extra small badge |
| `badge-sm` | size | Small badge |
| `badge-md` | size | Medium badge |
| `badge-lg` | size | Large badge |
| `badge-xl` | size | Extra large badge |

## Basic Syntax

```html
<span class="badge {MODIFIER}">Badge</span>
```

## Examples

### Basic Badge

```html
<span class="badge">Default</span>
```

### Badge with Colors

```html
<span class="badge badge-neutral">Neutral</span>
<span class="badge badge-primary">Primary</span>
<span class="badge badge-secondary">Secondary</span>
<span class="badge badge-accent">Accent</span>
<span class="badge badge-ghost">Ghost</span>
```

### Status Badges

```html
<div class="badge badge-success">Success</div>
<div class="badge badge-info">Info</div>
<div class="badge badge-warning">Warning</div>
<div class="badge badge-error">Error</div>
```

### Badge with Styles

```html
<span class="badge badge-outline">Outline</span>
<span class="badge badge-dash">Dash</span>
<span class="badge badge-soft">Soft</span>
<span class="badge badge-ghost">Ghost</span>
```

### Badge with Sizes

```html
<span class="badge badge-xs">XS</span>
<span class="badge badge-sm">Small</span>
<span class="badge badge-md">Medium</span>
<span class="badge badge-lg">Large</span>
<span class="badge badge-xl">XL</span>
```

### Badge in Button

```html
<button class="btn btn-primary">
  Inbox
  <span class="badge badge-secondary">+99</span>
</button>
```

### Badge in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">
      New movie is released!
      <div class="badge badge-secondary">NEW</div>
    </h2>
    <p>Click the button to watch on YouTube.</p>
    <div class="card-actions justify-end">
      <button class="btn btn-primary">Watch</button>
    </div>
  </div>
</div>
```

### Empty Badge

```html
<div class="indicator">
  <span class="badge badge-secondary badge-sm"></span>
</div>
```

### Badge with Icon

```html
<span class="badge badge-success gap-2">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="inline-block w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
  Success
</span>
```

### Badge Group

```html
<div class="flex gap-2">
  <div class="badge badge-primary">Fashion</div>
  <div class="badge badge-secondary">Products</div>
  <div class="badge badge-accent">New</div>
</div>
```

### Badge Zero-State

```html
<div class="badge badge-neutral">0 items</div>
<div class="badge badge-primary">1 item</div>
<div class="badge badge-secondary">99 items</div>
```

## Rules

1. {MODIFIER} is optional and can have one of each style/color/size class names
2. Can be used inside text or buttons
3. To create an empty badge, just remove the text between the span tags
4. Use with [Indicator](./indicator.md) component for positioning

## Related Components

- [Indicator](./indicator.md) - For positioning badges
- [Button](./button.md) - For buttons with badges
- [Card](./card.md) - For cards with badges
