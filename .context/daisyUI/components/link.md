# Link · daisyUI

Link adds the missing underline style to links.

[Official Documentation](https://daisyui.com/components/link/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `link` | component | Link element |
| `link-hover` | style | Show underline on hover |
| `link-neutral` | color | Neutral colored link |
| `link-primary` | color | Primary colored link |
| `link-secondary` | color | Secondary colored link |
| `link-accent` | color | Accent colored link |
| `link-success` | color | Success colored link |
| `link-info` | color | Info colored link |
| `link-warning` | color | Warning colored link |
| `link-error` | color | Error colored link |

## Basic Syntax

```html
<a class="link {MODIFIER}">Click me</a>
```

## Examples

### Basic Link

```html
<a class="link">Default link</a>
```

### Link with Hover

```html
<a class="link link-hover">Link with hover</a>
```

### Link with Colors

```html
<a class="link link-neutral">Neutral</a>
<a class="link link-primary">Primary</a>
<a class="link link-secondary">Secondary</a>
<a class="link link-accent">Accent</a>
<a class="link link-success">Success</a>
<a class="link link-info">Info</a>
<a class="link link-warning">Warning</a>
<a class="link link-error">Error</a>
```

### Link with Icon

```html
<a class="link link-primary">
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 mr-1"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
  Learn more
</a>
```

### Link in Text

```html
<p>
  This is a paragraph with a <a class="link link-primary">styled link</a> in the middle.
</p>
```

### Link with No Accent

```html
<a class="link link-hover">Uses accent color by default</a>
<a class="link link-hover link-no-accent">Doesn't use accent color</a>
```

### Colored Links with Hover

```html
<a class="link link-primary link-hover">Primary link</a>
<a class="link link-secondary link-hover">Secondary link</a>
<a class="link link-accent link-hover">Accent link</a>
```

### External Link

```html
<a class="link link-primary" href="#" target="_blank">
  External link
  <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-3 h-3 ml-1"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"></path></svg>
</a>
```

### Underlined Link

```html
<a class="link link-primary underline">Always underlined</a>
```

### Link in Button Style

```html
<a class="link link-hover">Click here</a> to learn more about our <a class="link link-primary link-hover">services</a>.

## Rules

1. {MODIFIER} is optional and can have one of the modifier class names
2. Use with `a` tags for proper semantics
3. Combine with Tailwind utilities for additional styling
4. By default, links use the accent color

## Related Components

- [Button](./button.md) - For button-styled links
- [Breadcrumb](./breadcrumbs.md) - For breadcrumb links
