# Indicator · daisyUI

Indicators are used to place an element on the corner of another element.

[Official Documentation](https://daisyui.com/components/indicator/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `indicator` | component | Indicator container |
| `indicator-item` | part | Indicator element |
| `indicator-start` | placement | Left position |
| `indicator-center` | placement | Center position |
| `indicator-end` | placement | Right position |
| `indicator-top` | placement | Top position |
| `indicator-middle` | placement | Middle position |
| `indicator-bottom` | placement | Bottom position |

## Basic Syntax

```html
<div class="indicator">
  <span class="indicator-item">{indicator content}</span>
  <div>{main content}</div>
</div>
```

## Examples

### Basic Indicator

```html
<div class="indicator">
  <span class="indicator-item badge badge-secondary">new</span>
  <button class="btn">Button with indicator</button>
</div>
```

### Indicator on Avatar

```html
<div class="indicator">
  <span class="indicator-item badge badge-success">online</span>
  <div class="avatar">
    <div class="w-12 rounded">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
</div>
```

### Indicator with Different Positions

```html
<div class="indicator">
  <span class="indicator-item badge badge-primary indicator-top indicator-start">Top Left</span>
  <button class="btn btn-outline">Top Left</button>
</div>
<div class="indicator">
  <span class="indicator-item badge badge-secondary indicator-top indicator-end">Top Right</span>
  <button class="btn btn-outline">Top Right</button>
</div>
<div class="indicator">
  <span class="indicator-item badge badge-accent indicator-bottom indicator-start">Bottom Left</span>
  <button class="btn btn-outline">Bottom Left</button>
</div>
<div class="indicator">
  <span class="indicator-item badge badge-info indicator-bottom indicator-end">Bottom Right</span>
  <button class="btn btn-outline">Bottom Right</button>
</div>
```

### Center Indicator

```html
<div class="indicator">
  <span class="indicator-item badge badge-warning indicator-center indicator-middle">Center</span>
  <button class="btn btn-outline">Centered</button>
</div>
```

### Indicator on Card

```html
<div class="indicator">
  <span class="indicator-item badge badge-secondary">99+</span>
  <div class="card bg-base-100 w-96 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Card with indicator</h2>
      <p>Card content goes here</p>
    </div>
  </div>
</div>
```

### Indicator on Icon

```html
<div class="indicator">
  <span class="indicator-item badge badge-error">!</span>
  <button class="btn btn-circle btn-ghost">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 17h5l-1.405-1.405A2.032 2.032 0 0118 14.158V11a6.002 6.002 0 00-4-5.659V5a2 2 0 10-4 0v.341C7.67 6.165 6 8.388 6 11v3.159c0 .538-.214 1.055-.595 1.436L4 17h5m6 0v1a3 3 0 11-6 0v-1m6 0H9"></path></svg>
  </button>
</div>
```

### Multiple Indicators

```html
<div class="indicator">
  <span class="indicator-item badge badge-primary indicator-top indicator-start">1</span>
  <span class="indicator-item badge badge-secondary indicator-bottom indicator-end">2</span>
  <div class="card bg-base-100 w-80 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Multiple indicators</h2>
      <p>Card with multiple indicator badges</p>
    </div>
  </div>
</div>
```

### Indicator with Button Action

```html
<div class="indicator">
  <span class="indicator-item indicator-bottom indicator-end">
    <button class="btn btn-xs btn-circle btn-error">✕</button>
  </span>
  <div class="card bg-base-100 w-80 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Removable item</h2>
      <p>Click the X to remove</p>
    </div>
  </div>
</div>
```

### Colored Indicator

```html
<div class="indicator">
  <span class="indicator-item indicator-center indicator-middle bg-primary text-primary-content rounded-full w-8 h-8">5</span>
  <div class="avatar">
    <div class="w-16 rounded">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
</div>
```

### Indicator with Custom Content

```html
<div class="indicator">
  <span class="indicator-item indicator-top indicator-end bg-error text-error-content rounded-lg px-2">
    <div class="flex items-center gap-1">
      <span class="text-xs">HOT</span>
    </div>
  </span>
  <div class="card bg-base-100 w-80 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Featured item</h2>
      <p>This is a featured item with custom indicator</p>
    </div>
  </div>
</div>
```

### Indicator on Input

```html
<div class="indicator">
  <span class="indicator-item badge badge-warning">!</span>
  <input type="text" placeholder="Type here" class="input input-bordered w-full max-w-xs" />
</div>
```

## Rules

1. Add all indicator elements (with `indicator-item` class) before the main content
2. {placement} is optional and can have one of each horizontal/vertical class names. Default is `indicator-end indicator-top`
3. Use with any element - buttons, cards, avatars, inputs, etc.
4. Combine with badge for simple indicators

## Related Components

- [Badge](./badge.md) - For badges
- [Avatar](./avatar.md) - For avatars with status
