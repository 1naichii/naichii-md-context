# Button · daisyUI

Buttons allow the user to take actions.

[Official Documentation](https://daisyui.com/components/button/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `btn` | component | Button element |
| `btn-neutral` | color | Neutral colored button |
| `btn-primary` | color | Primary colored button |
| `btn-secondary` | color | Secondary colored button |
| `btn-accent` | color | Accent colored button |
| `btn-info` | color | Info colored button |
| `btn-success` | color | Success colored button |
| `btn-warning` | color | Warning colored button |
| `btn-error` | color | Error colored button |
| `btn-outline` | style | Outlined button style |
| `btn-dash` | style | Dashed border button style |
| `btn-soft` | style | Soft colored button style |
| `btn-ghost` | style | Ghost button style |
| `btn-link` | style | Link button style |
| `btn-active` | behavior | Active/pressed state |
| `btn-disabled` | behavior | Disabled state |
| `btn-xs` | size | Extra small button |
| `btn-sm` | size | Small button |
| `btn-md` | size | Medium button |
| `btn-lg` | size | Large button |
| `btn-xl` | size | Extra large button |
| `btn-wide` | modifier | Wide button |
| `btn-block` | modifier | Full width button |
| `btn-square` | modifier | Square button |
| `btn-circle` | modifier | Circular button |

## Basic Syntax

```html
<button class="btn {MODIFIER}">Button</button>
```

## Examples

### Basic Button

```html
<button class="btn">Button</button>
```

### Button with Colors

```html
<button class="btn btn-neutral">Neutral</button>
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary">Secondary</button>
<button class="btn btn-accent">Accent</button>
<button class="btn btn-info">Info</button>
<button class="btn btn-success">Success</button>
<button class="btn btn-warning">Warning</button>
<button class="btn btn-error">Error</button>
```

### Button with Styles

```html
<button class="btn btn-outline">Outline</button>
<button class="btn btn-dash">Dash</button>
<button class="btn btn-soft">Soft</button>
<button class="btn btn-ghost">Ghost</button>
<button class="btn btn-link">Link</button>
```

### Button with Sizes

```html
<button class="btn btn-xs">Extra Small</button>
<button class="btn btn-sm">Small</button>
<button class="btn btn-md">Medium</button>
<button class="btn btn-lg">Large</button>
<button class="btn btn-xl">Extra Large</button>
```

### Button with Modifiers

```html
<button class="btn btn-wide">Wide Button</button>
<button class="btn btn-block">Full Width Block</button>
<button class="btn btn-square">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
</button>
<button class="btn btn-circle btn-primary">+</button>
```

### Button with Icon

```html
<button class="btn btn-primary">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-5 h-5"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
  Menu
</button>
```

### Icon Buttons

```html
<button class="btn btn-square btn-primary">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
</button>
<button class="btn btn-circle btn-secondary">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
</button>
```

### Button Group

```html
<div class="join">
  <button class="btn join-item">Button 1</button>
  <button class="btn join-item">Button 2</button>
  <button class="btn join-item">Button 3</button>
</div>
```

### Loading Button

```html
<button class="btn btn-primary">
  <span class="loading loading-spinner"></span>
  Loading...
</button>
```

### Disabled Button

```html
<button class="btn btn-disabled" disabled>Disabled</button>
```

### Button as Link

```html
<a class="btn btn-primary" href="#">Link Button</a>
```

### Button with Badge

```html
<button class="btn btn-primary">
  Inbox
  <div class="badge badge-secondary">+99</div>
</button>
```

## Rules

1. {MODIFIER} is optional and can have one of each color/style/behavior/size/modifier class names
2. btn can be used on any html tags such as `<button>`, `<a>`, `<input>`
3. btn can have an icon before or after the text
4. set `tabindex="-1" role="button" aria-disabled="true"` if you want to disable the button using a class name

## Related Components

- [Badge](./badge.md) - For button badges
- [Join](./join.md) - For button groups
- [Icon Button](https://daisyui.com/components/button/) - For icon-only buttons
