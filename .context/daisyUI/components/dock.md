# Dock · daisyUI

Dock (also known as Bottom navigation or Bottom bar) is a UI element that provides navigation options to the user. Dock sticks to the bottom of the screen, similar to macOS dock or mobile app bottom navigation.

[Official Documentation](https://daisyui.com/components/dock/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `dock` | component | Dock container |
| `dock-label` | part | Label text for dock items |
| `dock-active` | modifier | Active state for dock items |
| `dock-xs` | size | Extra small dock |
| `dock-sm` | size | Small dock |
| `dock-md` | size | Medium dock |
| `dock-lg` | size | Large dock |
| `dock-xl` | size | Extra large dock |

## Basic Syntax

```html
<div class="dock {MODIFIER}">
  <button>
    <svg>{icon}</svg>
    <span class="dock-label">Text</span>
  </button>
</div>
```

## Examples

### Basic Dock

```html
<div class="dock">
  <button class="btn btn-circle btn-primary">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
    <span class="dock-label">Home</span>
  </button>
  <button class="btn btn-circle">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
    <span class="dock-label">Search</span>
  </button>
  <button class="btn btn-circle">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path></svg>
    <span class="dock-label">Profile</span>
  </button>
</div>
```

### Dock with Active State

```html
<div class="dock">
  <button class="btn btn-circle btn-primary dock-active">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
    <span class="dock-label">Home</span>
  </button>
  <button class="btn btn-circle">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
    <span class="dock-label">Search</span>
  </button>
</div>
```

### Small Dock

```html
<div class="dock dock-sm">
  <button class="btn btn-circle btn-primary">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
    <span class="dock-label">Home</span>
  </button>
</div>
```

### Large Dock

```html
<div class="dock dock-lg">
  <button class="btn btn-circle btn-primary">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-8 h-8"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
    <span class="dock-label">Home</span>
  </button>
</div>
```

### Dock with Different Button Styles

```html
<div class="dock">
  <button class="btn btn-primary dock-active">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
    <span class="dock-label">Home</span>
  </button>
  <button class="btn btn-ghost">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path></svg>
    <span class="dock-label">Search</span>
  </button>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the size class names
2. To make a button active, add `dock-active` class to the button
3. Add `<meta name="viewport" content="viewport-fit=cover">` for responsiveness of the dock in iOS

## iOS Responsiveness

For proper iOS support, add this meta tag to your HTML head:
```html
<meta name="viewport" content="viewport-fit=cover">
```

## Related Components

- [Menu](./menu.md) - For navigation menus
- [Button](./button.md) - For dock buttons
- [Navbar](./navbar.md) - For top navigation bars
