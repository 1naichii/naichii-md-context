# Menu · daisyUI

Menu is used to display a list of links vertically or horizontally.

[Official Documentation](https://daisyui.com/components/menu/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `menu` | component | Menu container |
| `menu-title` | part | Menu section title |
| `menu-dropdown` | part | Dropdown menu section |
| `menu-dropdown-toggle` | part | Dropdown toggle button |
| `menu-disabled` | modifier | Disabled menu item |
| `menu-active` | modifier | Active menu item |
| `menu-focus` | modifier | Focused menu item |
| `menu-dropdown-show` | modifier | Show dropdown |
| `menu-xs` | size | Extra small menu |
| `menu-sm` | size | Small menu |
| `menu-md` | size | Medium menu |
| `menu-lg` | size | Large menu |
| `menu-xl` | size | Extra large menu |
| `menu-vertical` | direction | Vertical layout (default) |
| `menu-horizontal` | direction | Horizontal layout |

## Basic Syntax

### Vertical Menu

```html
<ul class="menu">
  <li><button>Item</button></li>
</ul>
```

### Horizontal Menu

```html
<ul class="menu menu-horizontal">
  <li><button>Item</button></li>
</ul>
```

## Examples

### Basic Vertical Menu

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li><a>Item 1</a></li>
  <li><a>Item 2</a></li>
  <li><a>Item 3</a></li>
</ul>
```

### Basic Horizontal Menu

```html
<ul class="menu menu-horizontal bg-base-200 rounded-box">
  <li><a>Item 1</a></li>
  <li><a>Item 2</a></li>
  <li><a>Item 3</a></li>
</ul>
```

### Menu with Active Item

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li><a>Item 1</a></li>
  <li><a class="active">Item 2</a></li>
  <li><a>Item 3</a></li>
</ul>
```

### Menu with Disabled Item

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li><a>Item 1</a></li>
  <li class="disabled"><a>Item 2 (disabled)</a></li>
  <li><a>Item 3</a></li>
</ul>
```

### Menu with Titles

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li><a>Item 1</a></li>
  <li><a>Item 2</a></li>
  <li><a>Item 3</a></li>
  <li class="menu-title">Menu Title</li>
  <li><a>Item 4</a></li>
  <li><a>Item 5</a></li>
</ul>
```

### Menu with Icons

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li>
    <a>
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
      Home
    </a>
  </li>
  <li>
    <a>
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
      About
    </a>
  </li>
  <li>
    <a>
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
      Contact
    </a>
  </li>
</ul>
```

### Menu with Badges

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li>
    <a>
      Inbox
      <span class="badge badge-sm">99+</span>
    </a>
  </li>
  <li>
    <a>
      Messages
      <span class="badge badge-sm badge-warning">NEW</span>
    </a>
  </li>
  <li><a>Settings</a></li>
</ul>
```

### Responsive Menu

```html
<ul class="menu bg-base-200 rounded-box menu-horizontal lg:menu-horizontal">
  <li><a>Item 1</a></li>
  <li><a>Item 2</a></li>
  <li><a>Item 3</a></li>
</ul>
```

### Menu with Dropdown (using details)

```html
<ul class="menu bg-base-200 w-56 rounded-box">
  <li><a>Item 1</a></li>
  <li>
    <details>
      <summary>Dropdown</summary>
      <ul>
        <li><a>Submenu 1</a></li>
        <li><a>Submenu 2</a></li>
        <li><a>Submenu 3</a></li>
      </ul>
    </details>
  </li>
  <li><a>Item 3</a></li>
</ul>
```

### Menu with Sizes

```html
<ul class="menu bg-base-200 w-56 rounded-box menu-xs">
  <li><a>Extra Small</a></li>
</ul>
<ul class="menu bg-base-200 w-56 rounded-box menu-sm">
  <li><a>Small</a></li>
</ul>
<ul class="menu bg-base-200 w-56 rounded-box menu-md">
  <li><a>Medium</a></li>
</ul>
<ul class="menu bg-base-200 w-56 rounded-box menu-lg">
  <li><a>Large</a></li>
</ul>
<ul class="menu bg-base-200 w-56 rounded-box menu-xl">
  <li><a>Extra Large</a></li>
</ul>
```

### Colored Menu

```html
<ul class="menu bg-primary text-primary-content w-56 rounded-box">
  <li><a>Primary Item 1</a></li>
  <li><a>Primary Item 2</a></li>
  <li><a>Primary Item 3</a></li>
</ul>
```

### Menu in Sidebar

```html
<div class="drawer lg:drawer-open">
  <input id="my-drawer" type="checkbox" class="drawer-toggle" />
  <div class="drawer-content">
    <!-- Page content here -->
    <label for="my-drawer" class="btn drawer-button lg:hidden">Open drawer</label>
  </div>
  <div class="drawer-side">
    <label for="my-drawer" class="drawer-overlay"></label>
    <ul class="menu bg-base-200 min-h-full w-80 p-4">
      <li><a>Sidebar Item 1</a></li>
      <li><a>Sidebar Item 2</a></li>
    </ul>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier/size/direction class names
2. Use `lg:menu-horizontal` for responsive layouts
3. Use `menu-title` for list item titles
4. Use `<details>` tag to make submenus collapsible
5. Use `menu-dropdown` and `menu-dropdown-toggle` to toggle the dropdown using JS

## Related Components

- [Navbar](./navbar.md) - For navigation bars
- [Drawer](./drawer.md) - For sidebar navigation
- [Tabs](./tab.md) - For tabbed navigation
