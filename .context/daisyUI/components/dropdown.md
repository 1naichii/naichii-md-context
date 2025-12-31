# Dropdown · daisyUI

Dropdown can open a menu or any other element when the button is clicked.

[Official Documentation](https://daisyui.com/components/dropdown/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `dropdown` | component | Dropdown container |
| `dropdown-content` | part | Dropdown menu content |
| `dropdown-start` | placement | Left position |
| `dropdown-center` | placement | Center position |
| `dropdown-end` | placement | Right position (default) |
| `dropdown-top` | placement | Top position |
| `dropdown-bottom` | placement | Bottom position (default) |
| `dropdown-left` | placement | Left side position |
| `dropdown-right` | placement | Right side position |
| `dropdown-hover` | modifier | Open on hover |
| `dropdown-open` | modifier | Always open |
| `dropdown-close` | modifier | Force closed |

## Basic Syntax

### Using details and summary

```html
<details class="dropdown">
  <summary>Button</summary>
  <ul class="dropdown-content">{CONTENT}</ul>
</details>
```

### Using CSS focus

```html
<div class="dropdown">
  <div tabindex="0" role="button">Button</div>
  <ul tabindex="-1" class="dropdown-content">{CONTENT}</ul>
</div>
```

## Examples

### Basic Dropdown

```html
<details class="dropdown">
  <summary class="btn btn-primary">Dropdown</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow-sm">
    <li><a>Item 1</a></li>
    <li><a>Item 2</a></li>
  </ul>
</details>
```

### Dropdown with Hover

```html
<details class="dropdown dropdown-hover">
  <summary class="btn btn-primary">Hover me</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow-sm">
    <li><a>Item 1</a></li>
    <li><a>Item 2</a></li>
  </ul>
</details>
```

### Dropdown with Different Positions

```html
<!-- Bottom End (default) -->
<details class="dropdown dropdown-end">
  <summary class="btn m-1">Bottom End</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Item 1</a></li>
    <li><a>Item 2</a></li>
  </ul>
</details>

<!-- Top End -->
<details class="dropdown dropdown-end dropdown-top">
  <summary class="btn m-1">Top End</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Item 1</a></li>
    <li><a>Item 2</a></li>
  </ul>
</details>

<!-- Bottom Start -->
<details class="dropdown dropdown-start">
  <summary class="btn m-1">Bottom Start</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Item 1</a></li>
    <li><a>Item 2</a></li>
  </ul>
</details>

<!-- Left -->
<details class="dropdown dropdown-left">
  <summary class="btn m-1">Left</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Item 1</a></li>
    <li><a>Item 2</a></li>
  </ul>
</details>

<!-- Right -->
<details class="dropdown dropdown-right">
  <summary class="btn m-1">Right</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Item 1</a></li>
    <li><a>Item 2</a></li>
  </ul>
</details>
```

### Dropdown with Icons

```html
<details class="dropdown">
  <summary class="btn btn-primary m-1">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6V4m0 2a2 2 0 100 4m0-4a2 2 0 110 4m-6 8a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4m6 6v10m6-2a2 2 0 100-4m0 4a2 2 0 110-4m0 4v2m0-6V4"></path></svg>
    Menu
  </summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li>
      <a>
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="h-4 w-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
        Home
      </a>
    </li>
    <li>
      <a>
        <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="h-4 w-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
        About
      </a>
    </li>
  </ul>
</details>
```

### Dropdown with Header and Footer

```html
<details class="dropdown">
  <summary class="btn btn-primary">Profile</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li class="menu-title">Account</li>
    <li><a>Profile</a></li>
    <li><a>Settings</a></li>
    <li><a>Logout</a></li>
  </ul>
</details>
```

### Nested Dropdown

```html
<details class="dropdown">
  <summary class="btn btn-primary">Dropdown</summary>
  <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Item 1</a></li>
    <li>
      <details class="dropdown dropdown-left">
        <summary>Item 2</summary>
        <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
          <li><a>Subitem 1</a></li>
          <li><a>Subitem 2</a></li>
        </ul>
      </details>
    </li>
  </ul>
</details>
```

### Split Button Dropdown

```html
<div class="dropdown">
  <div tabindex="0" role="button" class="btn btn-primary m-1">Split Button</div>
  <ul tabindex="0" class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Option 1</a></li>
    <li><a>Option 2</a></li>
  </ul>
</div>
```

### Dropdown in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Card with dropdown</h2>
    <p>Card description goes here</p>
    <div class="card-actions justify-end">
      <details class="dropdown">
        <summary class="btn btn-sm btn-primary">Actions</summary>
        <ul class="dropdown-content menu bg-base-100 rounded-box z-[1] w-32 p-2 shadow">
          <li><a>Edit</a></li>
          <li><a>Delete</a></li>
        </ul>
      </details>
    </div>
  </div>
</div>
```

### Icon Button Dropdown

```html
<div class="dropdown dropdown-end">
  <div tabindex="0" role="button" class="btn btn-ghost btn-circle">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
  </div>
  <ul tabindex="0" class="dropdown-content menu bg-base-100 rounded-box z-[1] w-52 p-2 shadow">
    <li><a>Profile</a></li>
    <li><a>Settings</a></li>
    <li><a>Logout</a></li>
  </ul>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier/placement class names
2. For CSS focus dropdowns, use `tabindex="0"` and `role="button"` on the button
3. The content can be any HTML element (not just `<ul>`)
4. Use `z-index` utilities for proper stacking
5. Use `dropdown-hover` to open on hover instead of click

## Related Components

- [Menu](./menu.md) - For menu content
- [Navbar](./navbar.md) - For navigation with dropdowns
- [Tooltip](./tooltip.md) - For additional information
