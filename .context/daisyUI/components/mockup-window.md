# Mockup Window · daisyUI

Window mockup shows a box that looks like an operating system window. Useful for displaying desktop application designs, screenshots, or desktop-based content in a realistic window frame.

[Official Documentation](https://daisyui.com/components/mockup-window/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `mockup-window` | component | Window mockup container |

## Basic Syntax

```html
<div class="mockup-window">
  <div>{CONTENT}</div>
</div>
```

## Examples

### Basic Window Mockup

```html
<div class="mockup-window border border-base-300 bg-base-200">
  <div class="p-8">
    Window content goes here
  </div>
</div>
```

### Window with Title Bar

```html
<div class="mockup-window border border-base-300 bg-base-200">
  <div class="flex items-center gap-2 px-4 py-2 bg-base-300 border-b border-base-300">
    <div class="flex gap-2">
      <div class="w-3 h-3 rounded-full bg-red-500"></div>
      <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
      <div class="w-3 h-3 rounded-full bg-green-500"></div>
    </div>
    <div class="flex-1 text-center text-sm opacity-70">My Application</div>
  </div>
  <div class="p-8">
    Window content
  </div>
</div>
```

### Window with Shadow

```html
<div class="mockup-window shadow-xl border border-base-300 bg-base-200">
  <div class="p-8">
    Content with shadow
  </div>
</div>
```

### Window with Code Content

```html
<div class="mockup-window border border-base-300 bg-base-200">
  <div class="flex items-center gap-2 px-4 py-2 bg-base-300 border-b border-base-300">
    <div class="flex gap-2">
      <div class="w-3 h-3 rounded-full bg-red-500"></div>
      <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
      <div class="w-3 h-3 rounded-full bg-green-500"></div>
    </div>
    <div class="flex-1 text-center text-sm opacity-70">app.js</div>
  </div>
  <div class="p-4">
    <div class="mockup-code bg-base-300">
      <pre data-prefix="$"><code>npm start</code></pre>
      <pre data-prefix=">"><code>Server running on port 3000</code></pre>
    </div>
  </div>
</div>
```

### Window with Terminal Content

```html
<div class="mockup-window border border-base-300 bg-base-200">
  <div class="flex items-center gap-2 px-4 py-2 bg-base-300 border-b border-base-300">
    <div class="flex gap-2">
      <div class="w-3 h-3 rounded-full bg-red-500"></div>
      <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
      <div class="w-3 h-3 rounded-full bg-green-500"></div>
    </div>
    <div class="flex-1 text-center text-sm opacity-70">Terminal</div>
  </div>
  <div class="p-4 bg-neutral text-neutral-content">
    <div class="mockup-code bg-transparent">
      <pre data-prefix="$"><code>git status</code></pre>
      <pre data-prefix=">"><code>On branch main</code></pre>
      <pre data-prefix=">"><code>nothing to commit</code></pre>
    </div>
  </div>
</div>
```

### Window with Image

```html
<div class="mockup-window border border-base-300 bg-base-200">
  <div class="flex items-center gap-2 px-4 py-2 bg-base-300 border-b border-base-300">
    <div class="flex gap-2">
      <div class="w-3 h-3 rounded-full bg-red-500"></div>
      <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
      <div class="w-3 h-3 rounded-full bg-green-500"></div>
    </div>
    <div class="flex-1 text-center text-sm opacity-70">Image Viewer</div>
  </div>
  <div class="p-4">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="rounded-lg" alt="Window content" />
  </div>
</div>
```

### Window in Card

```html
<div class="card bg-base-100 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Desktop App Preview</h2>
    <div class="mockup-window border border-base-300 bg-base-200">
      <div class="flex items-center gap-2 px-4 py-2 bg-base-300 border-b border-base-300">
        <div class="flex gap-2">
          <div class="w-3 h-3 rounded-full bg-red-500"></div>
          <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
          <div class="w-3 h-3 rounded-full bg-green-500"></div>
        </div>
      </div>
      <div class="p-4">
        <p class="text-sm">App content preview</p>
      </div>
    </div>
  </div>
</div>
```

### Window with Custom Title Bar Buttons

```html
<div class="mockup-window border border-base-300 bg-base-200">
  <div class="flex items-center justify-between px-4 py-2 bg-base-300 border-b border-base-300">
    <div class="flex gap-2">
      <div class="w-3 h-3 rounded-full bg-error"></div>
      <div class="w-3 h-3 rounded-full bg-warning"></div>
      <div class="w-3 h-3 rounded-full bg-success"></div>
    </div>
    <div class="text-sm font-bold">My App</div>
    <div class="flex gap-2">
      <button class="btn btn-xs btn-ghost">_</button>
      <button class="btn btn-xs btn-ghost">□</button>
    </div>
  </div>
  <div class="p-8">
    <p>Window content with custom controls</p>
  </div>
</div>
```

### Window with Forms

```html
<div class="mockup-window border border-base-300 bg-base-200">
  <div class="flex items-center gap-2 px-4 py-2 bg-base-300 border-b border-base-300">
    <div class="flex gap-2">
      <div class="w-3 h-3 rounded-full bg-red-500"></div>
      <div class="w-3 h-3 rounded-full bg-yellow-500"></div>
      <div class="w-3 h-3 rounded-full bg-green-500"></div>
    </div>
    <div class="flex-1 text-center text-sm opacity-70">Settings</div>
  </div>
  <div class="p-6 space-y-4">
    <div class="form-control">
      <label class="label"><span class="label-text">Username</span></label>
      <input type="text" class="input input-bordered" />
    </div>
    <div class="form-control">
      <label class="label"><span class="label-text">Email</span></label>
      <input type="email" class="input input-bordered" />
    </div>
    <button class="btn btn-primary">Save</button>
  </div>
</div>
```

## Rules

1. The `mockup-window` class creates the window container
2. Add custom title bar with window controls using flexbox
3. Use standard macOS-style colors for window buttons (red, yellow, green)
4. Content area can contain any HTML content
5. Add `border` and `shadow` utilities for styling

## Window Controls (macOS style)

```html
<!-- Close button -->
<div class="w-3 h-3 rounded-full bg-red-500"></div>

<!-- Minimize button -->
<div class="w-3 h-3 rounded-full bg-yellow-500"></div>

<!-- Maximize button -->
<div class="w-3 h-3 rounded-full bg-green-500"></div>
```

## Related Components

- [Mockup Browser](./mockup-browser.md) - For browser mockups
- [Mockup Code](./mockup-code.md) - For code editor mockups
- [Mockup Phone](./mockup-phone.md) - For mobile device mockups
- [Card](./card.md) - For cards with window mockups
