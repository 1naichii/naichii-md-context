# Stack · daisyUI

Stack visually puts elements on top of each other.

[Official Documentation](https://daisyui.com/components/stack/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `stack` | component | Stack container |
| `stack-top` | modifier | Align items to top |
| `stack-bottom` | modifier | Align items to bottom |
| `stack-start` | modifier | Align items to start |
| `stack-end` | modifier | Align items to end |

## Basic Syntax

```html
<div class="stack {MODIFIER}">
  {CONTENT}
</div>
```

## Examples

### Basic Stack

```html
<div class="stack">
  <div class="alert">1</div>
  <div class="alert">2</div>
  <div class="alert">3</div>
</div>
```

### Stack with Cards

```html
<div class="stack">
  <div class="card bg-base-100 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Card 1</h2>
      <p>Card 1 content</p>
    </div>
  </div>
  <div class="card bg-primary text-primary-content shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Card 2</h2>
      <p>Card 2 content</p>
    </div>
  </div>
</div>
```

### Stack with Images

```html
<div class="stack">
  <img src="https://img.daisyui.com/images/stock/photo-1624926360231-54675e9e8eb9.webp" class="w-48 h-48 object-cover rounded-lg shadow-lg" alt="Image 1" />
  <img src="https://img.daisyui.com/images/stock/photo-1550684848-fac1c5b4e853.webp" class="w-48 h-48 object-cover rounded-lg shadow-lg" alt="Image 2" />
  <img src="https://img.daisyui.com/images/stock/photo-1579762715118-a6f1d4b934f1.webp" class="w-48 h-48 object-cover rounded-lg shadow-lg" alt="Image 3" />
</div>
```

### Stack with Fixed Size

```html
<div class="stack w-48 h-48">
  <div class="bg-primary text-primary-content rounded-box flex items-center justify-center">1</div>
  <div class="bg-secondary text-secondary-content rounded-box flex items-center justify-center">2</div>
  <div class="bg-accent text-accent-content rounded-box flex items-center justify-center">3</div>
</div>
```

### Stack Top Alignment

```html
<div class="stack stack-top">
  <div class="alert alert-info">Top 1</div>
  <div class="alert alert-warning">Top 2</div>
  <div class="alert alert-success">Top 3</div>
</div>
```

### Stack Bottom Alignment

```html
<div class="stack stack-bottom">
  <div class="alert alert-info">Bottom 1</div>
  <div class="alert alert-warning">Bottom 2</div>
  <div class="alert alert-success">Bottom 3</div>
</div>
```

### Stack Start Alignment

```html
<div class="stack stack-start">
  <div class="alert">Start 1</div>
  <div class="alert">Start 2</div>
  <div class="alert">Start 3</div>
</div>
```

### Stack End Alignment

```html
<div class="stack stack-end">
  <div class="alert">End 1</div>
  <div class="alert">End 2</div>
  <div class="alert">End 3</div>
</div>
```

### Stack with Text Overlay

```html
<div class="stack">
  <img src="https://img.daisyui.com/images/stock/photo-1624926360231-54675e9e8eb9.webp" class="w-64 h-64 object-cover rounded-xl" alt="Background" />
  <div class="bg-black/60 text-white rounded-xl p-4">
    <h3 class="text-lg font-bold">Overlay Text</h3>
    <p class="text-sm">Text overlay on image</p>
  </div>
</div>
```

### Stack with Buttons

```html
<div class="stack">
  <button class="btn btn-primary">Primary</button>
  <button class="btn btn-secondary">Secondary</button>
  <button class="btn btn-accent">Accent</button>
</div>
```

### Responsive Stack

```html
<div class="stack lg:stack-horizontal">
  <div class="alert">Item 1</div>
  <div class="alert">Item 2</div>
  <div class="alert">Item 3</div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier class names
2. You can use `w-*` and `h-*` classes to set the width and height of the stack, making all items the same size
3. Elements stack with slight offset for visual effect
4. Use alignment modifiers to control how items are positioned

## Related Components

- [Card](./card.md) - For cards with content
- [Join](./join.md) - For joined elements
