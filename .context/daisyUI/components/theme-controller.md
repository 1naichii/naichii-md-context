# Theme Controller · daisyUI

Theme Controller allows you to control the theme of your daisyUI application. If a checked checkbox input or a checked radio input with `theme-controller` class exists in the page, the page will have the same theme as that input's value.

[Official Documentation](https://daisyui.com/components/theme-controller/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `theme-controller` | component | Theme controller input |

## Basic Syntax

```html
<input type="checkbox" value="{theme-name}" class="theme-controller" />
```

or

```html
<input type="radio" name="theme-select" value="{theme-name}" class="theme-controller" />
```

## Examples

### Checkbox Theme Controller

```html
<input type="checkbox" value="dark" class="theme-controller" />
<label class="btn btn-primary">Toggle Dark Mode</label>
```

### Radio Theme Controllers

```html
<div class="flex gap-4">
  <input type="radio" name="theme" value="light" class="theme-controller" checked />
  <label class="btn btn-ghost">Light</label>

  <input type="radio" name="theme" value="dark" class="theme-controller" />
  <label class="btn btn-ghost">Dark</label>

  <input type="radio" name="theme" value="cupcake" class="theme-controller" />
  <label class="btn btn-ghost">Cupcake</label>
</div>
```

### Theme Switcher with Dropdown

```html
<div class="dropdown dropdown-end">
  <label tabindex="0" class="btn btn-ghost">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-5 h-5"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 3v1m0 16v1m9-9h-1M4 12H3m15.364 6.364l-.707-.707M6.343 6.343l-.707-.707m12.728 0l-.707.707M6.343 17.657l-.707.707M16 12a4 4 0 11-8 0 4 4 0 018 0z"></path></svg>
  </label>
  <div tabindex="0" class="dropdown-content bg-base-100 rounded-box shadow-xl">
    <input type="radio" name="theme" value="light" class="theme-controller" checked />
    <label class="label">Light</label>

    <input type="radio" name="theme" value="dark" class="theme-controller" />
    <label class="label">Dark</label>

    <input type="radio" name="theme" value="synthwave" class="theme-controller" />
    <label class="label">Synthwave</label>
  </div>
</div>
```

### Theme Buttons in Navbar

```html
<div class="navbar bg-base-200">
  <div class="navbar-start">
    <a class="btn btn-ghost">Logo</a>
  </div>
  <div class="navbar-end gap-2">
    <input type="radio" name="theme" value="light" class="theme-controller" />
    <label class="btn btn-sm btn-ghost">Light</label>

    <input type="radio" name="theme" value="dark" class="theme-controller" />
    <label class="btn btn-sm btn-ghost">Dark</label>
  </div>
</div>
```

### Theme Selector with Visual Preview

```html
<div class="grid grid-cols-3 gap-4">
  <input type="radio" name="theme" value="light" class="theme-controller" checked />
  <label class="cursor-pointer">
    <div class="card bg-base-100 shadow-xl border border-base-300">
      <div class="card-body p-4">
        <div class="w-full h-12 bg-base-200 rounded"></div>
        <p class="text-center mt-2">Light</p>
      </div>
    </div>
  </label>

  <input type="radio" name="theme" value="dark" class="theme-controller" />
  <label class="cursor-pointer">
    <div class="card bg-base-100 shadow-xl border border-base-300">
      <div class="card-body p-4">
        <div class="w-full h-12 bg-base-200 rounded"></div>
        <p class="text-center mt-2">Dark</p>
      </div>
    </div>
  </label>

  <input type="radio" name="theme" value="cupcake" class="theme-controller" />
  <label class="cursor-pointer">
    <div class="card bg-base-100 shadow-xl border border-base-300">
      <div class="card-body p-4">
        <div class="w-full h-12 bg-base-200 rounded"></div>
        <p class="text-center mt-2">Cupcake</p>
      </div>
    </div>
  </label>
</div>
```

### Toggle Between Light and Dark

```html
<label class="swap swap-rotate btn btn-ghost">
  <input type="checkbox" value="dark" class="theme-controller" />
  <svg class="swap-on w-6 h-6 fill-current" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M5.64,17l-.71.71a1,1,0,0,0,0,1.41,1,1,0,0,0,1.41,0l.71-.71A1,1,0,0,0,5.64,17ZM5,12a1,1,0,0,0-1-1H3a1,1,0,0,0,0,2H4A1,1,0,0,0,5,12Zm7-7a1,1,0,0,0,1-1V3a1,1,0,0,0-2,0V4A1,1,0,0,0,12,5ZM5.64,7.05a1,1,0,0,0,.7.29,1,1,0,0,0,.71-.29,1,1,0,0,0,0-1.41l-.71-.71A1,1,0,0,0,4.93,6.34Zm12,.29a1,1,0,0,0,.7-.29l.71-.71a1,1,0,1,0-1.41-1.41L17,5.64a1,1,0,0,0,0,1.41A1,1,0,0,0,17.66,7.34ZM21,11H20a1,1,0,0,0,0,2h1a1,1,0,0,0,0-2Zm-9,8a1,1,0,0,0-1,1v1a1,1,0,0,0,2,0V20A1,1,0,0,0,12,19ZM18.36,17A1,1,0,0,0,17,18.36l.71.71a1,1,0,0,0,1.41,0,1,1,0,0,0,0-1.41ZM12,6.5A5.5,5.5,0,1,0,17.5,12,5.51,5.51,0,0,0,12,6.5Zm0,9A3.5,3.5,0,1,1,15.5,12,3.5,3.5,0,0,1,12,15.5Z"/></svg>
  <svg class="swap-off w-6 h-6 fill-current" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24"><path d="M21.64,13a1,1,0,0,0-1.05-.14,8.05,8.05,0,0,1-3.37.73A8.15,8.15,0,0,1,9.08,5.49a8.59,8.59,0,0,1,.25-2A1,1,0,0,0,8,2.36,10.14,10.14,0,1,0,22,14.05,1,1,0,0,0,21.64,13Zm-9.5,6.69A8.14,8.14,0,0,1,7.08,5.22v.27A10.15,10.15,0,0,0,17.22,15.63a9.79,9.79,0,0,0,2.1-.22A8.11,8.11,0,0,1,12.14,19.73Z"/></svg>
</label>
```

### Theme Controller in Settings Panel

```html
<div class="card bg-base-100 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Settings</h2>
    <div class="form-control">
      <label class="label">
        <span class="label-text">Theme</span>
      </label>
      <div class="join">
        <input type="radio" name="settings-theme" value="light" class="theme-controller join-item btn" checked />
        <label class="join-item btn">Light</label>

        <input type="radio" name="settings-theme" value="dark" class="theme-controller join-item btn" />
        <label class="join-item btn">Dark</label>

        <input type="radio" name="settings-theme" value="system" class="theme-controller join-item btn" />
        <label class="join-item btn">System</label>
      </div>
    </div>
  </div>
</div>
```

## Rules

1. The `value` attribute of the input element should be a valid daisyUI theme name
2. For checkbox: the theme applies when checked, removes when unchecked
3. For radio: only one radio with the same `name` can be checked
4. Only one theme controller should be active at a time (per input group)
5. The theme changes immediately when the input state changes

## Available Themes

Common daisyUI themes include:
- `light`, `dark`
- `cupcake`, `bumblebee`, `emerald`, `corporate`
- `synthwave`, `retro`, `cyberpunk`, `valentine`
- `halloween`, `garden`, `forest`, `aqua`
- `lofi`, `pastel`, `fantasy`, `wireframe`
- `black`, `luxury`, `dracula`, `cmyk`
- `autumn`, `business`, `acid`, `lemonade`
- `night`, `coffee`, `winter`, `procyon`

## Related Components

- [Toggle](./toggle.md) - For theme toggle switches
- [Radio](./radio.md) - For theme selection radios
- [Swap](./swap.md) - For theme swap buttons
