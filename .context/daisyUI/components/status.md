# Status · daisyUI

Status is a really small icon to visually show the current status of an element, like online, offline, error, etc.

[Official Documentation](https://daisyui.com/components/status/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `status` | component | Status element |
| `status-neutral` | color | Neutral colored status |
| `status-primary` | color | Primary colored status |
| `status-secondary` | color | Secondary colored status |
| `status-accent` | color | Accent colored status |
| `status-info` | color | Info colored status |
| `status-success` | color | Success colored status |
| `status-warning` | color | Warning colored status |
| `status-error` | color | Error colored status |
| `status-xs` | size | Extra small status |
| `status-sm` | size | Small status |
| `status-md` | size | Medium status |
| `status-lg` | size | Large status |
| `status-xl` | size | Extra large status |

## Basic Syntax

```html
<span class="status {MODIFIER}"></span>
```

## Examples

### Basic Status

```html
<span class="status"></span>
```

### Status with Colors

```html
<span class="status status-neutral"></span>
<span class="status status-primary"></span>
<span class="status status-secondary"></span>
<span class="status status-accent"></span>
<span class="status status-success"></span>
<span class="status status-warning"></span>
<span class="status status-info"></span>
<span class="status status-error"></span>
```

### Status with Sizes

```html
<span class="status status-xs"></span>
<span class="status status-sm"></span>
<span class="status status-md"></span>
<span class="status status-lg"></span>
<span class="status status-xl"></span>
```

### Status on Avatar (Online/Offline)

```html
<div class="avatar">
  <div class="w-12 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar online">
  <div class="w-12 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
<div class="avatar offline">
  <div class="w-12 rounded">
    <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
  </div>
</div>
```

### Status on Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">
      Server Status
      <span class="status status-success"></span>
    </h2>
    <p>All systems are operational</p>
  </div>
</div>
```

### Status Indicators

```html
<div class="flex gap-4 items-center">
  <div>
    <div class="flex items-center gap-2">
      <span class="status status-success"></span>
      <span>Online</span>
    </div>
  </div>
  <div>
    <div class="flex items-center gap-2">
      <span class="status status-error"></span>
      <span>Offline</span>
    </div>
  </div>
  <div>
    <div class="flex items-center gap-2">
      <span class="status status-warning"></span>
      <span>Away</span>
    </div>
  </div>
</div>
```

### Status with Badge

```html
<div class="flex items-center gap-2">
  <div class="avatar placeholder">
    <div class="bg-neutral text-neutral-content rounded-full w-8">US</div>
  </div>
  <div class="flex flex-col">
    <div class="text-sm font-bold">User Status</div>
    <div class="flex items-center gap-1">
      <span class="status status-success status-xs"></span>
      <span class="text-xs">Active</span>
    </div>
  </div>
</div>
```

### Custom Status Position

```html
<div class="relative">
  <span class="status status-success absolute top-0 right-0"></span>
  <div class="card bg-base-100 shadow-xl">
    <div class="card-body">
      <h2 class="card-title">Card with status</h2>
    </div>
  </div>
</div>
```

### Multiple Status Indicators

```html
<div class="flex flex-col gap-2">
  <div class="flex items-center gap-2">
    <span class="status status-success"></span>
    <span class="text-sm">Database: Connected</span>
  </div>
  <div class="flex items-center gap-2">
    <span class="status status-warning"></span>
    <span class="text-sm">API: Slow response</span>
  </div>
  <div class="flex items-center gap-2">
    <span class="status status-success"></span>
    <span class="text-sm">Cache: Working</span>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the color/size class names
2. This component does not render anything visible without proper styling
3. Use with avatar for online/offline indicators
4. Combine with text for labels
5. Use absolute positioning for custom placement

## Related Components

- [Avatar](./avatar.md) - For avatars with status
- [Badge](./badge.md) - For badges
