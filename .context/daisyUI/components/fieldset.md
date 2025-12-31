# Fieldset · daisyUI

Fieldset is a container for grouping related form elements. It includes fieldset-legend as a title and label as a description.

[Official Documentation](https://daisyui.com/components/fieldset/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `fieldset` | component | Fieldset container |
| `fieldset-legend` | part | Legend/title for fieldset |
| `label` | component | Label for description text |

## Basic Syntax

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">{title}</legend>
  {CONTENT}
  <p class="label">{description}</p>
</fieldset>
```

## Examples

### Basic Fieldset

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Personal Information</legend>
  <input type="text" class="input input-bordered" placeholder="Name" />
  <input type="email" class="input input-bordered mt-2" placeholder="Email" />
</fieldset>
```

### Fieldset with Description

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Personal Information</legend>
  <input type="text" class="input input-bordered" placeholder="Name" />
  <input type="email" class="input input-bordered mt-2" placeholder="Email" />
  <p class="fieldset-label">We'll never share your email with anyone else.</p>
</fieldset>
```

### Fieldset with Validation

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Contact Details</legend>
  <input type="email" class="input input-bordered validator" required placeholder="Email" />
  <p class="validator-hint">Enter a valid email address</p>
</fieldset>
```

### Fieldset with Colors

```html
<fieldset class="fieldset border border-primary p-4 rounded-box">
  <legend class="fieldset-legend text-primary">Primary Section</legend>
  <input type="text" class="input input-bordered" placeholder="Text" />
</fieldset>
```

### Fieldset with Checkboxes

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Preferences</legend>
  <label class="fieldset-label">
    <input type="checkbox" class="checkbox checkbox-sm" />
    <span>Email notifications</span>
  </label>
  <label class="fieldset-label mt-2">
    <input type="checkbox" class="checkbox checkbox-sm" />
    <span>SMS notifications</span>
  </label>
</fieldset>
```

### Fieldset with Radio Buttons

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Select Plan</legend>
  <label class="fieldset-label">
    <input type="radio" name="plan" class="radio radio-sm" />
    <span>Free Plan</span>
  </label>
  <label class="fieldset-label mt-2">
    <input type="radio" name="plan" class="radio radio-sm" />
    <span>Pro Plan</span>
  </label>
  <label class="fieldset-label mt-2">
    <input type="radio" name="plan" class="radio radio-sm" />
    <span>Enterprise Plan</span>
  </label>
</fieldset>
```

### Fieldset with Multiple Inputs

```html
<fieldset class="fieldset">
  <legend class="fieldset-legend">Address</legend>
  <input type="text" class="input input-bordered w-full" placeholder="Street Address" />
  <div class="flex gap-2 mt-2">
    <input type="text" class="input input-bordered w-2/3" placeholder="City" />
    <input type="text" class="input input-bordered w-1/3" placeholder="ZIP" />
  </div>
  <select class="select select-bordered mt-2 w-full">
    <option disabled selected>Select Country</option>
    <option>United States</option>
    <option>Canada</option>
    <option>United Kingdom</option>
  </select>
</fieldset>
```

### Disabled Fieldset

```html
<fieldset class="fieldset" disabled>
  <legend class="fieldset-legend">Disabled Section</legend>
  <input type="text" class="input input-bordered" placeholder="Disabled input" />
  <p class="fieldset-label">This fieldset is disabled</p>
</fieldset>
```

## Rules

1. You can use any element as a direct child of fieldset to add form elements
2. The `fieldset-legend` class styles the legend/title
3. Use `fieldset-label` for labels with checkboxes/radios within fieldset
4. Use the `disabled` attribute on the fieldset to disable all contained elements
5. Fieldset automatically groups form elements for accessibility

## Related Components

- [Input](./input.md) - For text input fields
- [Label](./label.md) - For input labels
- [Checkbox](./checkbox.md) - For checkbox options
- [Radio](./radio.md) - For radio options
- [Select](./select.md) - For dropdown selections
