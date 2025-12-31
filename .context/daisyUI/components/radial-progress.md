# Radial Progress · daisyUI

Radial progress can be used to show the progress of a task or to show the passing of time.

[Official Documentation](https://daisyui.com/components/radial-progress/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `radial-progress` | component | Radial progress element |

## Basic Syntax

```html
<div class="radial-progress" style="--value:70;" aria-valuenow="70" role="progressbar">70%</div>
```

## Examples

### Basic Radial Progress

```html
<div class="radial-progress" style="--value:70;" role="progressbar">70%</div>
```

### Radial Progress with Colors

```html
<div class="radial-progress text-primary" style="--value:70;" role="progressbar">70%</div>
<div class="radial-progress text-secondary" style="--value:70;" role="progressbar">70%</div>
<div class="radial-progress text-accent" style="--value:70;" role="progressbar">70%</div>
<div class="radial-progress text-success" style="--value:70;" role="progressbar">70%</div>
<div class="radial-progress text-warning" style="--value:70;" role="progressbar">70%</div>
<div class="radial-progress text-error" style="--value:70;" role="progressbar">70%</div>
<div class="radial-progress text-info" style="--value:70;" role="progressbar">70%</div>
```

### Radial Progress with Different Values

```html
<div class="radial-progress" style="--value:0;" role="progressbar">0%</div>
<div class="radial-progress" style="--value:20;" role="progressbar">20%</div>
<div class="radial-progress" style="--value:40;" role="progressbar">40%</div>
<div class="radial-progress" style="--value:60;" role="progressbar">60%</div>
<div class="radial-progress" style="--value:80;" role="progressbar">80%</div>
<div class="radial-progress" style="--value:100;" role="progressbar">100%</div>
```

### Radial Progress with Custom Size

```html
<div class="radial-progress" style="--value:70; --size:3rem;" role="progressbar">70%</div>
<div class="radial-progress" style="--value:70; --size:5rem;" role="progressbar">70%</div>
<div class="radial-progress" style="--value:70; --size:8rem;" role="progressbar">70%</div>
<div class="radial-progress" style="--value:70; --size:12rem;" role="progressbar">70%</div>
```

### Radial Progress with Custom Thickness

```html
<div class="radial-progress" style="--value:70; --thickness:2px;" role="progressbar">70%</div>
<div class="radial-progress" style="--value:70; --thickness:4px;" role="progressbar">70%</div>
<div class="radial-progress" style="--value:70; --thickness:6px;" role="progressbar">70%</div>
<div class="radial-progress" style="--value:70; --thickness:8px;" role="progressbar">70%</div>
```

### Radial Progress with Icon

```html
<div class="radial-progress text-success" style="--value:85;" role="progressbar">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="inline-block w-6 h-6 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 13l4 4L19 7"></path></svg>
</div>
```

### Radial Progress in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body items-center text-center">
    <h2 class="card-title">Download Progress</h2>
    <div class="radial-progress text-primary" style="--value:70;" role="progressbar">70%</div>
    <p class="py-2">Your download is almost complete</p>
    <button class="btn btn-primary">Continue</button>
  </div>
</div>
```

### Multiple Radial Progress

```html
<div class="flex gap-4">
  <div class="radial-progress text-primary" style="--value:70;" role="progressbar">70%</div>
  <div class="radial-progress text-secondary" style="--value:50;" role="progressbar">50%</div>
  <div class="radial-progress text-accent" style="--value:90;" role="progressbar">90%</div>
</div>
```

### Radial Progress without Text

```html
<div class="radial-progress" style="--value:70;" role="progressbar" aria-label="70% complete"></div>
```

### Animated Radial Progress

```html
<div class="radial-progress text-primary" style="--value:0;" id="myProgress" role="progressbar">0%</div>
<script>
  let progress = 0;
  const interval = setInterval(() => {
    progress += 10;
    if (progress > 100) {
      clearInterval(interval);
      return;
    }
    const el = document.getElementById('myProgress');
    el.style.setProperty('--value', progress);
    el.textContent = progress + '%';
    el.setAttribute('aria-valuenow', progress);
  }, 500);
</script>
```

## Rules

1. The `--value` CSS variable and text must be a number between 0 and 100
2. You need to add `aria-valuenow="{value}"` so screen readers can properly read value and also show that it's a progress element
3. Use `div` instead of `progress` because browsers can't show text inside progress tag
4. Use `--size` for setting size (default 5rem)
5. Use `--thickness` to set how thick the indicator is
6. For accessibility, always include `role="progressbar"` and `aria-valuenow` attributes

## Related Components

- [Progress](./progress.md) - For linear progress bars
- [Countdown](./countdown.md) - For countdown timers
