# Progress · daisyUI

Progress bar can be used to show the progress of a task or to show the passing of time.

[Official Documentation](https://daisyui.com/components/progress/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `progress` | component | Progress bar element |
| `progress-neutral` | color | Neutral colored progress |
| `progress-primary` | color | Primary colored progress |
| `progress-secondary` | color | Secondary colored progress |
| `progress-accent` | color | Accent colored progress |
| `progress-info` | color | Info colored progress |
| `progress-success` | color | Success colored progress |
| `progress-warning` | color | Warning colored progress |
| `progress-error` | color | Error colored progress |

## Basic Syntax

```html
<progress class="progress {MODIFIER}" value="50" max="100"></progress>
```

## Examples

### Basic Progress

```html
<progress class="progress w-56" value="0" max="100"></progress>
<progress class="progress w-56" value="10" max="100"></progress>
<progress class="progress w-56" value="40" max="100"></progress>
<progress class="progress w-56" value="70" max="100"></progress>
<progress class="progress w-56" value="100" max="100"></progress>
```

### Progress with Colors

```html
<progress class="progress progress-neutral w-56" value="40" max="100"></progress>
<progress class="progress progress-primary w-56" value="40" max="100"></progress>
<progress class="progress progress-secondary w-56" value="40" max="100"></progress>
<progress class="progress progress-accent w-56" value="40" max="100"></progress>
<progress class="progress progress-success w-56" value="40" max="100"></progress>
<progress class="progress progress-warning w-56" value="40" max="100"></progress>
<progress class="progress progress-error w-56" value="40" max="100"></progress>
<progress class="progress progress-info w-56" value="40" max="100"></progress>
```

### Progress with Different Widths

```html
<progress class="progress w-24" value="40" max="100"></progress>
<progress class="progress w-56" value="40" max="100"></progress>
<progress class="progress w-full" value="40" max="100"></progress>
```

### Progress in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Card title</h2>
    <p>Card description text</p>
    <progress class="progress progress-primary w-56" value="70" max="100"></progress>
  </div>
</div>
```

### Progress with Label

```html
<div class="flex flex-col w-56">
  <div class="flex justify-between mb-1">
    <span>Progress</span>
    <span>70%</span>
  </div>
  <progress class="progress progress-primary w-56" value="70" max="100"></progress>
</div>
```

### Animated Progress

```html
<progress class="progress progress-primary w-56" value="70" max="100"></progress>
<script>
  const progress = document.querySelector('.progress');
  let value = 0;
  setInterval(() => {
    value = (value + 10) % 110;
    progress.value = value;
  }, 1000);
</script>
```

### Indeterminate Progress

```html
<progress class="progress progress-primary w-56"></progress>
```

### Multiple Progress Bars

```html
<div class="flex flex-col gap-4 w-56">
  <div>
    <div class="mb-1">Upload</div>
    <progress class="progress progress-primary w-56" value="40" max="100"></progress>
  </div>
  <div>
    <div class="mb-1">Processing</div>
    <progress class="progress progress-secondary w-56" value="70" max="100"></progress>
  </div>
  <div>
    <div class="mb-1">Download</div>
    <progress class="progress progress-accent w-56" value="90" max="100"></progress>
  </div>
</div>
```

### Small Progress Bar

```html
<progress class="progress progress-error w-16" value="20" max="100"></progress>
```

## Rules

1. {MODIFIER} is optional and can have one of the color class names
2. You must specify `value` and `max` attributes
3. Use Tailwind utilities like `w-56`, `w-full` to control width
4. Omit `value` for an indeterminate progress bar

## Related Components

- [Radial Progress](./radial-progress.md) - For circular progress
- [Countdown](./countdown.md) - For countdown timers
