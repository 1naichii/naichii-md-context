# Loading · daisyUI

Loading shows an animation to indicate that something is loading.

[Official Documentation](https://daisyui.com/components/loading/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `loading` | component | Loading spinner |
| `loading-spinner` | style | Spinner style |
| `loading-dots` | style | Dots style |
| `loading-ring` | style | Ring style |
| `loading-ball` | style | Ball style |
| `loading-bars` | style | Bars style |
| `loading-infinity` | style | Infinity style |
| `loading-xs` | size | Extra small loading |
| `loading-sm` | size | Small loading |
| `loading-md` | size | Medium loading |
| `loading-lg` | size | Large loading |
| `loading-xl` | size | Extra large loading |

## Basic Syntax

```html
<span class="loading {MODIFIER}"></span>
```

## Examples

### Basic Loading

```html
<span class="loading loading-spinner"></span>
```

### Loading with Styles

```html
<span class="loading loading-spinner"></span>
<span class="loading loading-dots"></span>
<span class="loading loading-ring"></span>
<span class="loading loading-ball"></span>
<span class="loading loading-bars"></span>
<span class="loading loading-infinity"></span>
```

### Loading with Colors

```html
<span class="loading loading-spinner text-primary"></span>
<span class="loading loading-spinner text-secondary"></span>
<span class="loading loading-spinner text-accent"></span>
<span class="loading loading-spinner text-neutral"></span>
<span class="loading loading-spinner text-success"></span>
<span class="loading loading-spinner text-warning"></span>
<span class="loading loading-spinner text-info"></span>
<span class="loading loading-spinner text-error"></span>
```

### Loading with Sizes

```html
<span class="loading loading-spinner loading-xs"></span>
<span class="loading loading-spinner loading-sm"></span>
<span class="loading loading-spinner loading-md"></span>
<span class="loading loading-spinner loading-lg"></span>
<span class="loading loading-spinner loading-xl"></span>
```

### Loading with Text

```html
<span class="loading loading-spinner"></span>
<span class="loading loading-dots"></span>
<span class="loading loading-ring"></span>
<span class="loading loading-ball"></span>
<span class="loading loading-bars"></span>
<span class="loading loading-infinity"></span>
```

### Loading in Button

```html
<button class="btn btn-primary">
  <span class="loading loading-spinner"></span>
  Loading...
</button>
```

### Loading in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body items-center text-center">
    <span class="loading loading-ring loading-lg"></span>
    <p>Loading data...</p>
  </div>
</div>
```

### Full Page Loading

```html
<div class="flex min-h-screen items-center justify-center">
  <span class="loading loading-spinner loading-lg"></span>
</div>
```

### Loading Overlay

```html
<div class="relative">
  <div class="card bg-base-100 w-96 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Card Title</h2>
      <p>Card content goes here</p>
    </div>
  </div>
  <div class="absolute inset-0 bg-base-100/80 flex items-center justify-center rounded-lg">
    <span class="loading loading-spinner loading-lg"></span>
  </div>
</div>
```

### Inline Loading

```html
<p>
  <span class="loading loading-dots loading-sm"></span>
  Loading your data...
</p>
```

### Colored Loading Spinners

```html
<span class="loading loading-spinner text-primary"></span>
<span class="loading loading-spinner text-secondary"></span>
<span class="loading loading-spinner text-accent"></span>
<span class="loading loading-spinner text-success"></span>
<span class="loading loading-spinner text-warning"></span>
<span class="loading loading-spinner text-error"></span>
<span class="loading loading-spinner text-info"></span>
```

### Different Loading Styles with Colors

```html
<span class="loading loading-spinner text-primary"></span>
<span class="loading loading-dots text-secondary"></span>
<span class="loading loading-ring text-accent"></span>
<span class="loading loading-ball text-success"></span>
<span class="loading loading-bars text-warning"></span>
<span class="loading loading-infinity text-error"></span>
```

### Loading in Table

```html
<div class="overflow-x-auto">
  <table class="table">
    <thead>
      <tr>
        <th>Loading</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <span class="loading loading-dots"></span>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the style/size class names
2. Use text color utilities (like `text-primary`) to change color
3. Use size utilities to control dimensions
4. Loading elements are inline by default, use flex containers for centering

## Related Components

- [Skeleton](./skeleton.md) - For skeleton loading states
- [Progress](./progress.md) - For progress bars
- [Radial Progress](./radial-progress.md) - For circular progress
