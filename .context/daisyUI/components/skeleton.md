# Skeleton · daisyUI

Skeleton is a component that can be used to show a loading state.

[Official Documentation](https://daisyui.com/components/skeleton/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `skeleton` | component | Skeleton element |
| `skeleton-text` | modifier | Skeleton text variant |

## Basic Syntax

```html
<div class="skeleton"></div>
```

## Examples

### Basic Skeleton

```html
<div class="skeleton w-12 h-12 rounded-full"></div>
```

### Skeleton Text

```html
<div class="skeleton h-4 w-full"></div>
<div class="skeleton h-4 w-full max-w-xs"></div>
<div class="skeleton h-4 w-3/4"></div>
```

### Skeleton with Text

```html
<div class="skeleton skeleton-text">Loading data...</div>
```

### Skeleton Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <figure class="px-10 pt-10">
    <div class="skeleton h-64 w-full"></div>
  </figure>
  <div class="card-body">
    <h2 class="card-title">
      <div class="skeleton h-8 w-32"></div>
    </h2>
    <div class="skeleton h-4 w-full"></div>
    <div class="skeleton h-4 w-full"></div>
    <div class="skeleton h-4 w-3/4"></div>
  </div>
</div>
```

### Skeleton Avatar

```html
<div class="flex items-center gap-4">
  <div class="skeleton w-16 h-16 rounded-full shrink-0"></div>
  <div class="flex flex-col gap-1">
    <div class="skeleton h-4 w-32"></div>
    <div class="skeleton h-4 w-24"></div>
  </div>
</div>
```

### Skeleton List

```html
<div class="flex flex-col gap-4">
  <div class="skeleton h-12 w-full"></div>
  <div class="skeleton h-12 w-full"></div>
  <div class="skeleton h-12 w-full"></div>
</div>
```

### Skeleton Table

```html
<div class="overflow-x-auto">
  <table class="table">
    <thead>
      <tr>
        <th><div class="skeleton h-4 w-20"></div></th>
        <th><div class="skeleton h-4 w-32"></div></th>
        <th><div class="skeleton h-4 w-24"></div></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><div class="skeleton h-4 w-12"></div></td>
        <td><div class="skeleton h-4 w-full"></div></td>
        <td><div class="skeleton h-4 w-16"></div></td>
      </tr>
      <tr>
        <td><div class="skeleton h-4 w-12"></div></td>
        <td><div class="skeleton h-4 w-full"></div></td>
        <td><div class="skeleton h-4 w-16"></div></td>
      </tr>
    </tbody>
  </table>
</div>
```

### Skeleton Form

```html
<div class="form-control w-full max-w-xs">
  <label class="label">
    <span class="label-text"><div class="skeleton h-4 w-24"></div></span>
  </label>
  <div class="skeleton h-10 w-full"></div>
  <label class="label">
    <span class="label-text-alt"><div class="skeleton h-3 w-32"></div></span>
  </label>
</div>
```

### Skeleton Stats

```html
<div class="stats shadow w-full">
  <div class="stat">
    <div class="skeleton h-12 w-32"></div>
    <div class="skeleton h-8 w-20 mt-2"></div>
    <div class="skeleton h-4 w-24 mt-2"></div>
  </div>
  <div class="stat">
    <div class="skeleton h-12 w-32"></div>
    <div class="skeleton h-8 w-20 mt-2"></div>
    <div class="skeleton h-4 w-24 mt-2"></div>
  </div>
  <div class="stat">
    <div class="skeleton h-12 w-32"></div>
    <div class="skeleton h-8 w-20 mt-2"></div>
    <div class="skeleton h-4 w-24 mt-2"></div>
  </div>
</div>
```

### Skeleton with Different Shapes

```html
<div class="flex gap-4">
  <div class="skeleton w-12 h-12 rounded-full"></div>
  <div class="skeleton w-12 h-12 rounded-box"></div>
  <div class="skeleton w-12 h-12"></div>
</div>
```

## Rules

1. Add `h-*` and `w-*` utility classes to set height and width
2. Use `skeleton-text` for text with loading effect
3. Skeleton works well with [Mask](./mask.md) classes for different shapes
4. Use `rounded`, `rounded-full`, or `rounded-box` for different border radius options
5. Combine with other components to create loading states

## Related Components

- [Loading](./loading.md) - For loading spinners
- [Mask](./mask.md) - For masking shapes
