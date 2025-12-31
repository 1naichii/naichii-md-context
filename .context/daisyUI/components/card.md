# Card · daisyUI

Cards are used to group and display content.

[Official Documentation](https://daisyui.com/components/card/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `card` | component | Card container |
| `card-title` | part | Card title |
| `card-body` | part | Card body content area |
| `card-actions` | part | Card action buttons area |
| `card-border` | style | Bordered card style |
| `card-dash` | style | Dashed border card style |
| `card-side` | modifier | Side-by-side layout (image + content) |
| `image-full` | modifier | Full-width background image |
| `card-xs` | size | Extra small card |
| `card-sm` | size | Small card |
| `card-md` | size | Medium card |
| `card-lg` | size | Large card |
| `card-xl` | size | Extra large card |

## Basic Syntax

```html
<div class="card {MODIFIER}">
  <figure><img src="{image-url}" alt="{alt-text}" /></figure>
  <div class="card-body">
    <h2 class="card-title">{title}</h2>
    <p>{CONTENT}</p>
    <div class="card-actions">{actions}</div>
  </div>
</div>
```

## Examples

### Basic Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Card Title</h2>
    <p>Card description text goes here.</p>
    <button class="btn btn-primary">Buy Now</button>
  </div>
</div>
```

### Card with Image

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <figure><img src="https://img.daisyui.com/images/stock/photo-1606107557195-0e29a4b5b4aa.webp" alt="Shoes" /></figure>
  <div class="card-body">
    <h2 class="card-title">Shoes!</h2>
    <p>If a dog chews shoes whose shoes does he choose?</p>
    <div class="card-actions justify-end">
      <button class="btn btn-primary">Buy Now</button>
    </div>
  </div>
</div>
```

### Side Card

```html
<div class="card card-side bg-base-100 shadow-xl">
  <figure><img src="https://img.daisyui.com/images/stock/photo-1635805737707-575885ab0820.webp" alt="Movie" /></figure>
  <div class="card-body">
    <h2 class="card-title">New movie is released!</h2>
    <p>Click the button to watch on YouTube.</p>
    <div class="card-actions justify-end">
      <button class="btn btn-primary">Watch</button>
    </div>
  </div>
</div>
```

### Responsive Side Card

```html
<div class="card card-side bg-base-100 shadow-xl sm:card-horizontal">
  <figure><img src="https://img.daisyui.com/images/stock/photo-1635805737707-575885ab0820.webp" alt="Movie" /></figure>
  <div class="card-body">
    <h2 class="card-title">New movie is released!</h2>
    <p>Click the button to watch on YouTube.</p>
    <div class="card-actions justify-end">
      <button class="btn btn-primary">Watch</button>
    </div>
  </div>
</div>
```

### Full Image Card

```html
<div class="card w-96 bg-base-100 shadow-xl image-full">
  <figure><img src="https://img.daisyui.com/images/stock/photo-1606107557195-0e29a4b5b4aa.webp" alt="Shoes" /></figure>
  <div class="card-body">
    <h2 class="card-title">Shoes!</h2>
    <p>If a dog chews shoes whose shoes does he choose?</p>
    <div class="card-actions justify-end">
      <button class="btn btn-primary">Buy Now</button>
    </div>
  </div>
</div>
```

### Bordered Card

```html
<div class="card card-border bg-base-100 w-96">
  <div class="card-body">
    <h2 class="card-title">Bordered Card</h2>
    <p>Card with border style.</p>
    <button class="btn btn-outline btn-primary">Action</button>
  </div>
</div>
```

### Card with Badges

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">
      Card title
      <div class="badge badge-secondary">NEW</div>
    </h2>
    <p>If a dog chews shoes whose shoes does he choose?</p>
    <div class="card-actions justify-end">
      <div class="badge badge-outline">Fashion</div>
      <div class="badge badge-outline">Products</div>
    </div>
  </div>
</div>
```

### Card with Multiple Actions

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <figure><img src="https://img.daisyui.com/images/stock/photo-1606107557195-0e29a4b5b4aa.webp" alt="Shoes" /></figure>
  <div class="card-body">
    <h2 class="card-title">Shoes!</h2>
    <p>If a dog chews shoes whose shoes does he choose?</p>
    <div class="card-actions justify-between">
      <button class="btn btn-sm btn-ghost">Details</button>
      <button class="btn btn-sm btn-primary">Buy Now</button>
    </div>
  </div>
</div>
```

### Card Sizes

```html
<div class="card card-xs bg-base-100 shadow-xl">
  <div class="card-body"><h2 class="card-title">Extra Small</h2></div>
</div>
<div class="card card-sm bg-base-100 shadow-xl">
  <div class="card-body"><h2 class="card-title">Small</h2></div>
</div>
<div class="card card-md bg-base-100 shadow-xl">
  <div class="card-body"><h2 class="card-title">Medium</h2></div>
</div>
<div class="card card-lg bg-base-100 shadow-xl">
  <div class="card-body"><h2 class="card-title">Large</h2></div>
</div>
<div class="card card-xl bg-base-100 shadow-xl">
  <div class="card-body"><h2 class="card-title">Extra Large</h2></div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier class names and one of the size class names
2. `<figure>` and `<div class="card-body">` are optional
3. Can use `sm:card-horizontal` for responsive layouts
4. If image is placed after `card-body`, the image will be placed at the bottom

## Related Components

- [Badge](./badge.md) - For card badges
- [Button](./button.md) - For card actions
- [Image](https://daisyui.com/components/image/) - For card images
