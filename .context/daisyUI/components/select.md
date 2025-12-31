# Select · daisyUI

Select is used to pick a value from a list of options.

[Official Documentation](https://daisyui.com/components/select/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `select` | component | Select dropdown |
| `select-ghost` | style | Ghost style select |
| `select-neutral` | color | Neutral colored select |
| `select-primary` | color | Primary colored select |
| `select-secondary` | color | Secondary colored select |
| `select-accent` | color | Accent colored select |
| `select-info` | color | Info colored select |
| `select-success` | color | Success colored select |
| `select-warning` | color | Warning colored select |
| `select-error` | color | Error colored select |
| `select-xs` | size | Extra small select |
| `select-sm` | size | Small select |
| `select-md` | size | Medium select |
| `select-lg` | size | Large select |
| `select-xl` | size | Extra large select |

## Basic Syntax

```html
<select class="select {MODIFIER}">
  <option>Option</option>
</select>
```

## Examples

### Basic Select

```html
<select class="select select-bordered w-full max-w-xs">
  <option disabled selected>Who's the best hero?</option>
  <option>Iron Man</option>
  <option>Spider-Man</option>
  <option>Thor</option>
</select>
```

### Select with Colors

```html
<select class="select select-bordered select-neutral w-full max-w-xs">
  <option>Neutral</option>
</select>
<select class="select select-bordered select-primary w-full max-w-xs">
  <option>Primary</option>
</select>
<select class="select select-bordered select-secondary w-full max-w-xs">
  <option>Secondary</option>
</select>
<select class="select select-bordered select-accent w-full max-w-xs">
  <option>Accent</option>
</select>
<select class="select select-bordered select-success w-full max-w-xs">
  <option>Success</option>
</select>
<select class="select select-bordered select-warning w-full max-w-xs">
  <option>Warning</option>
</select>
<select class="select select-bordered select-error w-full max-w-xs">
  <option>Error</option>
</select>
<select class="select select-bordered select-info w-full max-w-xs">
  <option>Info</option>
</select>
```

### Select with Sizes

```html
<select class="select select-bordered select-xs w-full max-w-xs">
  <option>Extra Small</option>
</select>
<select class="select select-bordered select-sm w-full max-w-xs">
  <option>Small</option>
</select>
<select class="select select-bordered select-md w-full max-w-xs">
  <option>Medium</option>
</select>
<select class="select select-bordered select-lg w-full max-w-xs">
  <option>Large</option>
</select>
<select class="select select-bordered select-xl w-full max-w-xs">
  <option>Extra Large</option>
</select>
```

### Ghost Select

```html
<select class="select select-ghost w-full max-w-xs">
  <option>Ghost</option>
</select>
```

### Select with Label

```html
<label class="form-control w-full max-w-xs">
  <div class="label">
    <span class="label-text">Pick the best fantasy franchise</span>
    <span class="label-text-alt">Alt label</span>
  </div>
  <select class="select select-bordered">
    <option disabled selected>Who's the best fantasy writer?</option>
    <option>J.R.R. Tolkien</option>
    <option>George R.R. Martin</option>
    <option>Robert Jordan</option>
  </select>
  <div class="label">
    <span class="label-text-alt">Helper text</span>
    <span class="label-text-alt">Alt helper text</span>
  </div>
</label>
```

### Disabled Select

```html
<select class="select select-disabled w-full max-w-xs" disabled>
  <option>Disabled</option>
</select>
```

## Rules

1. {MODIFIER} is optional and can have one of each style/color/size class names
2. Use `select-disabled` class to disable the select
3. Use Tailwind utilities like `w-full max-w-xs` to control width

## Related Components

- [Input](./input.md) - For text input fields
- [Label](./label.md) - For labels
- [Fieldset](./fieldset.md) - For grouping form elements
