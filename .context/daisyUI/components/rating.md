# Rating · daisyUI

Rating is a set of radio buttons that allow the user to rate something.

[Official Documentation](https://daisyui.com/components/rating/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `rating` | component | Rating container |
| `rating-half` | modifier | Enable half-star ratings |
| `rating-hidden` | modifier | Hidden rating input |
| `rating-xs` | size | Extra small rating |
| `rating-sm` | size | Small rating |
| `rating-md` | size | Medium rating |
| `rating-lg` | size | Large rating |
| `rating-xl` | size | Extra large rating |

## Basic Syntax

```html
<div class="rating {MODIFIER}">
  <input type="radio" name="rating-1" class="mask mask-star" />
</div>
```

## Examples

### Basic Rating

```html
<div class="rating">
  <input type="radio" name="rating-1" class="mask mask-star" />
  <input type="radio" name="rating-1" class="mask mask-star" />
  <input type="radio" name="rating-1" class="mask mask-star" />
  <input type="radio" name="rating-1" class="mask mask-star" />
  <input type="radio" name="rating-1" class="mask mask-star" />
</div>
```

### Rating with Default Value

```html
<div class="rating">
  <input type="radio" name="rating-2" class="mask mask-star" />
  <input type="radio" name="rating-2" class="mask mask-star" checked />
  <input type="radio" name="rating-2" class="mask mask-star" />
  <input type="radio" name="rating-2" class="mask mask-star" />
  <input type="radio" name="rating-2" class="mask mask-star" />
</div>
```

### Half Star Rating

```html
<div class="rating rating-half">
  <input type="radio" name="rating-3" class="mask mask-star-2 bg-yellow-400" />
  <input type="radio" name="rating-3" class="mask mask-star-2 bg-yellow-400" />
  <input type="radio" name="rating-3" class="mask mask-star-2 bg-yellow-400" />
  <input type="radio" name="rating-3" class="mask mask-star-2 bg-yellow-400" checked />
  <input type="radio" name="rating-3" class="mask mask-star-2 bg-yellow-400" />
</div>
```

### Rating with Sizes

```html
<div class="rating rating-xs">
  <input type="radio" name="rating-4" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-4" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-4" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-4" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-4" class="mask mask-star bg-orange-400" />
</div>
<div class="rating rating-sm">
  <input type="radio" name="rating-5" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-5" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-5" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-5" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-5" class="mask mask-star bg-orange-400" />
</div>
<div class="rating rating-md">
  <input type="radio" name="rating-6" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-6" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-6" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-6" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-6" class="mask mask-star bg-orange-400" />
</div>
<div class="rating rating-lg">
  <input type="radio" name="rating-7" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-7" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-7" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-7" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-7" class="mask mask-star bg-orange-400" />
</div>
<div class="rating rating-xl">
  <input type="radio" name="rating-8" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-8" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-8" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-8" class="mask mask-star bg-orange-400" />
  <input type="radio" name="rating-8" class="mask mask-star bg-orange-400" />
</div>
```

### Rating with Custom Colors

```html
<div class="rating">
  <input type="radio" name="rating-9" class="mask mask-star bg-red-400" />
  <input type="radio" name="rating-9" class="mask mask-star bg-red-400" />
  <input type="radio" name="rating-9" class="mask mask-star bg-red-400" />
  <input type="radio" name="rating-9" class="mask mask-star bg-red-400" />
  <input type="radio" name="rating-9" class="mask mask-star bg-red-400" />
</div>
```

### Rating with Reset

```html
<div class="rating">
  <input type="radio" name="rating-10" class="rating-hidden" />
  <input type="radio" name="rating-10" class="mask mask-star bg-green-500" />
  <input type="radio" name="rating-10" class="mask mask-star bg-green-500" />
  <input type="radio" name="rating-10" class="mask mask-star bg-green-500" />
  <input type="radio" name="rating-10" class="mask mask-star bg-green-500" />
  <input type="radio" name="rating-10" class="mask mask-star bg-green-500" />
</div>
```

### Read-only Rating Display

```html
<div class="rating rating-md rating-half">
  <input type="radio" name="rating-11" class="mask mask-star-2 bg-yellow-400" disabled />
  <input type="radio" name="rating-11" class="mask mask-star-2 bg-yellow-400" disabled />
  <input type="radio" name="rating-11" class="mask mask-star-2 bg-yellow-400" disabled checked />
  <input type="radio" name="rating-11" class="mask mask-star-2 bg-yellow-400" disabled />
  <input type="radio" name="rating-11" class="mask mask-star-2 bg-yellow-400" disabled />
</div>
```

### Rating with Icons (using mask classes)

```html
<div class="rating">
  <input type="radio" name="rating-12" class="mask mask-heart bg-red-400" />
  <input type="radio" name="rating-12" class="mask mask-heart bg-red-400" />
  <input type="radio" name="rating-12" class="mask mask-heart bg-red-400" />
  <input type="radio" name="rating-12" class="mask mask-heart bg-red-400" />
  <input type="radio" name="rating-12" class="mask mask-heart bg-red-400" />
</div>
```

### Rating in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Rate this product</h2>
    <div class="rating">
      <input type="radio" name="rating-13" class="mask mask-star bg-orange-400" />
      <input type="radio" name="rating-13" class="mask mask-star bg-orange-400" />
      <input type="radio" name="rating-13" class="mask mask-star bg-orange-400" />
      <input type="radio" name="rating-13" class="mask mask-star bg-orange-400" />
      <input type="radio" name="rating-13" class="mask mask-star bg-orange-400" checked />
    </div>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier/size class names
2. Each set of rating inputs should have unique `name` attributes to avoid conflicts with other ratings on the same page
3. Add `rating-hidden` for the first radio to make it hidden so user can clear the rating
4. Use `mask-star` or other mask classes for different shapes
5. Use color utilities to change star colors

## Related Components

- [Radio](./radio.md) - For radio button inputs
- [Mask](./mask.md) - For different star shapes
