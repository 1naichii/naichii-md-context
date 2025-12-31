# Kbd · daisyUI

Kbd is used to display keyboard shortcuts.

[Official Documentation](https://daisyui.com/components/kbd/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `kbd` | component | Keyboard key element |
| `kbd-xs` | size | Extra small kbd |
| `kbd-sm` | size | Small kbd |
| `kbd-md` | size | Medium kbd |
| `kbd-lg` | size | Large kbd |
| `kbd-xl` | size | Extra large kbd |

## Basic Syntax

```html
<kbd class="kbd {MODIFIER}">K</kbd>
```

## Examples

### Basic Kbd

```html
<kbd class="kbd">K</kbd>
```

### Kbd with Sizes

```html
<kbd class="kbd kbd-xs">XS</kbd>
<kbd class="kbd kbd-sm">SM</kbd>
<kbd class="kbd kbd-md">MD</kbd>
<kbd class="kbd kbd-lg">LG</kbd>
<kbd class="kbd kbd-xl">XL</kbd>
```

### Keyboard Shortcut

```html
<div class="flex gap-2">
  <kbd class="kbd">Ctrl</kbd>
  <span>+</span>
  <kbd class="kbd">K</kbd>
</div>
```

### Command Palette Shortcut

```html
<div class="flex gap-1 items-center">
  <span class="text-sm">Press</span>
  <kbd class="kbd kbd-sm">⌘</kbd>
  <span class="text-sm">+</span>
  <kbd class="kbd kbd-sm">K</kbd>
  <span class="text-sm">to open command palette</span>
</div>
```

### Multiple Keys

```html
<div class="flex gap-2">
  <kbd class="kbd">Ctrl</kbd>
  <kbd class="kbd">Shift</kbd>
  <kbd class="kbd">P</kbd>
</div>
```

### Kbd in Text

```html
<p>
  To save your changes, press
  <kbd class="kbd kbd-sm">Ctrl</kbd> + <kbd class="kbd kbd-sm">S</kbd>
</p>
```

### Shortcut List

```html
<div class="flex flex-col gap-2">
  <div class="flex items-center gap-2">
    <div class="flex gap-1">
      <kbd class="kbd kbd-sm">⌘</kbd>
      <kbd class="kbd kbd-sm">C</kbd>
    </div>
    <span>Copy</span>
  </div>
  <div class="flex items-center gap-2">
    <div class="flex gap-1">
      <kbd class="kbd kbd-sm">⌘</kbd>
      <kbd class="kbd kbd-sm">V</kbd>
    </div>
    <span>Paste</span>
  </div>
  <div class="flex items-center gap-2">
    <div class="flex gap-1">
      <kbd class="kbd kbd-sm">⌘</kbd>
      <kbd class="kbd kbd-sm">X</kbd>
    </div>
    <span>Cut</span>
  </div>
</div>
```

### Colored Kbd

```html
<kbd class="kbd bg-primary text-primary-content">A</kbd>
<kbd class="kbd bg-secondary text-secondary-content">B</kbd>
<kbd class="kbd bg-accent text-accent-content">C</kbd>
```

### Kbd in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Keyboard Shortcuts</h2>
    <div class="flex items-center gap-2">
      <kbd class="kbd kbd-sm">Ctrl</kbd>
      <span>+</span>
      <kbd class="kbd kbd-sm">S</kbd>
      <span class="ml-2">Save</span>
    </div>
    <div class="flex items-center gap-2">
      <kbd class="kbd kbd-sm">Ctrl</kbd>
      <span>+</span>
      <kbd class="kbd kbd-sm">Z</kbd>
      <span class="ml-2">Undo</span>
    </div>
  </div>
</div>
```

### Mac Style Shortcuts

```html
<div class="flex gap-1">
  <kbd class="kbd kbd-sm">⌘</kbd>
  <span>+</span>
  <kbd class="kbd kbd-sm">⇧</kbd>
  <span>+</span>
  <kbd class="kbd kbd-sm">4</kbd>
</div>
```

### Kbd with Description

```html
<div class="flex items-center justify-between">
  <span>Quick Search</span>
  <div class="flex gap-1">
    <kbd class="kbd kbd-sm">⌘</kbd>
    <kbd class="kbd kbd-sm">K</kbd>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the size class names
2. Use with `kbd` HTML element for semantic keyboard shortcuts
3. Combine with flex utilities to group multiple keys
4. Use text utilities to adjust size and spacing

## Related Components

- [Button](./button.md) - For button-like shortcuts
- [Badge](./badge.md) - For highlighting shortcuts
