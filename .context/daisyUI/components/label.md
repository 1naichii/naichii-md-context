# Label · daisyUI

Label is used to provide a name or title for an input field. Label can be placed before or after the field.

[Official Documentation](https://daisyui.com/components/label/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `label` | component | Label element |
| `floating-label` | component | Floating label wrapper |
| `label-text` | part | Label text content |
| `label-text-alt` | part | Alternative label text (helper text) |

## Basic Syntax

### Regular Label

```html
<label class="input">
  <span class="label">{label text}</span>
  <input type="text" placeholder="Type here" />
</label>
```

### Floating Label

```html
<label class="floating-label">
  <input type="text" placeholder="Type here" class="input" />
  <span>{label text}</span>
</label>
```

## Examples

### Basic Label with Input

```html
<label class="input input-bordered flex items-center gap-2">
  <span class="label-text">Email</span>
  <input type="text" placeholder="your@email.com" />
</label>
```

### Label Above Input

```html
<div class="form-control">
  <label class="label">
    <span class="label-text">Your email</span>
  </label>
  <input type="text" placeholder="your@email.com" class="input input-bordered" />
</div>
```

### Label with Helper Text

```html
<div class="form-control">
  <label class="label">
    <span class="label-text">Password</span>
    <span class="label-text-alt">Minimum 8 characters</span>
  </label>
  <input type="password" placeholder="Password" class="input input-bordered" />
  <label class="label">
    <span class="label-text-alt">Forgot password?</span>
  </label>
</div>
```

### Label with Checkbox

```html
<label class="label cursor-pointer justify-start gap-4">
  <input type="checkbox" class="checkbox checkbox-primary" />
  <span class="label-text">Remember me</span>
</label>
```

### Floating Label

```html
<label class="input input-bordered flex items-center gap-2">
  <input type="text" class="grow" placeholder=" " />
  <span class="label-text">Username</span>
</label>
```

### Floating Label with Floating Label Component

```html
<label class="floating-label">
  <input type="text" placeholder=" " class="input input-bordered" />
  <span>Username</span>
</label>
```

### Label with Radio

```html
<div class="form-control">
  <label class="label cursor-pointer">
    <span class="label-text">Option 1</span>
    <input type="radio" name="options" class="radio radio-primary" />
  </label>
  <label class="label cursor-pointer">
    <span class="label-text">Option 2</span>
    <input type="radio" name="options" class="radio radio-primary" />
  </label>
</div>
```

### Label with Icon

```html
<label class="input input-bordered flex items-center gap-2">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" class="w-4 h-4 opacity-70">
    <path d="M8 8a3 3 0 1 0 0-6 3 3 0 0 0 0 6ZM12.735 14c.618 0 1.093-.561.872-1.139a6.002 6.002 0 0 0-11.215 0c-.22.578.254 1.139.872 1.139h9.47Z" />
  </svg>
  <input type="text" class="grow" placeholder="Username" />
  <span class="label-text-alt">Required</span>
</label>
```

## Rules

1. The `input` class is for styling the parent element which contains the input field and label
2. The label itself does not have the `input` class
3. Use `floating-label` for the parent of an input field and a span that floats above the input field when focused
4. Use `label-text` for main label content
5. Use `label-text-alt` for helper text or secondary information
6. Combine with `cursor-pointer` for clickable labels

## Related Components

- [Input](./input.md) - For text input fields
- [Checkbox](./checkbox.md) - For checkbox labels
- [Radio](./radio.md) - For radio labels
- [Fieldset](./fieldset.md) - For grouping form elements
