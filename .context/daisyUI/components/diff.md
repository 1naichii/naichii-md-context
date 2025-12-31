# Diff · daisyUI

Diff component shows a side-by-side comparison of two items.

[Official Documentation](https://daisyui.com/components/diff/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `diff` | component | Diff container |
| `diff-item-1` | part | First item in comparison |
| `diff-item-2` | part | Second item in comparison |
| `diff-resizer` | part | Resizer handle between items |

## Basic Syntax

```html
<figure class="diff">
  <div class="diff-item-1">{item1}</div>
  <div class="diff-item-2">{item2}</div>
  <div class="diff-resizer"></div>
</figure>
```

## Examples

### Basic Diff

```html
<figure class="diff">
  <div class="diff-item-1">
    <img src="https://img.daisyui.com/images/stock/photo-1564466849369-4ead5e4f0645.webp" alt="Before" />
  </div>
  <div class="diff-item-2">
    <img src="https://img.daisyui.com/images/stock/photo-1634157703702-3c124b455499.webp" alt="After" />
  </div>
  <div class="diff-resizer"></div>
</figure>
```

### Diff with Aspect Ratio

```html
<figure class="diff aspect-16/9">
  <div class="diff-item-1">
    <img src="https://img.daisyui.com/images/stock/photo-1564466849369-4ead5e4f0645.webp" alt="Before" />
  </div>
  <div class="diff-item-2">
    <img src="https://img.daisyui.com/images/stock/photo-1634157703702-3c124b455499.webp" alt="After" />
  </div>
  <div class="diff-resizer"></div>
</figure>
```

### Diff with Text Content

```html
<figure class="diff">
  <div class="diff-item-1">
    <div class="grid bg-base-200 place-items-center">
      <span class="text-4xl font-bold">Before</span>
    </div>
  </div>
  <div class="diff-item-2">
    <div class="grid bg-primary text-primary-content place-items-center">
      <span class="text-4xl font-bold">After</span>
    </div>
  </div>
  <div class="diff-resizer"></div>
</figure>
```

### Diff with Cards

```html
<figure class="diff">
  <div class="diff-item-1">
    <div class="card bg-base-100 shadow-xl">
      <div class="card-body">
        <h2 class="card-title">Before</h2>
        <p>This is the original version</p>
      </div>
    </div>
  </div>
  <div class="diff-item-2">
    <div class="card bg-primary text-primary-content shadow-xl">
      <div class="card-body">
        <h2 class="card-title">After</h2>
        <p>This is the improved version</p>
      </div>
    </div>
  </div>
  <div class="diff-resizer"></div>
</figure>
```

### Diff with Colored Backgrounds

```html
<figure class="diff">
  <div class="diff-item-1">
    <div class="grid bg-base-200 place-items-center w-full h-full">
      <span class="text-2xl">Original</span>
    </div>
  </div>
  <div class="diff-item-2">
    <div class="grid bg-accent text-accent-content place-items-center w-full h-full">
      <span class="text-2xl">Modified</span>
    </div>
  </div>
  <div class="diff-resizer"></div>
</figure>
```

### Diff Container with Fixed Size

```html
<figure class="diff w-full max-w-4xl h-96">
  <div class="diff-item-1">
    <img src="https://img.daisyui.com/images/stock/photo-1564466849369-4ead5e4f0645.webp" alt="Before" />
  </div>
  <div class="diff-item-2">
    <img src="https://img.daisyui.com/images/stock/photo-1634157703702-3c124b455499.webp" alt="After" />
  </div>
  <div class="diff-resizer"></div>
</figure>
```

## Rules

1. To maintain aspect ratio, add `aspect-16/9` or other aspect ratio classes to `<figure class="diff">` element
2. The `diff-resizer` is the draggable handle between the two items
3. Both `diff-item-1` and `diff-item-2` should have the same dimensions for best results
4. Use Tailwind utility classes to set custom widths and heights

## Related Components

- [Carousel](./carousel.md) - For showing multiple images
- [Image](https://daisyui.com/components/image/) - For image components
