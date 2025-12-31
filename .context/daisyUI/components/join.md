# Join · daisyUI

Join is a container for grouping multiple items, it can be used to group buttons, inputs, etc. Join applies border radius to the first and last item. Join can be used to create a horizontal or vertical list of items.

[Official Documentation](https://daisyui.com/components/join/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `join` | component | Join container |
| `join-item` | part | Individual item in join |
| `join-vertical` | direction | Vertical layout |
| `join-horizontal` | direction | Horizontal layout (default) |

## Basic Syntax

```html
<div class="join {MODIFIER}">
  {CONTENT}
</div>
```

## Examples

### Basic Join

```html
<div class="join">
  <button class="btn join-item">Button 1</button>
  <button class="btn join-item">Button 2</button>
  <button class="btn join-item">Button 3</button>
</div>
```

### Join with Inputs

```html
<div class="join">
  <input class="input join-item" placeholder="Email" />
  <button class="btn join-item btn-primary">Subscribe</button>
</div>
```

### Vertical Join

```html
<div class="join join-vertical">
  <button class="btn join-item">Top</button>
  <button class="btn join-item">Middle</button>
  <button class="btn join-item">Bottom</button>
</div>
```

### Join with Radio Buttons

```html
<div class="join">
  <input class="btn join-item" type="radio" name="options" aria-label="Option 1" />
  <input class="btn join-item" type="radio" name="options" aria-label="Option 2" />
  <input class="btn join-item" type="radio" name="options" aria-label="Option 3" />
</div>
```

### Join with Checkboxes

```html
<div class="join">
  <input class="btn join-item" type="checkbox" aria-label="Checkbox 1" />
  <input class="btn join-item" type="checkbox" aria-label="Checkbox 2" />
  <input class="btn join-item" type="checkbox" aria-label="Checkbox 3" />
</div>
```

### Responsive Join

```html
<div class="join join-vertical lg:join-horizontal">
  <button class="btn join-item">Button 1</button>
  <button class="btn join-item">Button 2</button>
  <button class="btn join-item">Button 3</button>
</div>
```

### Join with Different Button Styles

```html
<div class="join">
  <button class="btn join-item">1</button>
  <button class="btn join-item btn-active">2</button>
  <button class="btn join-item">3</button>
  <button class="btn join-item">...</button>
  <button class="btn join-item">99</button>
</div>
```

### Join with Icons

```html
<div class="join">
  <button class="btn join-item">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7"></path></svg>
  </button>
  <button class="btn join-item">1</button>
  <button class="btn join-item btn-active">2</button>
  <button class="btn join-item">3</button>
  <button class="btn join-item">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"></path></svg>
  </button>
</div>
```

### Join with Select

```html
<div class="join">
  <select class="select select-bordered join-item">
    <option disabled selected>Filter</option>
    <option>Option 1</option>
    <option>Option 2</option>
  </select>
  <input class="input input-bordered join-item" placeholder="Search" />
  <button class="btn btn-primary join-item">Search</button>
</div>
```

### Colored Join

```html
<div class="join">
  <button class="btn join-item btn-primary">1</button>
  <button class="btn join-item btn-primary">2</button>
  <button class="btn join-item btn-active btn-primary">3</button>
  <button class="btn join-item btn-primary">4</button>
</div>
```

### Join with Badge

```html
<div class="join">
  <button class="btn join-item">
    Inbox
    <div class="badge badge-secondary">99</div>
  </button>
  <button class="btn join-item">
    Sent
    <div class="badge badge-primary">5</div>
  </button>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the direction class names
2. Any direct child of the join element will get joined together
3. Any element with `join-item` will be affected
4. Use `lg:join-horizontal` for responsive layouts

## Related Components

- [Button](./button.md) - For button styling
- [Input](./input.md) - For input fields
- [Pagination](./pagination.md) - For pagination with join
