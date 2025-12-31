# Radio · daisyUI

Radio buttons allow the user to select one option from a group.

[Official Documentation](https://daisyui.com/components/radio/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `radio` | component | Radio button input |
| `radio-neutral` | color | Neutral colored radio |
| `radio-primary` | color | Primary colored radio |
| `radio-secondary` | color | Secondary colored radio |
| `radio-accent` | color | Accent colored radio |
| `radio-success` | color | Success colored radio |
| `radio-warning` | color | Warning colored radio |
| `radio-info` | color | Info colored radio |
| `radio-error` | color | Error colored radio |
| `radio-xs` | size | Extra small radio |
| `radio-sm` | size | Small radio |
| `radio-md` | size | Medium radio |
| `radio-lg` | size | Large radio |
| `radio-xl` | size | Extra large radio |

## Basic Syntax

```html
<input type="radio" name="{name}" class="radio {MODIFIER}" />
```

## Examples

### Basic Radio

```html
<input type="radio" name="radio-1" class="radio" />
```

### Radio with Colors

```html
<input type="radio" name="radio-2" class="radio radio-neutral" />
<input type="radio" name="radio-2" class="radio radio-primary" />
<input type="radio" name="radio-2" class="radio radio-secondary" />
<input type="radio" name="radio-2" class="radio radio-accent" />
<input type="radio" name="radio-2" class="radio radio-success" />
<input type="radio" name="radio-2" class="radio radio-warning" />
<input type="radio" name="radio-2" class="radio radio-info" />
<input type="radio" name="radio-2" class="radio radio-error" />
```

### Radio with Sizes

```html
<input type="radio" name="radio-3" class="radio radio-xs" />
<input type="radio" name="radio-3" class="radio radio-sm" />
<input type="radio" name="radio-3" class="radio radio-md" />
<input type="radio" name="radio-3" class="radio radio-lg" />
<input type="radio" name="radio-3" class="radio radio-xl" />
```

### Radio with Labels

```html
<div class="form-control">
  <label class="label cursor-pointer">
    <span class="label-text">Red</span>
    <input type="radio" name="radio-4" class="radio radio-error" />
  </label>
  <label class="label cursor-pointer">
    <span class="label-text">Yellow</span>
    <input type="radio" name="radio-4" class="radio radio-warning" />
  </label>
  <label class="label cursor-pointer">
    <span class="label-text">Green</span>
    <input type="radio" name="radio-4" class="radio radio-success" />
  </label>
</div>
```

### Radio Group

```html
<div class="flex gap-4">
  <label class="label cursor-pointer gap-2">
    <input type="radio" name="radio-5" class="radio radio-primary" />
    <span class="label-text">Option 1</span>
  </label>
  <label class="label cursor-pointer gap-2">
    <input type="radio" name="radio-5" class="radio radio-primary" />
    <span class="label-text">Option 2</span>
  </label>
  <label class="label cursor-pointer gap-2">
    <input type="radio" name="radio-5" class="radio radio-primary" />
    <span class="label-text">Option 3</span>
  </label>
</div>
```

### Disabled Radio

```html
<input type="radio" name="radio-6" class="radio radio-disabled" disabled />
```

### Radio in Card

```html
<div class="card bg-base-100 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Choose a plan</h2>
    <div class="form-control">
      <label class="label cursor-pointer justify-start gap-4">
        <input type="radio" name="plan" class="radio radio-primary" />
        <span class="label-text">Free Plan</span>
      </label>
      <label class="label cursor-pointer justify-start gap-4">
        <input type="radio" name="plan" class="radio radio-primary" />
        <span class="label-text">Pro Plan</span>
      </label>
      <label class="label cursor-pointer justify-start gap-4">
        <input type="radio" name="plan" class="radio radio-primary" />
        <span class="label-text">Enterprise Plan</span>
      </label>
    </div>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the size/color class names
2. Replace {name} with a unique name for the radio group
3. Each set of radio inputs should have unique `name` attributes to avoid conflicts with other sets of radio inputs on the same page
4. Use the `disabled` attribute to disable a radio button

## Related Components

- [Checkbox](./checkbox.md) - For multiple select options
- [Toggle](./toggle.md) - For switch-style selection
- [Label](./label.md) - For radio labels
