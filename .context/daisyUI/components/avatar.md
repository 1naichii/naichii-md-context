# Avatar · daisyUI

Avatars are used to show a thumbnail.

[Official Documentation](https://daisyui.com/components/avatar/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `avatar` | component | Avatar container |
| `avatar-group` | component | Avatar group container |
| `avatar-online` | modifier | Online status indicator |
| `avatar-offline` | modifier | Offline status indicator |
| `avatar-placeholder` | modifier | Placeholder avatar |

## Basic Syntax

```html
<div class="avatar {MODIFIER}">
  <div class="w-24 rounded">
    <img src="{image-url}" />
  </div>
</div>
```

## Examples

### Basic Avatar

```html
<div class="avatar">
  <div class="w-24 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

### Avatar with Mask

```html
<div class="avatar">
  <div class="w-24 mask mask-squircle">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

### Avatar with Online Status

```html
<div class="avatar online">
  <div class="w-24 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

### Avatar with Offline Status

```html
<div class="avatar offline">
  <div class="w-24 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

### Avatar Group

```html
<div class="avatar-group -space-x-6">
  <div class="avatar">
    <div class="w-12">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="avatar">
    <div class="w-12">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="avatar placeholder">
    <div class="w-12 bg-neutral text-neutral-content">
      <span>+99</span>
    </div>
  </div>
</div>
```

### Avatar with Different Masks

```html
<div class="avatar">
  <div class="w-24 mask mask-squircle">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar">
  <div class="w-24 mask mask-hexagon">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar">
  <div class="w-24 mask mask-hexagon-2">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar">
  <div class="w-24 mask mask-decagon">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

### Avatar with Ring

```html
<div class="avatar ring ring-primary ring-offset-base-100 w-24 rounded">
  <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
</div>
```

### Placeholder Avatar

```html
<div class="avatar placeholder">
  <div class="bg-neutral text-neutral-content rounded-full w-24">
    <span class="text-3xl">JD</span>
  </div>
</div>
```

### Avatar with Initials and Colors

```html
<div class="avatar placeholder">
  <div class="bg-primary text-primary-content rounded-full w-16">
    <span class="text-xl">J</span>
  </div>
</div>
<div class="avatar placeholder">
  <div class="bg-secondary text-secondary-content rounded-full w-16">
    <span class="text-xl">D</span>
  </div>
</div>
<div class="avatar placeholder">
  <div class="bg-accent text-accent-content rounded-full w-16">
    <span class="text-xl">O</span>
  </div>
</div>
```

### Avatar Sizes

```html
<div class="avatar">
  <div class="w-8 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar">
  <div class="w-12 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar">
  <div class="w-16 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar">
  <div class="w-24 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier class names
2. Use `avatar-group` for containing multiple avatars
3. You can set custom sizes using `w-*` and `h-*`
4. You can use mask classes such as `mask-squircle`, `mask-hexagon`, `mask-triangle`
5. Use `ring` classes to add a ring around the avatar

## Related Components

- [Mask](./mask.md) - For masking shapes
- [Badge](./badge.md) - For avatar badges
