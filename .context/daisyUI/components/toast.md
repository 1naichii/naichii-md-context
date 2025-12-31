# Toast · daisyUI

Toast is a wrapper to stack elements, positioned on the corner of page.

[Official Documentation](https://daisyui.com/components/toast/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `toast` | component | Toast container |
| `toast-start` | placement | Left position |
| `toast-center` | placement | Center position |
| `toast-end` | placement | Right position (default) |
| `toast-top` | placement | Top position |
| `toast-middle` | placement | Middle position |
| `toast-bottom` | placement | Bottom position |

## Basic Syntax

```html
<div class="toast {MODIFIER}">{CONTENT}</div>
```

## Examples

### Basic Toast

```html
<div class="toast">
  <div class="alert alert-info">
    <span>New message arrived.</span>
  </div>
</div>
```

### Toast with Different Positions

```html
<!-- Top Right (default) -->
<div class="toast toast-top toast-end">
  <div class="alert alert-success">
    <span>Success message!</span>
  </div>
</div>

<!-- Top Left -->
<div class="toast toast-top toast-start">
  <div class="alert alert-info">
    <span>Info message!</span>
  </div>
</div>

<!-- Bottom Right -->
<div class="toast toast-bottom toast-end">
  <div class="alert alert-warning">
    <span>Warning message!</span>
  </div>
</div>

<!-- Bottom Left -->
<div class="toast toast-bottom toast-start">
  <div class="alert alert-error">
    <span>Error message!</span>
  </div>
</div>

<!-- Center -->
<div class="toast toast-center">
  <div class="alert alert-info">
    <span>Center message!</span>
  </div>
</div>
```

### Multiple Toasts

```html
<div class="toast toast-top toast-end">
  <div class="alert alert-success">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
    <span>Message sent successfully.</span>
  </div>
  <div class="alert alert-info">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
    <span>New updates available.</span>
  </div>
  <div class="alert alert-warning">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path></svg>
    <span>Your session is about to expire.</span>
  </div>
</div>
```

### Toast with Action

```html
<div class="toast toast-top toast-end">
  <div class="alert alert-info">
    <div>
      <h3 class="font-bold">New message!</h3>
      <div class="text-xs">You have received a new message from John.</div>
    </div>
    <button class="btn btn-sm">View</button>
  </div>
</div>
```

### Toast with Close Button

```html
<div class="toast toast-top toast-end">
  <div class="alert alert-success">
    <span>Success! Your changes have been saved.</span>
    <button class="btn btn-sm btn-ghost btn-circle" onclick="this.parentElement.parentElement.remove()">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path></svg>
    </button>
  </div>
</div>
```

### Dismissible Toast

```html
<div class="toast toast-top toast-end" id="my-toast">
  <div class="alert alert-info">
    <span>This toast will disappear in 3 seconds...</span>
  </div>
</div>
<script>
  setTimeout(() => {
    document.getElementById('my-toast').remove();
  }, 3000);
</script>
```

### Toast with Icon

```html
<div class="toast toast-top toast-end">
  <div class="alert alert-error">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2m7-2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
    <span>Error! Unable to save changes.</span>
  </div>
</div>
```

### Toast with Progress

```html
<div class="toast toast-top toast-end">
  <div class="alert alert-info">
    <div class="flex-1">
      <span>Uploading file...</span>
      <progress class="progress progress-info w-56 mt-2" value="40"></progress>
    </div>
  </div>
</div>
```

### Dynamic Toast with JavaScript

```html
<div id="toast-container" class="toast toast-top toast-end"></div>
<button class="btn" onclick="showToast()">Show Toast</button>
<script>
  function showToast() {
    const container = document.getElementById('toast-container');
    const toast = document.createElement('div');
    toast.className = 'alert alert-success';
    toast.innerHTML = `
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
      <span>Action completed successfully!</span>
    `;
    container.appendChild(toast);
    setTimeout(() => toast.remove(), 3000);
  }
</script>
```

## Rules

1. {MODIFIER} is optional and can have one of the placement class names
2. Toasts stack vertically when multiple toasts are in the same container
3. Use `z-index` to control stacking order if needed
4. Combine with [Alert](./alert.md) for styled toast content
5. Use JavaScript to dynamically add/remove toasts

## Related Components

- [Alert](./alert.md) - For alert content in toasts
- [Modal](./modal.md) - For dialogs
- [Progress](./progress.md) - For progress indicators
