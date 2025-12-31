# Text Rotate · daisyUI

Text Rotate can show up to 6 lines of text, one at a time, with an infinite loop animation. Duration is 10 seconds by default. The animation will pause on hover.

[Official Documentation](https://daisyui.com/components/text-rotate/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `text-rotate` | component | Text rotation container |

## Basic Syntax

```html
<span class="text-rotate">
  <span>
    <span>Word 1</span>
    <span>Word 2</span>
    <span>Word 3</span>
    <span>Word 4</span>
    <span>Word 5</span>
    <span>Word 6</span>
  </span>
</span>
```

## Examples

### Basic Text Rotate

```html
<span class="text-rotate">
  <span>
    <span>Design</span>
    <span>Develop</span>
    <span>Deploy</span>
  </span>
</span>
```

### Large Font Size, Horizontally Centered

```html
<span class="text-rotate max-md:text-3xl text-7xl font-title">
  <span class="justify-items-center">
    <span>DESIGN</span>
    <span>DEVELOP</span>
    <span>DEPLOY</span>
    <span>SCALE</span>
    <span>MAINTAIN</span>
    <span>REPEAT</span>
  </span>
</span>
```

### Rotating Words in a Sentence

```html
<span>
  Providing AI Agents for
  <span class="text-rotate">
    <span>
      <span>Designers</span>
      <span>Developers</span>
      <span>Managers</span>
    </span>
  </span>
</span>
```

### Different Colors for Each Word

```html
<span>
  Providing AI Agents for
  <span class="text-rotate">
    <span>
      <span class="bg-teal-400 text-teal-800 px-2">Designers</span>
      <span class="bg-red-400 text-red-800 px-2">Developers</span>
      <span class="bg-blue-400 text-blue-800 px-2">Managers</span>
    </span>
  </span>
</span>
```

### Custom Line Height

```html
<span class="text-rotate max-md:text-3xl text-7xl font-title leading-[2]">
  <span class="justify-items-center">
    <span>📐 DESIGN</span>
    <span>⌨️ DEVELOP</span>
    <span>🌎 DEPLOY</span>
    <span>🌱 SCALE</span>
    <span>🔧 MAINTAIN</span>
    <span>♻️ REPEAT</span>
  </span>
</span>
```

### Custom Duration

```html
<!-- 12 seconds duration -->
<span class="text-rotate duration-12000">
  <span>
    <span>Fast</span>
    <span>Medium</span>
    <span>Slow</span>
  </span>
</span>
```

### Text Rotate in Hero Section

```html
<div class="hero bg-base-200">
  <div class="hero-content text-center">
    <div class="max-w-md">
      <h1 class="text-5xl font-bold">
        We help you
        <span class="text-rotate text-primary">
          <span>
            <span>Build</span>
            <span>Ship</span>
            <span>Grow</span>
          </span>
        </span>
      </h1>
      <p class="py-6">Amazing products for amazing people.</p>
    </div>
  </div>
</div>
```

### Text Rotate with Links

```html
<span class="text-rotate text-2xl">
  <span>
    <span><a href="/design" class="link link-primary">Design</a></span>
    <span><a href="/code" class="link link-primary">Code</a></span>
    <span><a href="/deploy" class="link link-primary">Deploy</a></span>
  </span>
</span>
```

### Small Text Rotate

```html
<span class="text-rotate text-sm">
  <span>
    <span>Option 1</span>
    <span>Option 2</span>
    <span>Option 3</span>
  </span>
</span>
```

### Text Rotate in Button

```html
<button class="btn btn-primary btn-lg">
  <span class="text-rotate">
    <span>
      <span>Get Started</span>
      <span>Join Now</span>
      <span>Sign Up</span>
    </span>
  </span>
</button>
```

### Text Rotate with Badges

```html
<span class="text-rotate">
  <span>
    <span><span class="badge badge-primary">New</span> Features</span>
    <span><span class="badge badge-secondary">Hot</span> Updates</span>
    <span><span class="badge badge-accent">Limited</span> Offers</span>
  </span>
</span>
```

## Rules

1. `text-rotate` must have one span or div inside it that contains 2 to 6 spans/divs for each line of text
2. Total duration of the loop is 10000 milliseconds (10 seconds) by default
3. You can set custom duration using `duration-{value}` utility class, where value is in milliseconds
4. For example: `duration-12000` for 12 seconds, `duration-5000` for 5 seconds
5. The animation pauses on hover by default

## Animation Behavior

- Each word/phrase appears one at a time
- Words cycle infinitely in order
- Default cycle time: 10 seconds total (divided by number of items)
- Animation pauses when mouse hovers over the element
- Only 2 to 6 items are supported

## Responsive Tips

```html
<!-- Different sizes for different breakpoints -->
<span class="text-rotate max-md:text-xl text-4xl lg:text-6xl">
  <span>
    <span>Responsive</span>
    <span>Adaptive</span>
    <span>Flexible</span>
  </span>
</span>
```

## Related Components

- [Typewriter](https://daisyui.com/components/typewriter/) - For typewriter effect (if available)
- [Loading](./loading.md) - For loading animations
- [Swap](./swap.md) - For swap animations
