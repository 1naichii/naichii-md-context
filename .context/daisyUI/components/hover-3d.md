# Hover 3D · daisyUI

Hover 3D is a wrapper component that adds a 3D hover effect to its content. When you hover over the component, it tilts and rotates based on the mouse position, creating an interactive 3D effect.

[Official Documentation](https://daisyui.com/components/hover-3d/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `hover-3d` | component | 3D hover effect wrapper |

## Basic Syntax

```html
<div class="hover-3d my-12 mx-2">
  <figure class="max-w-100 rounded-2xl">
    <img src="https://img.daisyui.com/images/stock/creditcard.webp" alt="Tailwind CSS 3D card" />
  </figure>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

## Examples

### Basic Hover 3D Card

```html
<div class="hover-3d my-12 mx-2">
  <figure class="max-w-100 rounded-2xl">
    <img src="https://img.daisyui.com/images/stock/creditcard.webp" alt="Credit card" />
  </figure>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

### Hover 3D with Image

```html
<div class="hover-3d my-8">
  <figure class="rounded-xl overflow-hidden shadow-lg">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" alt="Product" />
  </figure>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

### Hover 3D as Link

```html
<a href="/product" class="hover-3d block my-8">
  <figure class="rounded-xl overflow-hidden shadow-lg">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" alt="Product" />
  </figure>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</a>
```

### Hover 3D with Card Content

```html
<div class="hover-3d my-8">
  <div class="card bg-base-100 shadow-xl w-80">
    <figure>
      <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" alt="Product" />
    </figure>
    <div class="card-body">
      <h2 class="card-title">Product Name</h2>
      <p>Product description goes here</p>
    </div>
  </div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
  <div></div>
</div>
```

## Rules

1. `hover-3d` can be a `<div>` or an `<a>` element
2. `hover-3d` must have exactly 9 direct children:
   - First child: the main content (figure, card, etc.)
   - Other 8 children: empty `<div>` elements for hover zones
3. Content inside `hover-3d` should be non-interactive (no buttons, links, inputs, etc.)
4. If you want to make the entire card clickable, use a link for the whole `hover-3d` component instead of putting interactive elements inside it

## How It Works

`hover-3d` works by placing 8 hover zones on top of the content. Each zone detects mouse movement and applies a slight rotation to the content based on the mouse position within that zone. The combined effect of all 8 zones creates a smooth and responsive 3D tilt effect as the user moves their mouse over the component.

## Related Components

- [Card](./card.md) - For card content inside hover-3d
- [Mask](./mask.md) - For masking image shapes
