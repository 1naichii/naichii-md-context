# Range · daisyUI

Range slider is used to select a value by sliding a handle.

[Official Documentation](https://daisyui.com/components/range/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `range` | component | Range slider |
| `range-neutral` | color | Neutral colored range |
| `range-primary` | color | Primary colored range |
| `range-secondary` | color | Secondary colored range |
| `range-accent` | color | Accent colored range |
| `range-success` | color | Success colored range |
| `range-warning` | color | Warning colored range |
| `range-info` | color | Info colored range |
| `range-error` | color | Error colored range |
| `range-xs` | size | Extra small range |
| `range-sm` | size | Small range |
| `range-md` | size | Medium range |
| `range-lg` | size | Large range |
| `range-xl` | size | Extra large range |

## Basic Syntax

```html
<input type="range" min="0" max="100" value="40" class="range {MODIFIER}" />
```

## Examples

### Basic Range

```html
<input type="range" min="0" max="100" value="40" class="range range-primary" />
```

### Range with Colors

```html
<input type="range" min="0" max="100" value="40" class="range range-neutral" />
<input type="range" min="0" max="100" value="40" class="range range-primary" />
<input type="range" min="0" max="100" value="40" class="range range-secondary" />
<input type="range" min="0" max="100" value="40" class="range range-accent" />
<input type="range" min="0" max="100" value="40" class="range range-success" />
<input type="range" min="0" max="100" value="40" class="range range-warning" />
<input type="range" min="0" max="100" value="40" class="range range-info" />
<input type="range" min="0" max="100" value="40" class="range range-error" />
```

### Range with Sizes

```html
<input type="range" min="0" max="100" value="40" class="range range-xs" />
<input type="range" min="0" max="100" value="40" class="range range-sm" />
<input type="range" min="0" max="100" value="40" class="range range-md" />
<input type="range" min="0" max="100" value="40" class="range range-lg" />
<input type="range" min="0" max="100" value="40" class="range range-xl" />
```

### Range with Steps

```html
<input type="range" min="0" max="100" value="40" class="range range-primary" step="10" />
```

### Range with Label

```html
<div class="form-control">
  <label class="label">
    <span class="label-text">Volume</span>
    <span class="label-text-alt">50%</span>
  </label>
  <input type="range" min="0" max="100" value="50" class="range range-primary" />
</div>
```

### Disabled Range

```html
<input type="range" min="0" max="100" value="40" class="range range-disabled" disabled />
```

### Vertical Range

```html
<input type="range" min="0" max="100" value="40" class="range range-vertical range-primary h-32" />
```

### Range with Multiple Thumbs (using two inputs)

```html
<div class="flex gap-4 items-center">
  <input type="range" min="0" max="100" value="25" class="range range-primary" />
  <input type="range" min="0" max="100" value="75" class="range range-secondary" />
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of each color/size class names
2. You must specify `min` and `max` attributes
3. Use `step` attribute to control increment value
4. Use the `disabled` attribute to disable the range slider
5. Use `range-vertical` class for vertical orientation

## Related Components

- [Input](./input.md) - For text input fields
- [Progress](./progress.md) - For progress bars
