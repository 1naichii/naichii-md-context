# Alert · daisyUI

Alert informs users about important events.

[Official Documentation](https://daisyui.com/components/alert/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `alert` | component | Alert container |
| `alert-outline` | style | Outlined alert style |
| `alert-dash` | style | Dashed border alert style |
| `alert-soft` | style | Soft colored alert style |
| `alert-info` | color | Info colored alert |
| `alert-success` | color | Success colored alert |
| `alert-warning` | color | Warning colored alert |
| `alert-error` | color | Error colored alert |
| `alert-vertical` | direction | Vertical layout |
| `alert-horizontal` | direction | Horizontal layout |

## Basic Syntax

```html
<div role="alert" class="alert {MODIFIER}">{CONTENT}</div>
```

## Examples

### Basic Alert

```html
<div role="alert" class="alert">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-info shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <span>Information message</span>
</div>
```

### Alert with Colors

```html
<div role="alert" class="alert alert-info">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <span>Information: New updates available.</span>
</div>
<div role="alert" class="alert alert-success">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <span>Success: Your changes have been saved.</span>
</div>
<div role="alert" class="alert alert-warning">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path></svg>
  <span>Warning: Please review your input.</span>
</div>
<div role="alert" class="alert alert-error">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <span>Error: Something went wrong.</span>
</div>
```

### Alert with Styles

```html
<div role="alert" class="alert alert-outline">
  <span>Outline alert</span>
</div>
<div role="alert" class="alert alert-dash">
  <span>Dashed alert</span>
</div>
<div role="alert" class="alert alert-soft">
  <span>Soft alert</span>
</div>
```

### Alert with Title and Content

```html
<div role="alert" class="alert alert-info">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <div>
    <h3 class="font-bold">Information!</h3>
    <div class="text-xs">You have 3 unread messages. Click here to view.</div>
  </div>
</div>
```

### Alert with Action

```html
<div role="alert" class="alert alert-warning">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path></svg>
  <span>Warning: Unsaved changes</span>
  <div>
    <button class="btn btn-sm">Save</button>
    <button class="btn btn-sm btn-ghost">Discard</button>
  </div>
</div>
```

### Vertical Alert

```html
<div role="alert" class="alert alert-success alert-vertical">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <span>Success: Operation completed successfully!</span>
  <span>Your changes have been saved.</span>
</div>
```

### Responsive Alert

```html
<div role="alert" class="alert alert-info alert-horizontal sm:alert-horizontal">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <div>
    <h3 class="font-bold">New message!</h3>
    <div class="text-xs">You have received a new message.</div>
  </div>
</div>
```

### Alert with Icon

```html
<div role="alert" class="alert alert-error">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <span>Error: Unable to connect to server.</span>
</div>
```

### Dismissible Alert

```html
<div role="alert" class="alert alert-success">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  <span>Success! Your account has been created.</span>
  <button class="btn btn-sm btn-ghost btn-circle" onclick="this.parentElement.remove()">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
  </button>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of each style/color/direction class names
2. Add `sm:alert-horizontal` for responsive layouts
3. Always include `role="alert"` for accessibility
4. Use SVG icons for better visual communication

## Related Components

- [Toast](./toast.md) - For stacked notifications
- [Modal](./modal.md) - For dialogs
- [Tooltip](./tooltip.md) - For additional information
