# Hover Gallery · daisyUI

Hover Gallery is a container of images. The first image is visible by default and when you hover it horizontally, other images show up. Hover Gallery is useful for product cards in ecommerce sites, portfolios, or image galleries. Hover Gallery can include up to 10 images.

[Official Documentation](https://daisyui.com/components/hover-gallery/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `hover-gallery` | component | Gallery container with hover effect |

## Basic Syntax

```html
<figure class="hover-gallery max-w-60">
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-4.webp" />
</figure>
```

## Examples

### Basic Hover Gallery

```html
<figure class="hover-gallery max-w-60">
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-4.webp" />
</figure>
```

### Hover Gallery with Different Sizes

```html
<!-- Small -->
<figure class="hover-gallery max-w-40">
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" />
</figure>

<!-- Large -->
<figure class="hover-gallery max-w-80">
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" />
</figure>
```

### Hover Gallery with Product Card

```html
<div class="card bg-base-100 shadow-xl">
  <figure class="hover-gallery max-w-xs">
    <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" alt="Hat front" />
    <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" alt="Hat side" />
    <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" alt="Hat back" />
    <img src="https://img.daisyui.com/images/stock/daisyui-hat-4.webp" alt="Hat detail" />
  </figure>
  <div class="card-body">
    <h2 class="card-title">daisyUI Hat</h2>
    <p>Showcase your product from multiple angles</p>
    <div class="card-actions">
      <button class="btn btn-primary">Buy Now</button>
    </div>
  </div>
</div>
```

### Hover Gallery with Rounded Corners

```html
<figure class="hover-gallery max-w-60 rounded-xl overflow-hidden">
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" />
</figure>
```

### Hover Gallery with Shadow

```html
<figure class="hover-gallery max-w-60 shadow-lg">
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" />
</figure>
```

### Hover Gallery in Div

```html
<div class="hover-gallery max-w-60">
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-1.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-2.webp" />
  <img src="https://img.daisyui.com/images/stock/daisyui-hat-3.webp" />
</div>
```

## Rules

1. `hover-gallery` can be a `<div>` or a `<figure>` element
2. `hover-gallery` can include up to 10 images
3. `hover-gallery` needs a max width (e.g., `max-w-60`, `max-w-xs`) otherwise it fills the container width
4. Images must be same dimensions for proper alignment
5. All images should have the same aspect ratio for the best effect

## Use Cases

- **E-commerce product cards**: Show products from multiple angles
- **Portfolios**: Display different versions of a project
- **Image galleries**: Create interactive gallery previews
- **Color variations**: Show product in different colors

## Related Components

- [Card](./card.md) - For product cards
- [Image](https://daisyui.com/components/image/) - For single images
- [Carousel](./carousel.md) - For scrollable image galleries
