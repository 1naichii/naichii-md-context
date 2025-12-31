# Usage · daisyUI

Learn how to use daisyUI components and utility classes in your project.

## Basic Usage

You can style HTML elements by adding daisyUI class names to them. A component's style consists of:

1. **Component class** - The required component class
2. **Part classes** - Child parts of a component (optional)
3. **Modifier classes** - Style, color, size, behavior modifiers (optional)

### Example

```html
<button class="btn btn-primary">Click me</button>
```

- `btn` - Component class
- `btn-primary` - Color modifier

## Customization with Tailwind

If customization is not possible using existing daisyUI classes, you can use Tailwind CSS utility classes:

```html
<button class="btn px-10">Custom padding</button>
```

## Overriding Styles

If Tailwind utilities don't work due to CSS specificity issues, use the `!` modifier:

```html
<button class="btn bg-red-500!">Force red background</button>
```

This is a last resort solution and should be used sparingly.

## Creating Custom Components

If a component doesn't exist in daisyUI, create your own using Tailwind CSS utilities:

```html
<div class="p-4 bg-base-100 rounded-lg shadow-lg">Custom component</div>
```

## Responsive Design

When using Tailwind CSS `flex` and `grid` for layouts, use responsive utility prefixes:

```html
<div class="flex flex-col md:flex-row">
  <div>Column 1</div>
  <div>Column 2</div>
</div>
```

## Allowed Class Names

Only two types of class names are allowed:

1. **daisyUI class names** - Component classes from daisyUI
2. **Tailwind CSS utility classes** - Standard Tailwind utilities

## Best Practices

1. **Prefer daisyUI classes** - Use component classes over custom CSS
2. **No custom CSS** - You ideally won't need to write any custom CSS
3. **Use semantic colors** - Use daisyUI color names instead of specific colors
4. **Avoid fixed colors** - Don't use `text-gray-800` on `bg-base-100` as it will be unreadable on dark themes
5. **Responsive layouts** - Use responsive prefixes for layouts
6. **Placeholder images** - Use `https://picsum.photos/200/300` for placeholders with desired size
7. **Minimal fonts** - Don't add custom fonts unless necessary
8. **Avoid body styling** - Don't add `bg-base-100 text-base-content` to body unless necessary
9. **Refactoring UI** - Follow Refactoring UI book best practices for design decisions

## Class Name Categories

daisyUI class names fall into these categories (for reference only, not used in code):

| Type | Description | Example |
|------|-------------|---------|
| component | Required component class | `btn` |
| part | Child part of a component | `card-title` |
| style | Sets a specific style | `btn-outline` |
| behavior | Changes behavior | `btn-active` |
| color | Sets a specific color | `btn-primary` |
| size | Sets a specific size | `btn-lg` |
| placement | Sets placement | `dropdown-end` |
| direction | Sets direction | `flex-row` |
| modifier | Modifies in a specific way | `btn-wide` |
| variant | Prefixes for utility classes | `hover:btn-primary` |

## Common Pattern

Most daisyUI components follow this pattern:

```html
<tag class="component [style] [color] [size] [modifier]">Content</tag>
```

Example:

```html
<button class="btn btn-outline btn-primary btn-lg btn-wide">
  Large wide outline button
</button>
```

- `btn` - Component
- `btn-outline` - Style
- `btn-primary` - Color
- `btn-lg` - Size
- `btn-wide` - Modifier
