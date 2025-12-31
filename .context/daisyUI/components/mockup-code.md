# Mockup Code · daisyUI

Code mockup is used to show a block of code in a box that looks like a code editor.

[Official Documentation](https://daisyui.com/components/mockup-code/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `mockup-code` | component | Code mockup container |

## Basic Syntax

```html
<div class="mockup-code">
  <pre data-prefix="$"><code>npm i daisyui</code></pre>
</div>
```

## Examples

### Basic Code Mockup

```html
<div class="mockup-code">
  <pre data-prefix="$"><code>npm i daisyui</code></pre>
</div>
```

### Code Mockup with Multiple Lines

```html
<div class="mockup-code">
  <pre data-prefix="$"><code>npm i daisyui</code></pre>
  <pre data-prefix=">"><code>Installing...</code></pre>
  <pre data-prefix=">"><code>Done!</code></pre>
</div>
```

### Code Mockup with Syntax Highlighting

```html
<div class="mockup-code">
  <pre><code>const greeting = "Hello, World!";
console.log(greeting);</code></pre>
</div>
```

### Colored Prefix

```html
<div class="mockup-code">
  <pre data-prefix="~"><code>npm run dev</code></pre>
  <pre data-prefix="~"><code>Building...</code></pre>
</div>
```

### Code Mockup with Highlighted Line

```html
<div class="mockup-code">
  <pre data-prefix="$"><code>npm install</code></pre>
  <pre data-prefix="$" class="bg-warning text-warning-content"><code>npm run build</code></pre>
  <pre data-prefix="$"><code>npm start</code></pre>
</div>
```

### Code Mockup with Line Numbers

```html
<div class="mockup-code">
  <pre data-prefix="1"><code>const x = 1;</code></pre>
  <pre data-prefix="2"><code>const y = 2;</code></pre>
  <pre data-prefix="3"><code>const z = x + y;</code></pre>
</div>
```

### Code Mockup with Window Controls

```html
<div class="mockup-code bg-base-300">
  <pre data-prefix="$"><code>echo "Hello World"</code></pre>
  <pre data-prefix=">"><code>Output: Hello World</code></pre>
</div>
```

### Different Prefix Styles

```html
<div class="mockup-code">
  <pre data-prefix="user@localhost:~$"><code>ls -la</code></pre>
  <pre data-prefix="">drwxr-xr-x 2 user user 4096 Jan 1 12:00 .</pre>
  <pre data-prefix="">drwxr-xr-x 3 root root 4096 Jan 1 00:00 ..</pre>
</div>
```

### File Content Mockup

```html
<div class="mockup-code">
  <pre data-prefix=""><code>// This is a comment
function greet(name) {
  return `Hello, ${name}!`;
}

console.log(greet("World"));</code></pre>
</div>
```

### Code Mockup in Card

```html
<div class="card bg-base-100 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">Installation</h2>
    <p>Run this command to install daisyUI:</p>
    <div class="mockup-code bg-base-300">
      <pre data-prefix="$"><code>npm i daisyui@latest</code></pre>
    </div>
  </div>
</div>
```

## Rules

1. Use `<pre data-prefix="{prefix}">` to show a prefix before each line
2. Use `<code>` tag to add code syntax highlighting (requires additional library)
3. To highlight a line, add background/text color
4. Use Tailwind utilities for custom styling
5. Combine with [Card](./card.md) for presentation

## Related Components

- [Mockup Browser](./mockup-browser.md) - For browser window mockup
- [Mockup Phone](./mockup-phone.md) - For phone mockup
- [Mockup Window](./mockup-window.md) - For window mockup
