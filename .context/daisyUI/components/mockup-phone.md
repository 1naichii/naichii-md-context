# Mockup Phone · daisyUI

Phone mockup shows a mockup of an iPhone-style mobile device. Useful for displaying mobile app designs, responsive layouts, or mobile web content in a realistic phone frame.

[Official Documentation](https://daisyui.com/components/mockup-phone/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `mockup-phone` | component | Phone mockup container |
| `mockup-phone-camera` | part | Phone camera notch |
| `mockup-phone-display` | part | Phone screen display area |

## Basic Syntax

```html
<div class="mockup-phone">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">{CONTENT}</div>
</div>
```

## Examples

### Basic Phone Mockup

```html
<div class="mockup-phone border border-base-300">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1">
      App content here
    </div>
  </div>
</div>
```

### Phone with App UI

```html
<div class="mockup-phone border border-base-300">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1">
      <div class="navbar bg-base-300">
        <div class="navbar-start">
          <button class="btn btn-square btn-ghost btn-sm">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-5 h-5"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path></svg>
          </button>
        </div>
        <div class="navbar-center">
          <span class="text-lg font-bold">App</span>
        </div>
      </div>
      <div class="p-4">
        <p>Welcome to the app!</p>
      </div>
    </div>
  </div>
</div>
```

### Phone with Colored Border

```html
<div class="mockup-phone border border-primary">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1 bg-primary text-primary-content">
      Primary themed app
    </div>
  </div>
</div>
```

### Phone with Image Content

```html
<div class="mockup-phone border border-base-300">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1">
      <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="w-full h-full object-cover" alt="App screenshot" />
    </div>
  </div>
</div>
```

### Phone with List Content

```html
<div class="mockup-phone border border-base-300">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1">
      <ul class="menu p-4">
        <li><a>Item 1</a></li>
        <li><a>Item 2</a></li>
        <li><a>Item 3</a></li>
        <li><a>Item 4</a></li>
      </ul>
    </div>
  </div>
</div>
```

### Phone with Card Content

```html
<div class="mockup-phone border border-base-300">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1 p-4 space-y-4">
      <div class="card bg-base-200 shadow-xl">
        <div class="card-body p-4">
          <h3 class="card-title text-sm">Card Title</h3>
          <p class="text-xs">Card content goes here</p>
        </div>
      </div>
    </div>
  </div>
</div>
```

### Phone with Shadow

```html
<div class="mockup-phone border border-base-300 shadow-xl">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1">
      Content
    </div>
  </div>
</div>
```

### Phone in Responsive Layout

```html
<div class="mockup-phone border border-base-300">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-display">
    <div class="artboard artboard-demo phone-1">
      <div class="flex flex-col h-full">
        <div class="flex-1 p-4">
          <h2 class="text-xl font-bold mb-4">Dashboard</h2>
          <div class="stats stats-vertical bg-base-200 w-full">
            <div class="stat">
              <div class="stat-title">Downloads</div>
              <div class="stat-value">25K</div>
            </div>
            <div class="stat">
              <div class="stat-title">Users</div>
              <div class="stat-value">100K</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>
```

## Rules

1. Inside `mockup-phone-display` you can add any content
2. Use `artboard` and `artboard-demo` classes for proper sizing
3. Use `phone-1`, `phone-2`, `phone-3`, etc. for different phone sizes
4. Add `border` utility classes for the phone frame
5. The camera notch is optional and can be styled or removed

## Artboard Sizes

- `phone-1`: iPhone SE size
- `phone-2`: iPhone 12/13/14 size
- `phone-3`: iPhone 12/13/14 Pro Max size
- `phone-4`: iPhone 12/13/14 Pro size
- `phone-5`: iPhone XR/11 size
- `phone-6`: iPhone 8 size

## Related Components

- [Mockup Browser](./mockup-browser.md) - For browser mockups
- [Mockup Code](./mockup-code.md) - For code editor mockups
- [Mockup Window](./mockup-window.md) - For window mockups
- [Artboard](https://daisyui.com/components/artboard/) - For phone sizing utilities
