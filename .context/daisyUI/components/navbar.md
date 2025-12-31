# Navbar · daisyUI

Navbar is used to show a navigation bar on the top of the page.

[Official Documentation](https://daisyui.com/components/navbar/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `navbar` | component | Main navbar container |
| `navbar-start` | part | Left section of navbar |
| `navbar-center` | part | Center section of navbar |
| `navbar-end` | part | Right section of navbar |

## Basic Syntax

```html
<div class="navbar">
  <div class="navbar-start">{START_CONTENT}</div>
  <div class="navbar-center">{CENTER_CONTENT}</div>
  <div class="navbar-end">{END_CONTENT}</div>
</div>
```

## Examples

### Basic Navbar

```html
<div class="navbar bg-base-100">
  <div class="navbar-start">
    <a class="btn btn-ghost text-xl">Brand</a>
  </div>
  <div class="navbar-center">
    <ul class="menu menu-horizontal px-1">
      <li><a>Item 1</a></li>
      <li><a>Item 2</a></li>
    </ul>
  </div>
  <div class="navbar-end">
    <a class="btn">Button</a>
  </div>
</div>
```

### Navbar with Dropdown

```html
<div class="navbar bg-base-100">
  <div class="navbar-start">
    <div class="dropdown">
      <div tabindex="0" role="button" class="btn btn-ghost lg:hidden">
        <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h8m-8 6h16" />
        </svg>
      </div>
      <ul tabindex="0" class="menu menu-sm dropdown-content mt-3 z-[1] p-2 shadow bg-base-100 rounded-box w-52">
        <li><a>Item 1</a></li>
        <li><a>Item 2</a></li>
      </ul>
    </div>
    <a class="btn btn-ghost text-xl">Brand</a>
  </div>
  <div class="navbar-center hidden lg:flex">
    <ul class="menu menu-horizontal px-1">
      <li><a>Item 1</a></li>
      <li><a>Item 2</a></li>
    </ul>
  </div>
  <div class="navbar-end">
    <a class="btn">Button</a>
  </div>
</div>
```

### Centered Navbar

```html
<div class="navbar bg-base-100">
  <div class="navbar-start"></div>
  <div class="navbar-center">
    <a class="btn btn-ghost text-xl">Brand</a>
  </div>
  <div class="navbar-end">
    <a class="btn">Get started</a>
  </div>
</div>
```

### Navbar with Search

```html
<div class="navbar bg-base-100">
  <div class="navbar-start">
    <a class="btn btn-ghost text-xl">Brand</a>
  </div>
  <div class="navbar-center">
    <div class="form-control">
      <input type="text" placeholder="Search" class="input input-bordered w-24 md:w-auto" />
    </div>
  </div>
  <div class="navbar-end gap-2">
    <div class="dropdown dropdown-end">
      <div tabindex="0" role="button" class="btn btn-ghost btn-circle">
        <div class="indicator">
          <svg xmlns="http://www.w3.org/2000/svg" class="h-5 w-5" fill="none" viewBox="0 0 24 24" stroke="currentColor">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
          </svg>
          <span class="badge badge-sm indicator-item">8</span>
        </div>
      </div>
    </div>
  </div>
</div>
```

## Rules

1. Use `navbar-start`, `navbar-center`, `navbar-end` to position content horizontally
2. You can put anything inside each section
3. Suggestion - use `bg-base-200` or `bg-base-100` for background color
4. Combine with [Dropdown](./dropdown.md) for mobile menus
5. Use responsive classes like `hidden lg:flex` for adaptive layouts

## Related Components

- [Dropdown](./dropdown.md) - For dropdown menus in navbar
- [Drawer](./drawer.md) - For sidebar navigation
- [Menu](./menu.md) - For navigation links
