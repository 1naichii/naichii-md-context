# List · daisyUI

List is a vertical layout to display information in rows.

[Official Documentation](https://daisyui.com/components/list/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `list` | component | List container |
| `list-row` | part | Individual list row |
| `list-col-wrap` | modifier | Wrap item to next line |
| `list-col-grow` | modifier | Make item fill remaining space |

## Basic Syntax

```html
<ul class="list">
  <li class="list-row">{CONTENT}</li>
</ul>
```

## Examples

### Basic List

```html
<ul class="list">
  <li class="list-row">Item 1</li>
  <li class="list-row">Item 2</li>
  <li class="list-row">Item 3</li>
</ul>
```

### List with Multiple Columns

```html
<ul class="list">
  <li class="list-row">
    <div class="text-lg font-bold">Item 1</div>
    <div class="text-sm">Description for item 1</div>
    <div class="text-xs">Tag</div>
  </li>
  <li class="list-row">
    <div class="text-lg font-bold">Item 2</div>
    <div class="text-sm">Description for item 2</div>
    <div class="text-xs">Tag</div>
  </li>
</ul>
```

### List with Avatars

```html
<ul class="list">
  <li class="list-row">
    <div class="avatar placeholder">
      <div class="bg-primary text-primary-content rounded-full w-12">A</div>
    </div>
    <div class="flex-1">
      <div class="font-bold">Alice Freeman</div>
      <div class="text-sm opacity-50">Local Guide</div>
    </div>
    <button class="btn btn-square btn-ghost btn-xs">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6v6m0 0v6m0-6h6m-6 0h6"></path></svg>
    </button>
  </li>
</ul>
```

### List with Images

```html
<ul class="list">
  <li class="list-row">
    <img class="w-16 h-16 rounded-lg object-cover" src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" alt="Image" />
    <div class="flex-1">
      <div class="font-bold">Product Name</div>
      <div class="text-sm opacity-50">$29.99</div>
    </div>
  </li>
</ul>
```

### List with List-Col-Grow

```html
<ul class="list">
  <li class="list-row">
    <div>ID</div>
    <div class="list-col-grow">
      <div class="font-bold">Product Name That Can Be Quite Long</div>
      <div class="text-sm opacity-50">With a description</div>
    </div>
    <div>Price</div>
  </li>
  <li class="list-row">
    <div>1</div>
    <div class="list-col-grow">
      <div class="font-bold">Another Product</div>
      <div class="text-sm opacity-50">Description text</div>
    </div>
    <div>$19.99</div>
  </li>
</ul>
```

### List with List-Col-Wrap

```html
<ul class="list">
  <li class="list-row">
    <div class="font-bold">Name</div>
    <div class="text-sm">John Doe</div>
    <div class="list-col-wrap">
      <div class="badge badge-primary">Active</div>
      <div class="badge badge-secondary">Premium</div>
    </div>
  </li>
</ul>
```

### Styled List

```html
<ul class="list bg-base-100 rounded-box shadow-sm">
  <li class="list-row">
    <div class="text-lg font-bold">Email notifications</div>
    <div class="text-sm opacity-50 flex-1">Receive emails about your activity</div>
    <input type="checkbox" class="checkbox checkbox-primary" checked />
  </li>
  <li class="list-row">
    <div class="text-lg font-bold">Push notifications</div>
    <div class="text-sm opacity-50 flex-1">Receive push notifications in real-time</div>
    <input type="checkbox" class="checkbox checkbox-primary" />
  </li>
</ul>
```

### List with Actions

```html
<ul class="list">
  <li class="list-row">
    <div class="flex-1">
      <div class="font-bold">Document.pdf</div>
      <div class="text-sm opacity-50">2.4 MB • Modified 2 days ago</div>
    </div>
    <div class="flex gap-2">
      <button class="btn btn-ghost btn-xs">View</button>
      <button class="btn btn-ghost btn-xs text-error">Delete</button>
    </div>
  </li>
</ul>
```

### List with Badges

```html
<ul class="list">
  <li class="list-row">
    <div class="flex-1">
      <div class="font-bold">Inbox</div>
      <div class="text-sm opacity-50">New messages</div>
    </div>
    <div class="badge badge-primary">5</div>
  </li>
  <li class="list-row">
    <div class="flex-1">
      <div class="font-bold">Sent</div>
      <div class="text-sm opacity-50">Sent messages</div>
    </div>
    <div class="badge badge-ghost">12</div>
  </li>
</ul>
```

## Rules

1. Use `list-row` for each item inside the list
2. By default, the second child of the `list-row` will fill the remaining space
3. You can use `list-col-grow` on another child to make it fill the remaining space instead
4. Use `list-col-wrap` to force an item to wrap to the next line
5. Combine with other components for rich content

## Related Components

- [Table](./table.md) - For tabular data
- [Card](./card.md) - For cards with content
