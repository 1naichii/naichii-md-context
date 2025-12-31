# Breadcrumbs · daisyUI

Breadcrumbs helps users to navigate.

[Official Documentation](https://daisyui.com/components/breadcrumbs/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `breadcrumbs` | component | Breadcrumbs container |

## Basic Syntax

```html
<div class="breadcrumbs">
  <ul><li><a>Link</a></li></ul>
</div>
```

## Examples

### Basic Breadcrumbs

```html
<div class="breadcrumbs text-sm">
  <ul>
    <li><a>Home</a></li>
    <li><a>Documents</a></li>
    <li>Add Document</li>
  </ul>
</div>
```

### Breadcrumbs with Icons

```html
<div class="breadcrumbs text-sm">
  <ul>
    <li>
      <a>
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="h-4 w-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
        Home
      </a>
    </li>
    <li>
      <a>
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="h-4 w-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 13h6m-3-3v6m-9 1V7a2 2 0 012-2h6l2 2h6a2 2 0 012 2v8a2 2 0 01-2 2H5a2 2 0 01-2-2z"></path></svg>
        Documents
      </a>
    </li>
    <li>Add Document</li>
  </ul>
</div>
```

### Breadcrumbs in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <div class="breadcrumbs text-sm">
      <ul>
        <li><a>Home</a></li>
        <li><a>Documents</a></li>
        <li>Add Document</li>
      </ul>
    </div>
    <h2 class="card-title">Add New Document</h2>
    <p>Fill in the form to create a new document.</p>
  </div>
</div>
```

### Breadcrumbs with Custom Separator

```html
<div class="breadcrumbs text-sm">
  <ul>
    <li><a>Home</a></li>
    <li><a>Products</a></li>
    <li><a>Electronics</a></li>
    <li>Laptops</li>
  </ul>
</div>
```

### Colored Breadcrumbs

```html
<div class="breadcrumbs text-sm text-primary">
  <ul>
    <li><a>Home</a></li>
    <li><a>Documents</a></li>
    <li>Add Document</li>
  </ul>
</div>
```

### Breadcrumbs with Custom Styling

```html
<div class="breadcrumbs bg-base-200 rounded-box p-4">
  <ul>
    <li><a>Home</a></li>
    <li><a>Documents</a></li>
    <li>Add Document</li>
  </ul>
</div>
```

### Breadcrumbs with Badges

```html
<div class="breadcrumbs text-sm">
  <ul>
    <li>
      <a>
        Home
        <div class="badge badge-primary">NEW</div>
      </a>
    </li>
    <li><a>Documents</a></li>
    <li>Add Document</li>
  </ul>
</div>
```

### Long Breadcrumbs with Scroll

```html
<div class="breadcrumbs text-sm max-w-xs overflow-x-auto">
  <ul>
    <li><a>Home</a></li>
    <li><a>Category</a></li>
    <li><a>Subcategory</a></li>
    <li><a>Products</a></li>
    <li><a>Item</a></li>
  </ul>
</div>
```

### Breadcrumbs with Dropdown

```html
<div class="breadcrumbs text-sm">
  <ul>
    <li><a>Home</a></li>
    <li>
      <details>
        <summary>Documents</summary>
        <ul>
          <li><a>Recent</a></li>
          <li><a>Archived</a></li>
        </ul>
      </details>
    </li>
    <li>Add Document</li>
  </ul>
</div>
```

## Rules

1. Breadcrumbs only has one main class name
2. Can contain icons inside the links
3. If you set `max-width` or the list gets larger than the container it will scroll
4. Use text utilities to control size
5. Combine with other components like [Card](./card.md) for better presentation

## Related Components

- [Menu](./menu.md) - For navigation menus
- [Link](./link.md) - For styled links
- [Dropdown](./dropdown.md) - For dropdown menus
