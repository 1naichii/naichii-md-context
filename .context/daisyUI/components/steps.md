# Steps · daisyUI

Steps can be used to show a list of steps in a process.

[Official Documentation](https://daisyui.com/components/steps/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `steps` | component | Steps container |
| `step` | part | Individual step item |
| `step-icon` | part | Icon inside step |
| `step-neutral` | color | Neutral colored step |
| `step-primary` | color | Primary colored step |
| `step-secondary` | color | Secondary colored step |
| `step-accent` | color | Accent colored step |
| `step-info` | color | Info colored step |
| `step-success` | color | Success colored step |
| `step-warning` | color | Warning colored step |
| `step-error` | color | Error colored step |
| `steps-vertical` | direction | Vertical layout |
| `steps-horizontal` | direction | Horizontal layout (default) |

## Basic Syntax

```html
<ul class="steps {MODIFIER}">
  <li class="step">{step content}</li>
</ul>
```

## Examples

### Basic Steps

```html
<ul class="steps">
  <li class="step step-primary">Register</li>
  <li class="step step-primary">Choose plan</li>
  <li class="step">Purchase</li>
  <li class="step">Receive Product</li>
</ul>
```

### Vertical Steps

```html
<ul class="steps steps-vertical">
  <li class="step step-primary">Register</li>
  <li class="step step-primary">Choose plan</li>
  <li class="step">Purchase</li>
  <li class="step">Receive Product</li>
</ul>
```

### Steps with Colors

```html
<ul class="steps">
  <li class="step step-neutral">Register</li>
  <li class="step step-primary">Choose plan</li>
  <li class="step step-secondary">Purchase</li>
  <li class="step step-accent">Receive Product</li>
</ul>
```

### Steps with Custom Content

```html
<ul class="steps">
  <li class="step step-primary" data-content="1">Register</li>
  <li class="step step-primary" data-content="2">Choose plan</li>
  <li class="step" data-content="3">Purchase</li>
  <li class="step" data-content="4">Receive Product</li>
</ul>
```

### Steps with Icons

```html
<ul class="steps">
  <li class="step step-primary">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"></path></svg>
    Register
  </li>
  <li class="step step-primary">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 7v10a2 2 0 002 2h14a2 2 0 002-2V9a2 2 0 00-2-2h-6l-2-2H5a2 2 0 00-2 2z"></path></svg>
    Choose plan
  </li>
  <li class="step">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z"></path></svg>
    Purchase
  </li>
  <li class="step">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5 8h14M5 8a2 2 0 110-4h14a2 2 0 110 4M5 8v10a2 2 0 002 2h10a2 2 0 002-2V8m-9 4h4"></path></svg>
    Receive Product
  </li>
</ul>
```

### Small Steps

```html
<ul class="steps steps-lg lg:steps-md">
  <li class="step step-primary">Register</li>
  <li class="step step-primary">Choose plan</li>
  <li class="step">Purchase</li>
</ul>
```

### Steps with Descriptions

```html
<ul class="steps">
  <li class="step step-primary">
    <div class="font-bold">Register</div>
    <div class="text-xs">Create your account</div>
  </li>
  <li class="step step-primary">
    <div class="font-bold">Choose plan</div>
    <div class="text-xs">Select a pricing plan</div>
  </li>
  <li class="step">
    <div class="font-bold">Purchase</div>
    <div class="text-xs">Complete payment</div>
  </li>
</ul>
```

### Responsive Steps

```html
<ul class="steps steps-vertical lg:steps-horizontal">
  <li class="step step-primary">Register</li>
  <li class="step step-primary">Choose plan</li>
  <li class="step">Purchase</li>
  <li class="step">Receive Product</li>
</ul>
```

### Colored Steps

```html
<ul class="steps">
  <li class="step step-primary">Step 1</li>
  <li class="step step-secondary">Step 2</li>
  <li class="step step-accent">Step 3</li>
  <li class="step step-success">Step 4</li>
</ul>
```

## Rules

1. {MODIFIER} is optional and can have one of each direction/color class names
2. To make a step active, add the `step-primary` class (or other color class)
3. You can add an icon in each step using `step-icon` class
4. To display data in `data-content`, use `data-content="{value}"` at the `<li>`
5. Use responsive classes for adaptive layouts

## Related Components

- [Timeline](./timeline.md) - For chronological events
- [Breadcrumb](./breadcrumbs.md) - For navigation paths
