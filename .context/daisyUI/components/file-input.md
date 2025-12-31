# File Input · daisyUI

File Input is an input field for uploading files.

[Official Documentation](https://daisyui.com/components/file-input/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `file-input` | component | File input element |
| `file-input-ghost` | style | Ghost style file input |
| `file-input-neutral` | color | Neutral colored file input |
| `file-input-primary` | color | Primary colored file input |
| `file-input-secondary` | color | Secondary colored file input |
| `file-input-accent` | color | Accent colored file input |
| `file-input-info` | color | Info colored file input |
| `file-input-success` | color | Success colored file input |
| `file-input-warning` | color | Warning colored file input |
| `file-input-error` | color | Error colored file input |
| `file-input-xs` | size | Extra small file input |
| `file-input-sm` | size | Small file input |
| `file-input-md` | size | Medium file input |
| `file-input-lg` | size | Large file input |
| `file-input-xl` | size | Extra large file input |

## Basic Syntax

```html
<input type="file" class="file-input {MODIFIER}" />
```

## Examples

### Basic File Input

```html
<input type="file" class="file-input file-input-bordered w-full max-w-xs" />
```

### File Input with Colors

```html
<input type="file" class="file-input file-input-bordered file-input-neutral w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-primary w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-secondary w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-accent w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-success w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-warning w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-error w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-info w-full max-w-xs" />
```

### File Input with Sizes

```html
<input type="file" class="file-input file-input-bordered file-input-xs w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-sm w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-md w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-lg w-full max-w-xs" />
<input type="file" class="file-input file-input-bordered file-input-xl w-full max-w-xs" />
```

### Ghost File Input

```html
<input type="file" class="file-input file-input-ghost w-full max-w-xs" />
```

### File Input with Label

```html
<div class="form-control w-full max-w-xs">
  <label class="label">
    <span class="label-text">Upload a photo</span>
    <span class="label-text-alt">Alt label</span>
  </label>
  <input type="file" class="file-input file-input-bordered w-full max-w-xs" />
  <label class="label">
    <span class="label-text-alt">Max size 2MB</span>
    <span class="label-text-alt">JPG, PNG</span>
  </label>
</div>
```

### Disabled File Input

```html
<input type="file" class="file-input file-input-disabled w-full max-w-xs" disabled />
```

### Multiple File Input

```html
<input type="file" multiple class="file-input file-input-bordered w-full max-w-xs" />
```

### File Input with Accept Attribute

```html
<input type="file" accept="image/*" class="file-input file-input-bordered w-full max-w-xs" />
```

## Rules

1. {MODIFIER} is optional and can have one of each style/color/size class names
2. Use Tailwind utilities like `w-full max-w-xs` to control width
3. Use the `disabled` attribute to disable the file input
4. Use the `multiple` attribute to allow multiple file selection
5. Use the `accept` attribute to restrict file types

## Related Components

- [Input](./input.md) - For text input fields
- [Label](./label.md) - For file input labels
