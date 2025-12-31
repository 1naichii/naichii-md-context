# Hero · daisyUI

Hero is a component for displaying a large box or image with a title and description.

[Official Documentation](https://daisyui.com/components/hero/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `hero` | component | Main hero container |
| `hero-content` | part | Content wrapper for text and elements |
| `hero-overlay` | part | Overlay for background image |

## Basic Syntax

```html
<div class="hero {MODIFIER}">
  <div class="hero-content">{CONTENT}</div>
</div>
```

## Examples

### Basic Hero

```html
<div class="hero min-h-screen bg-base-200">
  <div class="hero-content text-center">
    <div class="max-w-md">
      <h1 class="text-5xl font-bold">Hello there</h1>
      <p class="py-6">Provident cupiditate voluptatem et in.</p>
      <button class="btn btn-primary">Get Started</button>
    </div>
  </div>
</div>
```

### Hero with Image

```html
<div class="hero min-h-screen" style="background-image: url(https://img.daisyui.com/images/stock/photo-1507148570839-b7b7b5cb7fb5.webp);">
  <div class="hero-overlay bg-opacity-60"></div>
  <div class="hero-content text-center text-neutral-content">
    <div class="max-w-md">
      <h1 class="mb-5 text-5xl font-bold">Hello there</h1>
      <p class="mb-5">Provident cupiditate voluptatem et in.</p>
      <button class="btn btn-primary">Get Started</button>
    </div>
  </div>
</div>
```

### Hero with Side Content

```html
<div class="hero min-h-screen bg-base-200">
  <div class="hero-content flex-col lg:flex-row-reverse">
    <img src="https://img.daisyui.com/images/stock/photo-1635805737707-575885ab0820.webp" class="max-w-sm rounded-lg shadow-2xl" />
    <div>
      <h1 class="text-5xl font-bold">Box Office News!</h1>
      <p class="py-6">Provident cupiditate voluptatem et in. Quaerat fugiat ut assumenda excepturi exercitationem quasi.</p>
      <button class="btn btn-primary">Get Started</button>
    </div>
  </div>
</div>
```

### Hero with Background Pattern

```html
<div class="hero min-h-screen" style="background-image: url(https://img.daisyui.com/images/stock/photo-1507148570839-b7b7b5cb7fb5.webp);">
  <div class="hero-overlay bg-opacity-60"></div>
  <div class="hero-content text-center text-neutral-content">
    <div class="max-w-md">
      <h1 class="mb-5 text-5xl font-bold">Welcome!</h1>
      <p class="mb-5">Provident cupiditate voluptatem et in.</p>
      <button class="btn btn-primary">Get Started</button>
    </div>
  </div>
</div>
```

### Inline Hero

```html
<div class="hero bg-base-200 py-10">
  <div class="hero-content text-center">
    <div class="max-w-md">
      <h1 class="text-4xl font-bold">Section Title</h1>
      <p class="py-6">Description text goes here.</p>
      <button class="btn btn-primary">Action</button>
    </div>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional
2. Use `hero-content` for the text content - it provides proper centering
3. Use `hero-overlay` inside the hero to overlay the background image with a color
4. Content can contain a `<figure>` element with images
5. Use `min-h-screen` for full-screen hero or custom heights for inline hero
6. Use `flex-col lg:flex-row` or `flex-col lg:flex-row-reverse` for side-by-side layout

## Related Components

- [Card](./card.md) - For smaller content boxes
- [Alert](./alert.md) - For highlighted messages
