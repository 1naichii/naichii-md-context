# Configuration · daisyUI

Configure daisyUI themes and behavior using the `@plugin` directive in your CSS file.

## Basic Configuration

### Without Config

daisyUI works without any configuration:

```css
@plugin "daisyui";
```

### Light Theme Only

Configure daisyUI with only the `light` theme:

```css
@plugin "daisyui" {
  themes: light --default;
}
```

### All Default Configs

daisyUI with all default configurations:

```css
@plugin "daisyui" {
  themes: light --default, dark --prefersdark;
  root: ":root";
  include: ;
  exclude: ;
  prefix: ;
  logs: true;
}
```

## Configuration Options

### themes

Defines which themes are available in your project. The first theme is the default.

```css
@plugin "daisyui" {
  themes: light, dark, cupcake, bumblebee, emerald;
}
```

- `--default`: Sets this theme as the default
- `--prefersdark`: Sets this theme as the default for dark mode (prefers-color-scheme: dark)

### root

Specifies the CSS selector where theme CSS variables are added.

```css
root: ":root";  /* Default */
root: "html";   /* Alternative */
```

### include

Only include specific component classes. All other components are excluded.

```css
include: button, card, input;
```

### exclude

Exclude specific component classes or features.

```css
exclude: rootscrollgutter, checkbox;
```

### prefix

Add a prefix to all daisyUI classes.

```css
prefix: daisy-;  /* Classes become daisy-btn, daisy-card, etc. */
```

### logs

Enable or disable console logs from daisyUI.

```css
logs: false;  /* Disable logs */
```

## Complete Example

An example configuration with all built-in themes enabled:

```css
@plugin "daisyui" {
  themes: light, dark, cupcake, bumblebee --default, emerald, corporate, synthwave --prefersdark, retro, cyberpunk, valentine, halloween, garden, forest, aqua, lofi, pastel, fantasy, wireframe, black, luxury, dracula, cmyk, autumn, business, acid, lemonade, night, coffee, winter, dim, nord, sunset, caramellatte, abyss, silk;
  root: ":root";
  include: ;
  exclude: rootscrollgutter, checkbox;
  prefix: daisy-;
  logs: false;
}
```

In this config:
- All built-in themes are enabled
- `bumblebee` is the default theme
- `synthwave` is the prefers-dark theme (default dark mode)
- `rootscrollgutter` and `checkbox` components are excluded
- `daisy-` prefix is used for all daisyUI classes
- Console.log is disabled

All themes other than the default can be used by adding `data-theme="THEME_NAME"` to the `<html>` element.
