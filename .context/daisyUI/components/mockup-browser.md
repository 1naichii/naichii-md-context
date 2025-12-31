# Mockup Browser · daisyUI

Browser mockup shows a box that looks like a browser window. Useful for showing web page designs, screenshots, or web-based content in a realistic browser frame.

[Official Documentation](https://daisyui.com/components/mockup-browser/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `mockup-browser` | component | Browser mockup container |
| `mockup-browser-toolbar` | part | Browser toolbar with controls |

## Basic Syntax

```html
<div class="mockup-browser">
  <div class="mockup-browser-toolbar">
    {toolbar content}
  </div>
  <div>{CONTENT}</div>
</div>
```

## Examples

### Basic Browser Mockup

```html
<div class="mockup-browser border border-base-300">
  <div class="mockup-browser-toolbar">
    <div class="input border border-base-300">
      https://daisyui.com
    </div>
  </div>
  <div class="flex justify-center px-4 py-16 bg-base-200">
    Content goes here
  </div>
</div>
```

### Browser with URL Bar

```html
<div class="mockup-browser border border-base-300">
  <div class="mockup-browser-toolbar">
    <div class="input border border-base-300 flex-1">
      https://example.com/page
    </div>
  </div>
  <div class="p-8 bg-base-200">
    <h2 class="text-2xl font-bold">Page Title</h2>
    <p>Page content goes here...</p>
  </div>
</div>
```

### Browser with Colored Border

```html
<div class="mockup-browser border border-primary bg-base-200">
  <div class="mockup-browser-toolbar">
    <div class="input input-bordered flex-1">
      https://myapp.com
    </div>
  </div>
  <div class="p-8">
    Website preview content
  </div>
</div>
```

### Browser with Shadow

```html
<div class="mockup-browser shadow-xl border border-base-300">
  <div class="mockup-browser-toolbar">
    <div class="input border border-base-300">
      https://daisyui.com
    </div>
  </div>
  <div class="flex justify-center items-center h-64 bg-base-200">
    <span class="loading loading-ring loading-lg"></span>
  </div>
</div>
```

### Browser with Full Page Content

```html
<div class="mockup-browser border border-base-300 bg-base-200">
  <div class="mockup-browser-toolbar">
    <div class="input border border-base-300 flex-1">
      https://portfolio.example.com
    </div>
  </div>
  <div class="p-8 space-y-4">
    <div class="flex gap-4">
      <div class="skeleton h-32 w-32 flex-shrink-0 rounded-lg"></div>
      <div class="flex-1 space-y-2">
        <div class="skeleton h-4 w-3/4"></div>
        <div class="skeleton h-4 w-1/2"></div>
        <div class="skeleton h-4 w-5/6"></div>
      </div>
    </div>
  </div>
</div>
```

### Browser with Iframe Content

```html
<div class="mockup-browser border border-base-300">
  <div class="mockup-browser-toolbar">
    <div class="input border border-base-300 flex-1">
      https://example.com
    </div>
  </div>
  <div class="h-64 overflow-hidden">
    <iframe src="https://example.com" class="w-full h-full border-0"></iframe>
  </div>
</div>
```

### Browser Mockup in Card

```html
<div class="card bg-base-100 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Website Preview</h2>
    <div class="mockup-browser border border-base-300 bg-base-200">
      <div class="mockup-browser-toolbar">
        <div class="input border border-base-300 flex-1">
          https://mysite.com
        </div>
      </div>
      <div class="p-4 text-center">
        <p class="text-sm">Preview content</p>
      </div>
    </div>
  </div>
</div>
```

## Rules

1. For a default mockup, use just `mockup-browser` class name
2. To set a URL in toolbar, add a div with `input` class
3. Use `flex-1` on the URL input to make it fill available space
4. Add border utility classes like `border border-base-300` for the browser frame
5. Content area can contain any HTML content

## Related Components

- [Mockup Code](./mockup-code.md) - For code editor mockups
- [Mockup Phone](./mockup-phone.md) - For mobile device mockups
- [Mockup Window](./mockup-window.md) - For window mockups
- [Card](./card.md) - For cards with browser mockups
