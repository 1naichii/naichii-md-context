# Drawer · daisyUI

Drawer is a grid layout that can show/hide a sidebar on the left or right side of the page.

[Official Documentation](https://daisyui.com/components/drawer/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `drawer` | component | Main drawer container |
| `drawer-toggle` | part | Hidden checkbox that controls drawer state |
| `drawer-content` | part | Main content area |
| `drawer-side` | part | Sidebar container |
| `drawer-overlay` | part | Overlay for mobile drawer |
| `drawer-end` | placement | Places sidebar on the right |
| `drawer-open` | modifier | Forces drawer to be open |
| `is-drawer-open:` | variant | Styles applied when drawer is open |
| `is-drawer-close:` | variant | Styles applied when drawer is closed |

## Basic Syntax

```html
<div class="drawer {MODIFIER}">
  <input id="my-drawer" type="checkbox" class="drawer-toggle" />
  <div class="drawer-content">
    <!-- Page content here -->
    <label for="my-drawer" class="btn drawer-button">Open drawer</label>
  </div>
  <div class="drawer-side">
    <label for="my-drawer" aria-label="close sidebar" class="drawer-overlay"></label>
    <ul class="menu p-4 w-80 min-h-full bg-base-200">
      <li><a>Sidebar Item 1</a></li>
      <li><a>Sidebar Item 2</a></li>
    </ul>
  </div>
</div>
```

## Examples

### Basic Drawer

```html
<div class="drawer">
  <input id="my-drawer" type="checkbox" class="drawer-toggle" />
  <div class="drawer-content">
    <label for="my-drawer" class="btn drawer-button">Open drawer</label>
  </div>
  <div class="drawer-side">
    <label for="my-drawer" aria-label="close sidebar" class="drawer-overlay"></label>
    <ul class="menu bg-base-200 min-h-full w-80 p-4">
      <li><a>Sidebar Item 1</a></li>
      <li><a>Sidebar Item 2</a></li>
    </ul>
  </div>
</div>
```

### Responsive Drawer (Always Open on Large Screens)

```html
<div class="drawer lg:drawer-open">
  <input id="my-drawer-2" type="checkbox" class="drawer-toggle" />
  <div class="drawer-content flex flex-col items-center justify-center">
    <!-- Page content here -->
    <label for="my-drawer-2" class="btn drawer-button lg:hidden">
      Open drawer
    </label>
  </div>
  <div class="drawer-side">
    <label for="my-drawer-2" aria-label="close sidebar" class="drawer-overlay"></label>
    <ul class="menu bg-base-200 min-h-full w-80 p-4">
      <li><a>Sidebar Item 1</a></li>
      <li><a>Sidebar Item 2</a></li>
    </ul>
  </div>
</div>
```

### Drawer with Collapsible Icons

```html
<div class="drawer lg:drawer-open">
  <input id="my-drawer-3" type="checkbox" class="drawer-toggle" />
  <div class="drawer-content">
    <!-- Page content here -->
  </div>
  <div class="drawer-side is-drawer-close:overflow-visible">
    <label for="my-drawer-3" aria-label="close sidebar" class="drawer-overlay"></label>
    <div class="is-drawer-close:w-14 is-drawer-open:w-64 bg-base-200 flex flex-col items-start min-h-full">
      <ul class="menu w-full grow">
        <li>
          <button class="is-drawer-close:tooltip is-drawer-close:tooltip-right" data-tip="Homepage">
            Homepage
            <span class="is-drawer-close:hidden">Homepage</span>
          </button>
        </li>
      </ul>
      <div class="m-2 is-drawer-close:tooltip is-drawer-close:tooltip-right" data-tip="Open">
        <label for="my-drawer-3" class="btn btn-ghost btn-circle drawer-button is-drawer-open:rotate-y-180">
          Toggle
        </label>
      </div>
    </div>
  </div>
</div>
```

### Drawer on Right Side

```html
<div class="drawer drawer-end">
  <input id="my-drawer-4" type="checkbox" class="drawer-toggle" />
  <div class="drawer-content">
    <label for="my-drawer-4" class="btn drawer-button">Open drawer</label>
  </div>
  <div class="drawer-side">
    <label for="my-drawer-4" aria-label="close sidebar" class="drawer-overlay"></label>
    <ul class="menu bg-base-200 min-h-full w-80 p-4">
      <li><a>Sidebar Item 1</a></li>
      <li><a>Sidebar Item 2</a></li>
    </ul>
  </div>
</div>
```

## Rules

1. The `id` attribute is required for the `drawer-toggle` input. Use a unique ID according to your needs
2. Use `lg:drawer-open` to make the sidebar visible on larger screens
3. `drawer-toggle` is a hidden checkbox. Use a label with `for` attribute to toggle state
4. When using drawer, every page content must be inside `drawer-content` element. Navbar, footer, etc. should not be outside
5. Use `<meta name="viewport" content="viewport-fit=cover">` for proper iOS responsiveness

## Related Components

- [Menu](./menu.md) - For sidebar navigation
- [Navbar](./navbar.md) - For top navigation
