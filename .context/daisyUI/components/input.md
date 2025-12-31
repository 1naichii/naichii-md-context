# Input · daisyUI

Text Input is a simple input field.

[Official Documentation](https://daisyui.com/components/input/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `input` | component | Input field |
| `input-ghost` | style | Ghost style input |
| `input-neutral` | color | Neutral colored input |
| `input-primary` | color | Primary colored input |
| `input-secondary` | color | Secondary colored input |
| `input-accent` | color | Accent colored input |
| `input-info` | color | Info colored input |
| `input-success` | color | Success colored input |
| `input-warning` | color | Warning colored input |
| `input-error` | color | Error colored input |
| `input-xs` | size | Extra small input |
| `input-sm` | size | Small input |
| `input-md` | size | Medium input |
| `input-lg` | size | Large input |
| `input-xl` | size | Extra large input |

## Basic Syntax

```html
<input type="{type}" placeholder="Type here" class="input {MODIFIER}" />
```

## Examples

### Basic Input

```html
<input type="text" placeholder="Type here" class="input input-bordered w-full max-w-xs" />
```

### Input with Colors

```html
<input type="text" placeholder="Neutral" class="input input-bordered input-neutral w-full max-w-xs" />
<input type="text" placeholder="Primary" class="input input-bordered input-primary w-full max-w-xs" />
<input type="text" placeholder="Secondary" class="input input-bordered input-secondary w-full max-w-xs" />
<input type="text" placeholder="Accent" class="input input-bordered input-accent w-full max-w-xs" />
<input type="text" placeholder="Success" class="input input-bordered input-success w-full max-w-xs" />
<input type="text" placeholder="Warning" class="input input-bordered input-warning w-full max-w-xs" />
<input type="text" placeholder="Error" class="input input-bordered input-error w-full max-w-xs" />
<input type="text" placeholder="Info" class="input input-bordered input-info w-full max-w-xs" />
```

### Input with Sizes

```html
<input type="text" placeholder="XS" class="input input-bordered input-xs w-full max-w-xs" />
<input type="text" placeholder="SM" class="input input-bordered input-sm w-full max-w-xs" />
<input type="text" placeholder="MD" class="input input-bordered input-md w-full max-w-xs" />
<input type="text" placeholder="LG" class="input input-bordered input-lg w-full max-w-xs" />
<input type="text" placeholder="XL" class="input input-bordered input-xl w-full max-w-xs" />
```

### Ghost Input

```html
<input type="text" placeholder="Ghost" class="input input-ghost w-full max-w-xs" />
```

### Input with Label

```html
<label class="input input-bordered flex items-center gap-2">
  <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 16 16" fill="currentColor" class="w-4 h-4 opacity-70"><path d="M8 8a3 3 0 1 0 0-6 3 3 0 0 0 0 6ZM12.735 14c.618 0 1.093-.561.872-1.139a6.002 6.002 0 0 0-11.215 0c-.22.578.254 1.139.872 1.139h9.47Z" /></svg>
  <input type="text" class="grow" placeholder="Username" />
  <span class="badge badge-info">New</span>
</label>
```

### Input Types

```html
<input type="text" placeholder="Text" class="input input-bordered w-full max-w-xs" />
<input type="password" placeholder="Password" class="input input-bordered w-full max-w-xs" />
<input type="email" placeholder="Email" class="input input-bordered w-full max-w-xs" />
<input type="number" placeholder="Number" class="input input-bordered w-full max-w-xs" />
<input type="date" class="input input-bordered w-full max-w-xs" />
<input type="time" class="input input-bordered w-full max-w-xs" />
```

## Rules

1. {MODIFIER} is optional and can have one of each style/color/size class names
2. Can be used with any input field type (text, password, email, etc.)
3. Use `input` class for the parent when you have more than one element inside input
4. Use Tailwind utilities like `w-full max-w-xs` to control width

## Related Components

- [Label](./label.md) - For input labels
- [Fieldset](./fieldset.md) - For grouping form elements
- [Select](./select.md) - For select dropdowns
- [Textarea](./textarea.md) - For multi-line text input
