# Swap · daisyUI

Swap allows you to toggle the visibility of two elements using a checkbox or a class name.

[Official Documentation](https://daisyui.com/components/swap/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `swap` | component | Swap container |
| `swap-on` | part | Content when active |
| `swap-off` | part | Content when inactive |
| `swap-indeterminate` | part | Content for indeterminate state |
| `swap-active` | modifier | Active state |
| `swap-rotate` | style | Rotate animation |
| `swap-flip` | style | Flip animation |

## Basic Syntax

### Using checkbox

```html
<label class="swap {MODIFIER}">
  <input type="checkbox" />
  <div class="swap-on">{content when active}</div>
  <div class="swap-off">{content when inactive}</div>
</label>
```

### Using class name

```html
<div class="swap {MODIFIER}">
  <div class="swap-on">{content when active}</div>
  <div class="swap-off">{content when inactive}</div>
</div>
```

## Examples

### Basic Swap

```html
<label class="swap swap-rotate">
  <input type="checkbox" />
  <div class="swap-on">😈</div>
  <div class="swap-off">😇</div>
</label>
```

### Swap with Rotate Animation

```html
<label class="swap swap-rotate">
  <input type="checkbox" />
  <div class="swap-on">🌙</div>
  <div class="swap-off">☀️</div>
</label>
```

### Swap with Flip Animation

```html
<label class="swap swap-flip">
  <input type="checkbox" />
  <div class="swap-on">ON</div>
  <div class="swap-off">OFF</div>
</label>
```

### Swap with Icons

```html
<label class="swap swap-rotate text-primary">
  <input type="checkbox" />
  <svg class="swap-on fill="none" viewBox="0 0 24 24" stroke="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-10 w-10"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12.79A9 9 0 1111.21 3 7 7 0 0021 12.79z"></path></svg>
  <svg class="swap-off fill="none" viewBox="0 0 24 24" stroke="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-10 w-10"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
</label>
```

### Swap with Buttons

```html
<label class="swap btn btn-square btn-primary">
  <input type="checkbox" />
  <div class="swap-on">ON</div>
  <div class="swap-off">OFF</div>
</label>
```

### Controlled Swap (JavaScript)

```html
<div id="mySwap" class="swap swap-flip">
  <div class="swap-on">FLIPPED</div>
  <div class="swap-off">NORMAL</div>
</div>
<button class="btn btn-sm mt-2" onclick="toggleSwap()">Toggle</button>
<script>
  function toggleSwap() {
    document.getElementById('mySwap').classList.toggle('swap-active');
  }
</script>
```

### Swap with Indeterminate State

```html
<label class="swap swap-rotate">
  <input type="checkbox" />
  <div class="swap-on">YES</div>
  <div class="swap-off">NO</div>
  <div class="swap-indeterminate">MAYBE</div>
</label>
```

### Color Theme Toggle

```html
<label class="swap swap-rotate btn btn-ghost btn-circle">
  <input type="checkbox" />
  <svg class="swap-on fill="none" viewBox="0 0 24 24" stroke="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
  <svg class="swap-off fill="none" viewBox="0 0 24 24" stroke="currentColor" xmlns="http://www.w3.org/2000/svg" class="h-6 w-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M20.354 15.354A9 9 0 018.646 3.646 9.003 9.003 0 0012 21a9.003 9.003 0 008.354-5.646z"></path></svg>
</label>
```

### Swap with Different Sizes

```html
<label class="swap swap-rotate text-4xl">
  <input type="checkbox" />
  <div class="swap-on">🌙</div>
  <div class="swap-off">☀️</div>
</label>
<label class="swap swap-rotate text-6xl">
  <input type="checkbox" />
  <div class="swap-on">🌙</div>
  <div class="swap-off">☀️</div>
</label>
```

### Swap with Images

```html
<label class="swap swap-flip">
  <input type="checkbox" />
  <div class="swap-on">
    <img src="https://img.daisyui.com/images/stock/photo-1564466849369-4ead5e4f0645.webp" alt="After" class="w-32 h-32 object-cover rounded-lg" />
  </div>
  <div class="swap-off">
    <img src="https://img.daisyui.com/images/stock/photo-1634157703702-3c124b455499.webp" alt="Before" class="w-32 h-32 object-cover rounded-lg" />
  </div>
</label>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier/style class names
2. Use only a hidden checkbox to control swap state or add/remove the `swap-active` class using JS to control state
3. To show something when the checkbox is indeterminate, use `swap-indeterminate` class
4. Use `swap-rotate` for rotation animation
5. Use `swap-flip` for flip animation

## Related Components

- [Toggle](./toggle.md) - For toggle-style switches
- [Checkbox](./checkbox.md) - For standard checkboxes
