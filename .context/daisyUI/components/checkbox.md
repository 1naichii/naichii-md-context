# Checkbox · daisyUI

Checkboxes are used to select or deselect a value.

[Official Documentation](https://daisyui.com/components/checkbox/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `checkbox` | component | Checkbox input |
| `checkbox-primary` | color | Primary colored checkbox |
| `checkbox-secondary` | color | Secondary colored checkbox |
| `checkbox-accent` | color | Accent colored checkbox |
| `checkbox-neutral` | color | Neutral colored checkbox |
| `checkbox-success` | color | Success colored checkbox |
| `checkbox-warning` | color | Warning colored checkbox |
| `checkbox-info` | color | Info colored checkbox |
| `checkbox-error` | color | Error colored checkbox |
| `checkbox-xs` | size | Extra small checkbox |
| `checkbox-sm` | size | Small checkbox |
| `checkbox-md` | size | Medium checkbox |
| `checkbox-lg` | size | Large checkbox |
| `checkbox-xl` | size | Extra large checkbox |

## Basic Syntax

```html
<input type="checkbox" class="checkbox {MODIFIER}" />
```

## Examples

### Basic Checkbox

```html
<input type="checkbox" class="checkbox" />
```

### Checkbox with Colors

```html
<input type="checkbox" class="checkbox checkbox-neutral" />
<input type="checkbox" class="checkbox checkbox-primary" />
<input type="checkbox" class="checkbox checkbox-secondary" />
<input type="checkbox" class="checkbox checkbox-accent" />
<input type="checkbox" class="checkbox checkbox-success" />
<input type="checkbox" class="checkbox checkbox-warning" />
<input type="checkbox" class="checkbox checkbox-info" />
<input type="checkbox" class="checkbox checkbox-error" />
```

### Checkbox with Sizes

```html
<input type="checkbox" class="checkbox checkbox-xs" />
<input type="checkbox" class="checkbox checkbox-sm" />
<input type="checkbox" class="checkbox checkbox-md" />
<input type="checkbox" class="checkbox checkbox-lg" />
<input type="checkbox" class="checkbox checkbox-xl" />
```

### Checkbox with Label

```html
<label class="cursor-pointer label">
  <span class="label-text">Remember me</span>
  <input type="checkbox" class="checkbox checkbox-primary" />
</label>
```

### Indeterminate Checkbox

```html
<input type="checkbox" class="checkbox checkbox-primary" indeterminate />
```

### Disabled Checkbox

```html
<input type="checkbox" class="checkbox checkbox-disabled" disabled />
```

### Checkbox Group

```html
<div class="form-control">
  <label class="label cursor-pointer">
    <span class="label-text">Red</span>
    <input type="checkbox" class="checkbox checkbox-error" />
  </label>
  <label class="label cursor-pointer">
    <span class="label-text">Yellow</span>
    <input type="checkbox" class="checkbox checkbox-warning" />
  </label>
  <label class="label cursor-pointer">
    <span class="label-text">Green</span>
    <input type="checkbox" class="checkbox checkbox-success" />
  </label>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of each color/size class names
2. Use the `indeterminate` attribute for an indeterminate state
3. Use the `disabled` attribute to disable the checkbox
4. Group checkboxes with a container div for vertical alignment

## Related Components

- [Radio](./radio.md) - For single select options
- [Toggle](./toggle.md) - For switch-style checkboxes
- [Label](./label.md) - For checkbox labels
