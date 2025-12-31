# Mask · daisyUI

Mask crops the content of the element to common shapes. Use mask to create images and elements with unique shapes like circles, hexagons, stars, and more.

[Official Documentation](https://daisyui.com/components/mask/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `mask` | component | Mask container |
| `mask-squircle` | style | Squircle shape |
| `mask-heart` | style | Heart shape |
| `mask-hexagon` | style | Hexagon shape |
| `mask-hexagon-2` | style | Hexagon variant 2 |
| `mask-decagon` | style | Decagon shape |
| `mask-pentagon` | style | Pentagon shape |
| `mask-diamond` | style | Diamond shape |
| `mask-square` | style | Square shape |
| `mask-circle` | style | Circle shape |
| `mask-star` | style | Star shape |
| `mask-star-2` | style | Star variant 2 |
| `mask-triangle` | style | Triangle shape |
| `mask-triangle-2` | style | Triangle variant 2 |
| `mask-triangle-3` | style | Triangle variant 3 |
| `mask-triangle-4` | style | Triangle variant 4 |
| `mask-half-1` | modifier | Half shape variant 1 |
| `mask-half-2` | modifier | Half shape variant 2 |

## Basic Syntax

```html
<img class="mask {MODIFIER}" src="{image-url}" />
```

## Examples

### Circle Mask

```html
<img class="mask mask-circle" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
```

### Square Mask

```html
<img class="mask mask-square" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Profile" />
```

### Squircle Mask

```html
<img class="mask mask-squircle" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="User" />
```

### Heart Mask

```html
<img class="mask mask-heart w-24" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Favorite" />
```

### Hexagon Mask

```html
<img class="mask mask-hexagon" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Hexagon" />
```

### Diamond Mask

```html
<img class="mask mask-diamond" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Diamond" />
```

### Star Mask

```html
<img class="mask mask-star w-24" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Star" />
```

### Triangle Masks

```html
<div class="flex gap-4">
  <img class="mask mask-triangle" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Triangle" />
  <img class="mask mask-triangle-2" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Triangle 2" />
  <img class="mask mask-triangle-3" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Triangle 3" />
</div>
```

### Pentagon and Decagon

```html
<div class="flex gap-4">
  <img class="mask mask-pentagon" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Pentagon" />
  <img class="mask mask-decagon" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Decagon" />
</div>
```

### Custom Size Masks

```html
<div class="flex gap-4">
  <img class="mask mask-circle w-12 h-12" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Small" />
  <img class="mask mask-circle w-16 h-16" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Medium" />
  <img class="mask mask-circle w-24 h-24" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Large" />
</div>
```

### Mask with Non-Image Elements

```html
<div class="mask mask-hexagon bg-primary text-primary-content p-8 text-center">
  <div class="font-bold">Hexagon</div>
</div>
```

### Half Mask Variants

```html
<div class="flex gap-4">
  <img class="mask mask-circle mask-half-1" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Half 1" />
  <img class="mask mask-circle mask-half-2" src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Half 2" />
</div>
```

### Mask with Avatar

```html
<div class="avatar">
  <div class="mask mask-squircle w-24">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

### Mask on Card Image

```html
<div class="card bg-base-100 shadow-xl">
  <figure>
    <img class="mask mask-hexagon-2 w-48" src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" alt="Product" />
  </figure>
  <div class="card-body">
    <h2 class="card-title">Product Name</h2>
    <p>Description</p>
  </div>
</div>
```

## Rules

1. {MODIFIER} is required and can have one of the style/modifier class names
2. You can change the shape of any element using `mask` class names
3. You can set custom sizes using `w-*` and `h-*` utility classes
4. Masks work on images and other HTML elements

## Shape Guide

| Shape | Class |
|-------|-------|
| Circle | `mask-circle` |
| Square | `mask-square` |
| Rounded square | `mask-squircle` |
| Hexagon | `mask-hexagon`, `mask-hexagon-2` |
| Pentagon | `mask-pentagon` |
| Decagon | `mask-decagon` |
| Diamond | `mask-diamond` |
| Star | `mask-star`, `mask-star-2` |
| Triangle | `mask-triangle`, `mask-triangle-2`, `mask-triangle-3`, `mask-triangle-4` |
| Heart | `mask-heart` |

## Related Components

- [Avatar](./avatar.md) - For user avatars with masks
- [Image](https://daisyui.com/components/image/) - For image components
- [Card](./card.md) - For cards with masked images
