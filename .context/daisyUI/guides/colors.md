# Colors · daisyUI

daisyUI adds semantic color names to Tailwind CSS, allowing your design to automatically adapt to different themes.

## Color Names

### Brand Colors

| Color | Description |
|-------|-------------|
| `primary` | Primary brand color - the main color of your brand |
| `primary-content` | Foreground content color to use on primary color |
| `secondary` | Secondary brand color - optional secondary color of your brand |
| `secondary-content` | Foreground content color to use on secondary color |
| `accent` | Accent brand color - optional accent color of your brand |
| `accent-content` | Foreground content color to use on accent color |

### Neutral Colors

| Color | Description |
|-------|-------------|
| `neutral` | Neutral dark color - for not-saturated parts of UI |
| `neutral-content` | Foreground content color to use on neutral color |
| `base-100` | Base surface color of page - used for blank backgrounds |
| `base-200` | Base color, darker shade - to create elevations |
| `base-300` | Base color, even darker shade - to create elevations |
| `base-content` | Foreground content color to use on base color |

### Semantic Colors

| Color | Description |
|-------|-------------|
| `info` | Info color - for informative/helpful messages |
| `info-content` | Foreground content color to use on info color |
| `success` | Success color - for success/safe messages |
| `success-content` | Foreground content color to use on success color |
| `warning` | Warning color - for warning/caution messages |
| `warning-content` | Foreground content color to use on warning color |
| `error` | Error color - for error/danger/destructive messages |
| `error-content` | Foreground content color to use on error color |

## Using Colors

### In Utility Classes

daisyUI color names work like other Tailwind color names:

```html
<div class="bg-primary text-primary-content">Primary background</div>
<button class="btn btn-error">Error button</button>
<span class="text-accent">Accent text</span>
```

### Theme Adaptation

daisyUI color names include CSS variables as values, so they change based on the active theme:

```html
<div class="bg-primary">This color changes with the theme</div>
```

### No Dark Prefix Needed

You don't need `dark:` prefix for daisyUI colors:

```html
<!-- This works for both light and dark themes -->
<div class="bg-base-100 text-base-content">Content</div>
```

## Color Rules

1. **Use daisyUI colors** - Ideally only use daisyUI color names so colors change automatically based on theme
2. **Avoid fixed colors** - Using `text-red-500` will be the same red on all themes
3. **Avoid dark mode text colors** - Using `text-gray-800` on `bg-base-100` will be unreadable on dark theme
4. **Content colors have contrast** - `*-content` colors have good contrast compared to their associated colors
5. **Use base-* for majority** - When designing, use `base-*` colors for majority of the page
6. **Use primary for importance** - Use `primary` color for important elements

## Custom Theme Colors

When creating a custom theme, you define colors using CSS variables:

```css
@plugin "daisyui/theme" {
  name: "mytheme";
  default: true;

  --color-base-100: oklch(98% 0.02 240);
  --color-base-200: oklch(95% 0.03 240);
  --color-base-300: oklch(92% 0.04 240);
  --color-base-content: oklch(20% 0.05 240);
  --color-primary: oklch(55% 0.3 240);
  --color-primary-content: oklch(98% 0.01 240);
  --color-secondary: oklch(70% 0.25 200);
  --color-secondary-content: oklch(98% 0.01 200);
  --color-accent: oklch(65% 0.25 160);
  --color-accent-content: oklch(98% 0.01 160);
  --color-neutral: oklch(50% 0.05 240);
  --color-neutral-content: oklch(98% 0.01 240);
  --color-info: oklch(70% 0.2 220);
  --color-info-content: oklch(98% 0.01 220);
  --color-success: oklch(65% 0.25 140);
  --color-success-content: oklch(98% 0.01 140);
  --color-warning: oklch(80% 0.25 80);
  --color-warning-content: oklch(20% 0.05 80);
  --color-error: oklch(65% 0.3 30);
  --color-error-content: oklch(98% 0.01 30);
}
```

All CSS variables above are required. Colors can be OKLCH, hex, or other formats.

## Theme Generator

Use the visual tool at https://daisyui.com/theme-generator/ to create your own theme.
