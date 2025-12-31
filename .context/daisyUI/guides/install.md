# Installation · daisyUI

daisyUI 5 is a CSS component library for Tailwind CSS 4. It provides class names for common UI components.

## Requirements

daisyUI 5 requires **Tailwind CSS 4**.

## Installation via npm

Install daisyUI as a development dependency:

```bash
npm i -D daisyui@latest
```

Then add the plugin to your CSS file:

```css
@import "tailwindcss";
@plugin "daisyui";
```

## Installation via CDN

If you really want to use daisyUI from CDN, you can use both Tailwind CSS and daisyUI CDN files:

```html
<link href="https://cdn.jsdelivr.net/npm/daisyui@5" rel="stylesheet" type="text/css" />
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

## Tailwind CSS 4 Changes

In Tailwind CSS v4, the `tailwind.config.js` file is deprecated. You only need:

```css
@import "tailwindcss";
```

in your CSS file if Tailwind CSS is a node dependency.

## Complete CSS File Example

A complete CSS file with Tailwind CSS and daisyUI looks like this:

```css
@import "tailwindcss";
@plugin "daisyui";
```

That's it! You can now start using daisyUI component classes in your HTML.
