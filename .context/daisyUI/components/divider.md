# Divider · daisyUI

Divider will be used to separate content vertically or horizontally.

[Official Documentation](https://daisyui.com/components/divider/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `divider` | component | Divider element |
| `divider-neutral` | color | Neutral colored divider |
| `divider-primary` | color | Primary colored divider |
| `divider-secondary` | color | Secondary colored divider |
| `divider-accent` | color | Accent colored divider |
| `divider-success` | color | Success colored divider |
| `divider-warning` | color | Warning colored divider |
| `divider-info` | color | Info colored divider |
| `divider-error` | color | Error colored divider |
| `divider-vertical` | direction | Vertical orientation |
| `divider-horizontal` | direction | Horizontal orientation (default) |
| `divider-start` | placement | Left aligned |
| `divider-end` | placement | Right aligned |

## Basic Syntax

```html
<div class="divider {MODIFIER}">{text}</div>
```

## Examples

### Basic Divider

```html>
<div class="divider">OR</div>
```

### Divider without Text

```html>
<div class="divider"></div>
```

### Divider with Colors

```html>
<div class="divider divider-neutral">Neutral</div>
<div class="divider divider-primary">Primary</div>
<div class="divider divider-secondary">Secondary</div>
<div class="divider divider-accent">Accent</div>
<div class="divider divider-success">Success</div>
<div class="divider divider-warning">Warning</div>
<div class="divider divider-info">Info</div>
<div class="divider divider-error">Error</div>
```

### Vertical Divider

```html>
<div class="divider divider-vertical">OR</div>
```

### Horizontal Divider

```html>
<div class="divider divider-horizontal">OR</div>
```

### Start Aligned Divider

```html>
<div class="divider divider-start">Start</div>
```

### End Aligned Divider

```html>
<div class="divider divider-end">End</div>
```

### Divider in Card

```html>
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Section 1</h2>
    <p>Content for section 1</p>
  </div>
  <div class="divider"></div>
  <div class="card-body">
    <h2 class="card-title">Section 2</h2>
    <p>Content for section 2</p>
  </div>
</div>
```

### Colored Divider with Custom Color

```html
<div class="divider divider-primary text-primary">Primary Divider</div>
```

### Divider with Icon

```html
<div class="divider">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
</div>
```

### Divider in Form

```html>
<div class="form-control">
  <label class="label"><span class="label-text">Email</span></label>
  <input type="email" placeholder="email@site.com" class="input input-bordered" />
</div>
<div class="divider"></div>
<div class="form-control">
  <label class="label"><span class="label-text">Password</span></label>
  <input type="password" placeholder="********" class="input input-bordered" />
</div>
```

### Responsive Divider

```html>
<div class="divider divider-horizontal lg:divider-horizontal">Responsive</div>
```

### Divider with Long Text

```html>
<div class="divider">This is a very long divider text that might span multiple lines</div>
```

## Rules

1. {MODIFIER} is optional and can have one of each direction/color/placement class names
2. Omit text for a blank divider
3. Use `divider-vertical` for vertical orientation
4. Use alignment classes to position text

## Related Components

- [Separator](https://daisyui.com/components/separator/) - For simple separators
- [Join](./join.md) - For joined elements
