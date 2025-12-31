# Carousel · daisyUI

Carousel show images or content in a scrollable area.

[Official Documentation](https://daisyui.com/components/carousel/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `carousel` | component | Carousel container |
| `carousel-item` | part | Individual carousel item |
| `carousel-start` | modifier | Align to start |
| `carousel-center` | modifier | Align to center |
| `carousel-end` | modifier | Align to end |
| `carousel-horizontal` | direction | Horizontal (default) |
| `carousel-vertical` | direction | Vertical orientation |

## Basic Syntax

```html
<div class="carousel {MODIFIER}">
  {CONTENT}
</div>
```

## Examples

### Basic Carousel

```html
<div class="carousel rounded-box">
  <div class="carousel-item w-full">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="w-full" alt="Burger" />
  </div>
  <div class="carousel-item w-full">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="w-full" alt="Shoes" />
  </div>
  <div class="carousel-item w-full">
    <img src="https://img.daisyui.com/images/stock/photo-1585386959984-a4155224a1ad.webp" class="w-full" alt="Watch" />
  </div>
</div>
```

### Full Width Carousel

```html
<div class="carousel w-full">
  <div class="carousel-item w-full">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="w-full" alt="Tailwind CSS" />
  </div>
  <div class="carousel-item w-full">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="w-full" alt="Tailwind CSS" />
  </div>
</div>
```

### Vertical Carousel

```html
<div class="carousel carousel-vertical rounded-box h-96">
  <div class="carousel-item h-full">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="h-full w-full object-cover" alt="Burger" />
  </div>
  <div class="carousel-item h-full">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="h-full w-full object-cover" alt="Shoes" />
  </div>
</div>
```

### Snapped to Start

```html
<div class="carousel carousel-start rounded-box">
  <div class="carousel-item">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="rounded-box w-40" alt="Burger" />
  </div>
  <div class="carousel-item">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="rounded-box w-40" alt="Shoes" />
  </div>
</div>
```

### Snapped to Center

```html
<div class="carousel carousel-center rounded-box">
  <div class="carousel-item">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="rounded-box w-40" alt="Burger" />
  </div>
  <div class="carousel-item">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="rounded-box w-40" alt="Shoes" />
  </div>
</div>
```

### Snapped to End

```html
<div class="carousel carousel-end rounded-box">
  <div class="carousel-item">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="rounded-box w-40" alt="Burger" />
  </div>
  <div class="carousel-item">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="rounded-box w-40" alt="Shoes" />
  </div>
</div>
```

### Carousel with Different Item Widths

```html
<div class="carousel w-full">
  <div class="carousel-item w-1/2">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="w-full" alt="Half width" />
  </div>
  <div class="carousel-item w-1/3">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="w-full" alt="Third width" />
  </div>
  <div class="carousel-item w-1/4">
    <img src="https://img.daisyui.com/images/stock/photo-1585386959984-a4155224a1ad.webp" class="w-full" alt="Quarter width" />
  </div>
</div>
```

### Carousel with Cards

```html
<div class="carousel rounded-box">
  <div class="carousel-item w-80">
    <div class="card bg-base-100 shadow-xl">
      <figure><img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" alt="Shoes" /></figure>
      <div class="card-body">
        <h2 class="card-title">Product 1</h2>
        <p>Description for product 1</p>
      </div>
    </div>
  </div>
  <div class="carousel-item w-80">
    <div class="card bg-base-100 shadow-xl">
      <figure><img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" alt="Shoes" /></figure>
      <div class="card-body">
        <h2 class="card-title">Product 2</h2>
        <p>Description for product 2</p>
      </div>
    </div>
  </div>
</div>
```

### Carousel with Indicators

```html
<div class="carousel w-full">
  <div class="carousel-item w-full" id="slide1">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="w-full" alt="Burger" />
  </div>
  <div class="carousel-item w-full" id="slide2">
    <img src="https://img.daisyui.com/images/stock/photo-1568901346375-23c9450c58cd.webp" class="w-full" alt="Shoes" />
  </div>
  <div class="carousel-item w-full" id="slide3">
    <img src="https://img.daisyui.com/images/stock/photo-1585386959984-a4155224a1ad.webp" class="w-full" alt="Watch" />
  </div>
</div>
<div class="flex justify-center w-full py-2 gap-2">
  <a href="#slide1" class="btn btn-xs">1</a>
  <a href="#slide2" class="btn btn-xs">2</a>
  <a href="#slide3" class="btn btn-xs">3</a>
</div>
```

### Carousel with Navigation

```html
<div class="carousel w-full relative">
  <div class="carousel-item w-full">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="w-full" alt="Burger" />
  </div>
</div>
<div class="absolute left-0 top-1/2 -translate-y-1/2">
  <a href="#prev" class="btn btn-circle btn-ghost">❮</a>
</div>
<div class="absolute right-0 top-1/2 -translate-y-1/2">
  <a href="#next" class="btn btn-circle btn-ghost">❯</a>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier/direction class names
2. Content is a list of `carousel-item` divs: `<div class="carousel-item"></div>`
3. To create a full-width carousel, add `w-full` to each carousel item
4. Use Tailwind utilities to control item sizes
5. Use ID anchors to create navigation and indicators

## Related Components

- [Diff](./diff.md) - For comparing two images
- [Image](https://daisyui.com/components/image/) - For image components
