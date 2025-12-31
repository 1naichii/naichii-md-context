# Countdown · daisyUI

Countdown gives you a transition effect when you change a number between 0 to 999.

[Official Documentation](https://daisyui.com/components/countdown/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `countdown` | component | Countdown container |

## Basic Syntax

```html
<span class="countdown">
  <span style="--value:{number};">number</span>
</span>
```

## Examples

### Basic Countdown

```html
<span class="countdown">
  <span style="--value:15;">15</span>
</span>
```

### Countdown Timer

```html
<span class="countdown font-mono text-4xl">
  <span style="--value:10;">10</span>
</span>
```

### Countdown with Colons

```html>
<span class="countdown font-mono text-4xl">
  <span style="--value:10;">10</span>:
  <span style="--value:24;">24</span>:
  <span style="--value:58;">58</span>
</span>
```

### Countdown Days

```html
<span class="countdown font-mono text-4xl">
  <span style="--value:15;">15</span>days
</span>
```

### Multiple Countdowns

```html
<div class="grid grid-flow-col gap-5 text-center auto-cols-max">
  <div class="flex flex-col p-2 bg-neutral rounded-box text-neutral-content">
    <span class="countdown font-mono text-5xl">
      <span style="--value:15;"></span>
    </span>
    days
  </div>
  <div class="flex flex-col p-2 bg-neutral rounded-box text-neutral-content">
    <span class="countdown font-mono text-5xl">
      <span style="--value:10;"></span>
    </span>
    hours
  </div>
  <div class="flex flex-col p-2 bg-neutral rounded-box text-neutral-content">
    <span class="countdown font-mono text-5xl">
      <span style="--value:24;"></span>
    </span>
    min
  </div>
  <div class="flex flex-col p-2 bg-neutral rounded-box text-neutral-content">
    <span class="countdown font-mono text-5xl">
      <span style="--value:58;"></span>
    </span>
    sec
  </div>
</div>
```

### Countdown in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body items-center text-center">
    <h2 class="card-title">Offer Expires In</h2>
    <div class="grid grid-flow-col gap-5 text-center auto-cols-max">
      <div class="flex flex-col p-2 bg-neutral rounded-box text-neutral-content">
        <span class="countdown font-mono text-3xl">
          <span style="--value:2;"></span>
        </span>
        days
      </div>
      <div class="flex flex-col p-2 bg-neutral rounded-box text-neutral-content">
        <span class="countdown font-mono text-3xl">
          <span style="--value:15;"></span>
        </span>
        hours
      </div>
      <div class="flex flex-col p-2 bg-neutral rounded-box text-neutral-content">
        <span class="countdown font-mono text-3xl">
          <span style="--value:30;"></span>
        </span>
        min
      </div>
    </div>
    <button class="btn btn-primary">Get Offer</button>
  </div>
</div>
```

### Animated Countdown

```html
<span class="countdown font-mono text-4xl" id="countdown">
  <span style="--value:10;" id="countdown-value">10</span>
</span>
<script>
  let value = 10;
  const interval = setInterval(() => {
    value--;
    if (value < 0) {
      clearInterval(interval);
      return;
    }
    const el = document.getElementById('countdown-value');
    el.style.setProperty('--value', value);
    el.textContent = value;
    el.setAttribute('aria-label', value);
  }, 1000);
</script>
```

### Countdown with Different Styles

```html
<span class="countdown text-xl">
  <span style="--value:50;">50</span>
</span>
<span class="countdown text-3xl">
  <span style="--value:50;">50</span>
</span>
<span class="countdown text-5xl">
  <span style="--value:50;">50</span>
</span>
```

## Rules

1. The `--value` CSS variable and text must be a number between 0 and 999
2. You need to change the span text and the `--value` CSS variable using JavaScript
3. You need to add `aria-live="polite"` and `aria-label="{number}"` so screen readers can properly read changes
4. For animation, use JavaScript to update both the content and `--value` CSS variable

## Related Components

- [Progress](./progress.md) - For progress bars
- [Radial Progress](./radial-progress.md) - For circular progress
