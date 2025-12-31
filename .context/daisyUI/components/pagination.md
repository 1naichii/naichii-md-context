# Pagination · daisyUI

Pagination is a group of buttons for navigating through pages.

[Official Documentation](https://daisyui.com/components/pagination/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `join` | component | Container for joined items |
| `join-item` | part | Individual item in join |

## Basic Syntax

```html
<div class="join">
  {CONTENT}
</div>
```

## Examples

### Basic Pagination

```html
<div class="join">
  <button class="join-item btn">«</button>
  <button class="join-item btn">1</button>
  <button class="join-item btn">2</button>
  <button class="join-item btn">3</button>
  <button class="join-item btn">»</button>
</div>
```

### Pagination with Active State

```html
<div class="join">
  <button class="join-item btn">«</button>
  <button class="join-item btn">1</button>
  <button class="join-item btn btn-active">2</button>
  <button class="join-item btn">3</button>
  <button class="join-item btn">»</button>
</div>
```

### Pagination with Disabled State

```html
<div class="join">
  <button class="join-item btn btn-disabled">«</button>
  <button class="join-item btn btn-active">1</button>
  <button class="join-item btn">2</button>
  <button class="join-item btn">3</button>
  <button class="join-item btn">»</button>
</div>
```

### Pagination with Outlined Style

```html
<div class="join">
  <button class="join-item btn btn-outline">«</button>
  <button class="join-item btn btn-outline">1</button>
  <button class="join-item btn btn-outline btn-active">2</button>
  <button class="join-item btn btn-outline">3</button>
  <button class="join-item btn btn-outline">»</button>
</div>
```

### Small Pagination

```html
<div class="join">
  <button class="join-item btn btn-sm">«</button>
  <button class="join-item btn btn-sm">1</button>
  <button class="join-item btn btn-sm btn-active">2</button>
  <button class="join-item btn btn-sm">3</button>
  <button class="join-item btn btn-sm">»</button>
</div>
```

### Large Pagination

```html
<div class="join">
  <button class="join-item btn btn-lg">«</button>
  <button class="join-item btn btn-lg">1</button>
  <button class="join-item btn btn-lg btn-active">2</button>
  <button class="join-item btn btn-lg">3</button>
  <button class="join-item btn btn-lg">»</button>
</div>
```

### Pagination with Many Pages

```html
<div class="join">
  <button class="join-item btn">«</button>
  <button class="join-item btn">1</button>
  <button class="join-item btn">...</button>
  <button class="join-item btn btn-active">4</button>
  <button class="join-item btn">...</button>
  <button class="join-item btn">10</button>
  <button class="join-item btn">»</button>
</div>
```

### Colored Pagination

```html
<div class="join">
  <button class="join-item btn btn-primary">«</button>
  <button class="join-item btn btn-primary">1</button>
  <button class="join-item btn btn-primary btn-active">2</button>
  <button class="join-item btn btn-primary">3</button>
  <button class="join-item btn btn-primary">»</button>
</div>
```

### Pagination with Icons

```html
<div class="join">
  <button class="join-item btn">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path></svg>
  </button>
  <button class="join-item btn btn-active">1</button>
  <button class="join-item btn">2</button>
  <button class="join-item btn">3</button>
  <button class="join-item btn">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path></svg>
  </button>
</div>
```

### Pagination with Ellipsis

```html
<div class="join">
  <button class="join-item btn">1</button>
  <button class="join-item btn btn-disabled">...</button>
  <button class="join-item btn">5</button>
  <button class="join-item btn btn-disabled">...</button>
  <button class="join-item btn">10</button>
</div>
```

### Vertical Pagination

```html
<div class="join join-vertical">
  <button class="join-item btn">«</button>
  <button class="join-item btn">1</button>
  <button class="join-item btn btn-active">2</button>
  <button class="join-item btn">3</button>
  <button class="join-item btn">»</button>
</div>
```

### Responsive Pagination

```html
<div class="hidden md:flex join">
  <button class="join-item btn">1</button>
  <button class="join-item btn btn-active">2</button>
  <button class="join-item btn">3</button>
  <button class="join-item btn">4</button>
  <button class="join-item btn">5</button>
</div>
<div class="flex md:hidden join">
  <button class="join-item btn">«</button>
  <button class="join-item btn btn-active">2 / 5</button>
  <button class="join-item btn">»</button>
</div>
```

## Rules

1. Use `join-item` for each button or link inside the pagination
2. Use `btn` class for styling pagination items
3. Use `btn-active` for the current page
4. Use `btn-disabled` for disabled states
5. Use responsive classes for adaptive layouts

## Related Components

- [Button](./button.md) - For button styling
- [Join](./join.md) - For joining elements together
