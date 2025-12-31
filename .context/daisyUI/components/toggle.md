# Toggle · daisyUI

Toggle is a checkbox that is styled to look like a switch button.

[Official Documentation](https://daisyui.com/components/toggle/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `toggle` | component | Toggle switch |
| `toggle-primary` | color | Primary colored toggle |
| `toggle-secondary` | color | Secondary colored toggle |
| `toggle-accent` | color | Accent colored toggle |
| `toggle-neutral` | color | Neutral colored toggle |
| `toggle-success` | color | Success colored toggle |
| `toggle-warning` | color | Warning colored toggle |
| `toggle-info` | color | Info colored toggle |
| `toggle-error` | color | Error colored toggle |
| `toggle-xs` | size | Extra small toggle |
| `toggle-sm` | size | Small toggle |
| `toggle-md` | size | Medium toggle |
| `toggle-lg` | size | Large toggle |
| `toggle-xl` | size | Extra large toggle |

## Basic Syntax

```html
<input type="checkbox" class="toggle {MODIFIER}" />
```

## Examples

### Basic Toggle

```html
<input type="checkbox" class="toggle" />
```

### Toggle with Colors

```html
<input type="checkbox" class="toggle toggle-neutral" />
<input type="checkbox" class="toggle toggle-primary" />
<input type="checkbox" class="toggle toggle-secondary" />
<input type="checkbox" class="toggle toggle-accent" />
<input type="checkbox" class="toggle toggle-success" />
<input type="checkbox" class="toggle toggle-warning" />
<input type="checkbox" class="toggle toggle-info" />
<input type="checkbox" class="toggle toggle-error" />
```

### Toggle with Sizes

```html
<input type="checkbox" class="toggle toggle-xs" />
<input type="checkbox" class="toggle toggle-sm" />
<input type="checkbox" class="toggle toggle-md" />
<input type="checkbox" class="toggle toggle-lg" />
<input type="checkbox" class="toggle toggle-xl" />
```

### Toggle with Label

```html
<label class="cursor-pointer label">
  <span class="label-text">Enable notifications</span>
  <input type="checkbox" class="toggle toggle-primary" />
</label>
```

### Disabled Toggle

```html
<input type="checkbox" class="toggle toggle-disabled" disabled />
```

### Toggle Group

```html
<div class="form-control">
  <label class="label cursor-pointer">
    <span class="label-text">Airplane mode</span>
    <input type="checkbox" class="toggle toggle-primary" />
  </label>
  <label class="label cursor-pointer">
    <span class="label-text">Wi-Fi</span>
    <input type="checkbox" class="toggle toggle-success" checked />
  </label>
  <label class="label cursor-pointer">
    <span class="label-text">Bluetooth</span>
    <input type="checkbox" class="toggle toggle-info" />
  </label>
</div>
```

### Toggle with Icon

```html
<label class="swap swap-flip text-9xl">
  <input type="checkbox" />
  <div class="swap-on">OFF</div>
  <div class="swap-off">ON</div>
</label>
```

## Rules

1. {MODIFIER} is optional and can have one of each color/size class names
2. Use the `disabled` attribute to disable the toggle
3. Use `checked` attribute to set default state to checked
4. Combine with [Label](./label.md) for better accessibility

## Related Components

- [Checkbox](./checkbox.md) - For standard checkboxes
- [Radio](./radio.md) - For single select options
- [Label](./label.md) - For toggle labels
