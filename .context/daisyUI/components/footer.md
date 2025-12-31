# Footer · daisyUI

Footer can contain logo, copyright notice, and links to other pages.

[Official Documentation](https://daisyui.com/components/footer/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `footer` | component | Main footer container |
| `footer-title` | part | Title for a footer section |
| `footer-center` | placement | Centers footer content |
| `footer-horizontal` | direction | Horizontal footer layout |
| `footer-vertical` | direction | Vertical footer layout |

## Basic Syntax

```html
<footer class="footer {MODIFIER}">
  <nav>
    <h6 class="footer-title">Category</h6>
    <a class="link link-hover">Link 1</a>
    <a class="link link-hover">Link 2</a>
  </nav>
  {MORE_CONTENT}
</footer>
```

## Examples

### Basic Footer

```html
<footer class="footer p-10 bg-base-200 text-base-content">
  <nav>
    <h6 class="footer-title">Services</h6>
    <a class="link link-hover">Branding</a>
    <a class="link link-hover">Design</a>
    <a class="link link-hover">Marketing</a>
  </nav>
  <nav>
    <h6 class="footer-title">Company</h6>
    <a class="link link-hover">About us</a>
    <a class="link link-hover">Contact</a>
    <a class="link link-hover">Jobs</a>
  </nav>
  <nav>
    <h6 class="footer-title">Legal</h6>
    <a class="link link-hover">Terms of use</a>
    <a class="link link-hover">Privacy policy</a>
    <a class="link link-hover">Cookie policy</a>
  </nav>
</footer>
```

### Centered Footer

```html
<footer class="footer footer-center p-10 bg-base-200 text-base-content rounded">
  <nav class="grid grid-flow-col gap-4">
    <a class="link link-hover">About us</a>
    <a class="link link-hover">Contact</a>
    <a class="link link-hover">Jobs</a>
  </nav>
  <nav>
    <div class="grid grid-flow-col gap-4">
      <a class="link">Twitter</a>
      <a class="link">YouTube</a>
      <a class="link">Facebook</a>
    </div>
  </nav>
  <aside>
    <p>Copyright © 2024 - All right reserved by ACME Industries Ltd</p>
  </aside>
</footer>
```

### Footer with Logo

```html
<footer class="footer p-10 bg-base-200 text-base-content">
  <aside>
    <svg width="50" height="50" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg" class="fill-current">
      <path d="M22.7 9c-.9-.3-1.9-.5-2.9-.5-2.6 0-5 1.4-6.3 3.6-.3-3.5-3.3-6.3-6.9-6.3-3.8 0-6.9 3-7 6.8 0 .1 0 .2 0 .2v.2c0 .4.1.8.2 1.2 1.1 4.1 4.8 7.2 9.2 7.5.5 0 1 .1 1.5.1 3.3 0 6.3-1.5 8.3-3.9.3-.4.6-.8.9-1.2v-7.9z"></path>
    </svg>
    <p>ACME Industries Ltd.<br>Providing reliable tech since 1992</p>
  </aside>
  <nav>
    <h6 class="footer-title">Services</h6>
    <a class="link link-hover">Branding</a>
    <a class="link link-hover">Design</a>
    <a class="link link-hover">Marketing</a>
  </nav>
  <nav>
    <h6 class="footer-title">Company</h6>
    <a class="link link-hover">About us</a>
    <a class="link link-hover">Contact</a>
    <a class="link link-hover">Jobs</a>
  </nav>
  <nav>
    <h6 class="footer-title">Legal</h6>
    <a class="link link-hover">Terms of use</a>
    <a class="link link-hover">Privacy policy</a>
    <a class="link link-hover">Cookie policy</a>
  </nav>
</footer>
```

### Responsive Footer

```html
<footer class="footer p-10 bg-base-200 text-base-content sm:footer-horizontal">
  <nav>
    <h6 class="footer-title">Services</h6>
    <a class="link link-hover">Branding</a>
    <a class="link link-hover">Design</a>
  </nav>
  <nav>
    <h6 class="footer-title">Company</h6>
    <a class="link link-hover">About us</a>
    <a class="link link-hover">Contact</a>
  </nav>
</footer>
```

## Rules

1. {MODIFIER} is optional and can have one of each placement/direction class names
2. Use `sm:footer-horizontal` or `lg:footer-horizontal` for responsive layouts
3. Suggestion - use `bg-base-200` for background color
4. Use multiple `<nav>` tags to organize footer sections

## Related Components

- [Link](./link.md) - For footer links
- [Navbar](./navbar.md) - For top navigation
