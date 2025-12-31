# Textarea · daisyUI

Textarea allows users to enter text in multiple lines.

[Official Documentation](https://daisyui.com/components/textarea/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `textarea` | component | Textarea element |
| `textarea-ghost` | style | Ghost style textarea |
| `textarea-neutral` | color | Neutral colored textarea |
| `textarea-primary` | color | Primary colored textarea |
| `textarea-secondary` | color | Secondary colored textarea |
| `textarea-accent` | color | Accent colored textarea |
| `textarea-info` | color | Info colored textarea |
| `textarea-success` | color | Success colored textarea |
| `textarea-warning` | color | Warning colored textarea |
| `textarea-error` | color | Error colored textarea |
| `textarea-xs` | size | Extra small textarea |
| `textarea-sm` | size | Small textarea |
| `textarea-md` | size | Medium textarea |
| `textarea-lg` | size | Large textarea |
| `textarea-xl` | size | Extra large textarea |

## Basic Syntax

```html
<textarea class="textarea {MODIFIER}" placeholder="Bio"></textarea>
```

## Examples

### Basic Textarea

```html
<textarea class="textarea textarea-bordered" placeholder="Bio"></textarea>
```

### Textarea with Colors

```html
<textarea class="textarea textarea-bordered textarea-neutral" placeholder="Neutral"></textarea>
<textarea class="textarea textarea-bordered textarea-primary" placeholder="Primary"></textarea>
<textarea class="textarea textarea-bordered textarea-secondary" placeholder="Secondary"></textarea>
<textarea class="textarea textarea-bordered textarea-accent" placeholder="Accent"></textarea>
<textarea class="textarea textarea-bordered textarea-success" placeholder="Success"></textarea>
<textarea class="textarea textarea-bordered textarea-warning" placeholder="Warning"></textarea>
<textarea class="textarea textarea-bordered textarea-error" placeholder="Error"></textarea>
<textarea class="textarea textarea-bordered textarea-info" placeholder="Info"></textarea>
```

### Textarea with Sizes

```html
<textarea class="textarea textarea-xs textarea-bordered" placeholder="Extra Small"></textarea>
<textarea class="textarea textarea-sm textarea-bordered" placeholder="Small"></textarea>
<textarea class="textarea textarea-md textarea-bordered" placeholder="Medium"></textarea>
<textarea class="textarea textarea-lg textarea-bordered" placeholder="Large"></textarea>
<textarea class="textarea textarea-xl textarea-bordered" placeholder="Extra Large"></textarea>
```

### Ghost Textarea

```html
<textarea class="textarea textarea-ghost" placeholder="Ghost"></textarea>
```

### Textarea with Label

```html
<label class="form-control">
  <div class="label">
    <span class="label-text">Your bio</span>
    <span class="label-text-alt">Optional</span>
  </div>
  <textarea class="textarea textarea-bordered h-24" placeholder="Tell us about yourself"></textarea>
  <div class="label">
    <span class="label-text-alt">Minimum 10 characters</span>
    <span class="label-text-alt">Max length 200</span>
  </div>
</label>
```

### Disabled Textarea

```html
<textarea class="textarea textarea-disabled" placeholder="Disabled" disabled></textarea>
```

### Textarea with Fixed Size

```html
<textarea class="textarea textarea-bordered w-full max-w-xs h-32" placeholder="Fixed height"></textarea>
```

## Rules

1. {MODIFIER} is optional and can have one of each style/color/size class names
2. Use Tailwind utilities like `h-24`, `h-32`, etc. to set height
3. Use `w-full max-w-xs` to control width
4. Use the `disabled` attribute to disable the textarea

## Related Components

- [Input](./input.md) - For single-line text input
- [Label](./label.md) - For textarea labels
- [Fieldset](./fieldset.md) - For grouping form elements
