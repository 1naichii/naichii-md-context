# Timeline · daisyUI

Timeline component shows a list of events in chronological order.

[Official Documentation](https://daisyui.com/components/timeline/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `timeline` | component | Timeline container |
| `timeline-start` | part | Start content (left) |
| `timeline-middle` | part | Middle content (center) |
| `timeline-end` | part | End content (right) |
| `timeline-snap-icon` | modifier | Snap icon to start |
| `timeline-box` | modifier | Box style for items |
| `timeline-compact` | modifier | Compact layout |
| `timeline-vertical` | direction | Vertical (default) |
| `timeline-horizontal` | direction | Horizontal |

## Basic Syntax

```html
<ul class="timeline {MODIFIER}">
  <li>
    <div class="timeline-start">{start}</div>
    <div class="timeline-middle">{icon}</div>
    <div class="timeline-end">{end}</div>
  </li>
</ul>
```

## Examples

### Basic Timeline

```html
<ul class="timeline">
  <li>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end timeline-box">Event 1</div>
  </li>
  <li>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end timeline-box">Event 2</div>
  </li>
</ul>
```

### Vertical Timeline

```html
<ul class="timeline timeline-vertical">
  <li>
    <div class="timeline-start">1984</div>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end timeline-box">First Mac shipped</div>
  </li>
  <li>
    <div class="timeline-start">1998</div>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end timeline-box">Google founded</div>
  </li>
</ul>
```

### Horizontal Timeline

```html
<ul class="timeline timeline-horizontal">
  <li>
    <div class="timeline-start">Step 1</div>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end">Process</div>
  </li>
  <li>
    <div class="timeline-start">Step 2</div>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end">Review</div>
  </li>
</ul>
```

### Timeline with Icons

```html
<ul class="timeline timeline-snap-icon max-md:timeline-compact">
  <li>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6 text-primary"><path d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
    </div>
    <div class="timeline-end timeline-box">Order Placed</div>
  </li>
  <li>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6 text-primary"><path d="M13 10V3L4 14h7v7l9-11h-7z"></path></svg>
    </div>
    <div class="timeline-end timeline-box">Shipped</div>
  </li>
  <li>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="currentColor" class="w-6 h-6 text-success"><path d="M5 13l4 4L19 7"></path></svg>
    </div>
    <div class="timeline-end timeline-box">Delivered</div>
  </li>
</ul>
```

### Compact Timeline

```html
<ul class="timeline timeline-compact">
  <li>
    <div class="timeline-start">2024-01-01</div>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end">Event description</div>
  </li>
</ul>
```

### Timeline Box Style

```html>
<ul class="timeline">
  <li>
    <div class="timeline-start">2024</div>
    <div class="timeline-middle">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 12h14"></path></svg>
    </div>
    <div class="timeline-end">
      <div class="timeline-box">Event with box style</div>
    </div>
  </li>
</ul>
```

### Timeline with Cards

```html
<ul class="timeline">
  <li>
    <div class="timeline-start">9:00 AM</div>
    <div class="timeline-middle">
      <div class="badge badge-primary"></div>
    </div>
    <div class="timeline-end">
      <div class="card bg-base-100 shadow-xl">
        <div class="card-body">
          <h3 class="card-title">Meeting started</h3>
          <p>Team meeting to discuss project progress</p>
        </div>
      </div>
    </div>
  </li>
</ul>
```

### Timeline with Colored Icons

```html
<ul class="timeline timeline-snap-icon">
  <li>
    <div class="timeline-middle">
      <div class="bg-primary text-primary-content rounded-full w-6 h-6 flex items-center justify-center">1</div>
    </div>
    <div class="timeline-end timeline-box">Step 1</div>
  </li>
  <li>
    <div class="timeline-middle">
      <div class="bg-secondary text-secondary-content rounded-full w-6 h-6 flex items-center justify-center">2</div>
    </div>
    <div class="timeline-end timeline-box">Step 2</div>
  </li>
  <li>
    <div class="timeline-middle">
      <div class="bg-accent text-accent-content rounded-full w-6 h-6 flex items-center justify-center">3</div>
    </div>
    <div class="timeline-end timeline-box">Step 3</div>
  </li>
</ul>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier/direction class names
2. To make a vertical timeline, add the `timeline-vertical` class to the `ul` element or just do nothing (because it's the default style)
3. Add `timeline-snap-icon` to snap the icon to the start instead of middle
4. Add the `timeline-compact` class to force all items on one side

## Related Components

- [Steps](./steps.md) - For step indicators
- [Chat](./chat.md) - For chat bubbles
