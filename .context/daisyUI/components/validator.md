# Validator · daisyUI

Validator class changes the color of form elements to error or success based on input's validation rules.

[Official Documentation](https://daisyui.com/components/validator/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `validator` | component | Adds validation styling to form elements |
| `validator-hint` | part | Hint text for validation messages |

## Basic Syntax

```html
<input type="{type}" class="input validator" required />
<p class="validator-hint">Error message</p>
```

## Examples

### Basic Validator

```html
<input type="text" class="input input-bordered validator" required placeholder="Required field" />
<p class="validator-hint">This field is required</p>
```

### Email Validation

```html
<input type="email" class="input input-bordered validator" placeholder="Email" />
<p class="validator-hint">Enter a valid email address</p>
```

### Password Validation with Pattern

```html
<input type="password" class="input input-bordered validator" pattern=".{8,}" placeholder="Password" />
<p class="validator-hint">Must be at least 8 characters</p>
```

### Select Validation

```html
<select class="select select-bordered validator" required>
  <option disabled selected value="">Select an option</option>
  <option>Option 1</option>
  <option>Option 2</option>
  <option>Option 3</option>
</select>
<p class="validator-hint">Please select an option</p>
```

### Textarea Validation

```html
<textarea class="textarea textarea-bordered validator" minlength="10" placeholder="Message"></textarea>
<p class="validator-hint">Minimum 10 characters required</p>
```

### Checkbox Validation

```html
<label class="label cursor-pointer">
  <input type="checkbox" class="checkbox checkbox-primary validator" required />
  <span class="label-text">I agree to the terms and conditions</span>
</label>
<p class="validator-hint">You must agree to continue</p>
```

### Range Validation

```html
<input type="number" class="input input-bordered validator" min="1" max="100" placeholder="Age" />
<p class="validator-hint">Enter a value between 1 and 100</p>
```

### File Input Validation

```html
<input type="file" class="file-input file-input-bordered validator" accept="image/*" required />
<p class="validator-hint">Please select an image file</p>
```

### Multiple Validations in Form

```html
<form class="flex flex-col gap-4">
  <div>
    <input type="text" class="input input-bordered validator" required placeholder="Name" />
    <p class="validator-hint">Name is required</p>
  </div>
  <div>
    <input type="email" class="input input-bordered validator" required placeholder="Email" />
    <p class="validator-hint">Valid email required</p>
  </div>
  <div>
    <input type="password" class="input input-bordered validator" minlength="8" placeholder="Password" />
    <p class="validator-hint">At least 8 characters</p>
  </div>
  <button type="submit" class="btn btn-primary">Submit</button>
</form>
```

## Rules

1. Use with `input`, `select`, `textarea` elements
2. Use HTML5 validation attributes like `required`, `pattern`, `minlength`, `maxlength`, `min`, `max`
3. The `validator-hint` class styles the validation message text
4. Validation styles apply automatically based on the input's validity state
5. Combine with form elements for proper validation feedback

## Related Components

- [Input](./input.md) - For text input fields
- [Select](./select.md) - For dropdown selections
- [Textarea](./textarea.md) - For multi-line text input
- [Fieldset](./fieldset.md) - For grouping form elements
