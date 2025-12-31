# Upgrade to v5 · daisyUI

Guide for upgrading from daisyUI 4 to daisyUI 5.

## Major Changes

### Tailwind CSS 4 Required

daisyUI 5 requires **Tailwind CSS 4**. This is a major version change with breaking changes.

### No More tailwind.config.js

Tailwind CSS 4 no longer uses `tailwind.config.js`. Configuration is now done in the CSS file:

**v4 (old):**
```js
// tailwind.config.js
module.exports = {
  content: ["./src/**/*.{html,js}"],
  plugins: [require("daisyui")],
}
```

**v5 (new):**
```css
/* styles.css */
@import "tailwindcss";
@plugin "daisyui";
```

### New CSS Variable Naming

Color variables now use a new naming convention:

**v4 (old):**
```css
--p        /* primary */
--pc       /* primary content */
--s        /* secondary */
--sc       /* secondary content */
--a        /* accent */
--ac       /* accent content */
--n        /* neutral */
--nc       /* neutral content */
--b1       /* base-100 */
--b2       /* base-200 */
--b3       /* base-300 */
--bc       /* base content */
--in       /* info */
--inc      /* info content */
--su       /* success */
--suc      /* success content */
--wa       /* warning */
--wac      /* warning content */
--er       /* error */
--erc      /* error content */
```

**v5 (new):**
```css
--color-primary
--color-primary-content
--color-secondary
--color-secondary-content
--color-accent
--color-accent-content
--color-neutral
--color-neutral-content
--color-base-100
--color-base-200
--color-base-300
--color-base-content
--color-info
--color-info-content
--color-success
--color-success-content
--color-warning
--color-warning-content
--color-error
--color-error-content
```

### New Theme Configuration

**v4 (old):**
```js
// tailwind.config.js
module.exports = {
  themes: ["light", "dark"],
  darkTheme: "dark",
}
```

**v5 (new):**
```css
@plugin "daisyui" {
  themes: light --default, dark --prefersdark;
}
```

## New Features

### New Button Styles

- `btn-dash` - New dashed outline style
- `btn-soft` - New soft colored style

### New Size Modifier

- `btn-xl` - Extra large button size

### Other Components With New Styles

Many components now have `dash` and `soft` style variants:
- `alert-dash`, `alert-soft`
- `badge-dash`, `badge-soft`
- And more...

### Enhanced Theme Customization

Better support for custom themes with OKLCH color format and more customization options.

## Migration Steps

1. **Upgrade Tailwind CSS** to version 4
2. **Remove tailwind.config.js** (or keep it for non-daisyUI config)
3. **Update CSS file** with new `@plugin` syntax
4. **Update custom theme variables** if you have any
5. **Test your application** thoroughly

## Installation

```bash
npm install -D daisyui@latest
```

Then update your CSS:

```css
@import "tailwindcss";
@plugin "daisyui";
```

For more details, see the [v5 release notes](https://daisyui.com/docs/v5/).
