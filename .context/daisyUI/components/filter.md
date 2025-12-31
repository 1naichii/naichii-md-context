# Filter · daisyUI

Filter is a group of radio buttons. Choosing one of the options will hide the others and shows a reset button next to the chosen option. Filter is useful for creating tab-like filter controls.

[Official Documentation](https://daisyui.com/components/filter/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `filter` | component | Filter container |
| `filter-reset` | part | Reset button styling |

## Basic Syntax

Using HTML form:
```html
<form class="filter">
  <input class="btn btn-square" type="reset" value="×"/>
  <input class="btn" type="radio" name="{NAME}" aria-label="Tab 1 title"/>
  <input class="btn" type="radio" name="{NAME}" aria-label="Tab 2 title"/>
</form>
```

Without HTML form:
```html
<div class="filter">
  <input class="btn filter-reset" type="radio" name="{NAME}" aria-label="×"/>
  <input class="btn" type="radio" name="{NAME}" aria-label="Tab 1 title"/>
  <input class="btn" type="radio" name="{NAME}" aria-label="Tab 2 title"/>
</div>
```

## Examples

### Basic Filter

```html
<form class="filter">
  <input class="btn btn-square" type="reset" value="×"/>
  <input class="btn" type="radio" name="filter" aria-label="All"/>
  <input class="btn" type="radio" name="filter" aria-label="Active"/>
  <input class="btn" type="radio" name="filter" aria-label="Completed"/>
</form>
```

### Filter with Text Labels

```html
<form class="filter">
  <input class="btn btn-square" type="reset" value="×"/>
  <input class="btn" type="radio" name="status" aria-label="All" checked/>
  <input class="btn" type="radio" name="status" aria-label="Pending"/>
  <input class="btn" type="radio" name="status" aria-label="Approved"/>
  <input class="btn" type="radio" name="status" aria-label="Rejected"/>
</form>
```

### Filter with Icons

```html
<form class="filter">
  <input class="btn btn-square" type="reset" value="×"/>
  <input class="btn" type="radio" name="view" aria-label="Grid" checked>
  <input class="btn" type="radio" name="view" aria-label="List">
  <input class="btn" type="radio" name="view" aria-label="Table">
</form>
```

### Colored Filter

```html
<form class="filter">
  <input class="btn btn-square btn-error" type="reset" value="×"/>
  <input class="btn btn-primary" type="radio" name="type" aria-label="Type A" checked/>
  <input class="btn btn-primary" type="radio" name="type" aria-label="Type B"/>
  <input class="btn btn-primary" type="radio" name="type" aria-label="Type C"/>
</form>
```

### Small Filter

```html
<form class="filter">
  <input class="btn btn-square btn-sm" type="reset" value="×"/>
  <input class="btn btn-sm" type="radio" name="size" aria-label="S" checked/>
  <input class="btn btn-sm" type="radio" name="size" aria-label="M"/>
  <input class="btn btn-sm" type="radio" name="size" aria-label="L"/>
  <input class="btn btn-sm" type="radio" name="size" aria-label="XL"/>
</form>
```

### Filter with JavaScript Integration

```html
<form class="filter" id="myFilter">
  <input class="btn btn-square" type="reset" value="×"/>
  <input class="btn" type="radio" name="category" value="all" aria-label="All" checked/>
  <input class="btn" type="radio" name="category" value="articles" aria-label="Articles"/>
  <input class="btn" type="radio" name="category" value="videos" aria-label="Videos"/>
  <input class="btn" type="radio" name="category" value="podcasts" aria-label="Podcasts"/>
</form>

<script>
  const filter = document.getElementById('myFilter');
  filter.addEventListener('change', (e) => {
    if (e.target.name === 'category') {
      // Handle filter change
      console.log('Selected category:', e.target.value);
    }
  });
</script>
```

### Filter Without Form (Div Based)

```html
<div class="filter">
  <input class="btn filter-reset" type="radio" name="style" aria-label="×"/>
  <input class="btn" type="radio" name="style" aria-label="Light" checked/>
  <input class="btn" type="radio" name="style" aria-label="Dark"/>
  <input class="btn" type="radio" name="style" aria-label="Auto"/>
</div>
```

## Rules

1. Replace `{NAME}` with a proper value, according to the context of the filter
2. Each set of radio inputs must have unique `name` attributes to avoid conflicts
3. Use `<form>` tag when possible; only use `<div>` if you can't use an HTML form for some reason
4. Use `filter-reset` class for the reset button when using a div container
5. Use `aria-label` for accessibility and to display button text

## Behavior

- When a radio button is selected, the reset button (×) appears next to it
- Clicking the reset button deselects all radio buttons and hides itself
- Only one radio button can be selected at a time

## Related Components

- [Button](./button.md) - For filter button styling
- [Radio](./radio.md) - For individual radio inputs
- [Join](./join.md) - For grouping buttons
- [Tabs](./tab.md) - For tab navigation
