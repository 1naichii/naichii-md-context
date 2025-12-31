# Accordion · daisyUI

Accordion is used for showing and hiding content but only one item can stay open at a time.

[Official Documentation](https://daisyui.com/components/accordion/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `collapse` | component | Accordion collapse container |
| `collapse-title` | part | Collapse title |
| `collapse-content` | part | Collapse content |
| `collapse-arrow` | modifier | Show arrow indicator |
| `collapse-plus` | modifier | Show plus indicator |
| `collapse-open` | modifier | Start in open state |
| `collapse-close` | modifier | Start in closed state |

## Basic Syntax

```html
<div class="collapse {MODIFIER}">{CONTENT}</div>
```

where content is:
```html
<input type="radio" name="{name}" checked="{checked}" />
<div class="collapse-title">{title}</div>
<div class="collapse-content">{CONTENT}</div>
```

## Examples

### Basic Accordion

```html
<div class="collapse collapse-arrow bg-base-200 rounded-box">
  <input type="radio" name="accordion-1" checked="checked" />
  <div class="collapse-title text-xl font-medium">
    Click to open this one and close others
  </div>
  <div class="collapse-content">
    <p>Content for item 1</p>
  </div>
</div>
<div class="collapse collapse-arrow bg-base-200 rounded-box">
  <input type="radio" name="accordion-1" />
  <div class="collapse-title text-xl font-medium">
    Click to open this one and close others
  </div>
  <div class="collapse-content">
    <p>Content for item 2</p>
  </div>
</div>
<div class="collapse collapse-arrow bg-base-200 rounded-box">
  <input type="radio" name="accordion-1" />
  <div class="collapse-title text-xl font-medium">
    Click to open this one and close others
  </div>
  <div class="collapse-content">
    <p>Content for item 3</p>
  </div>
</div>
```

### Accordion with Plus Icon

```html
<div class="collapse collapse-plus bg-base-200 rounded-box">
  <input type="radio" name="accordion-2" checked="checked" />
  <div class="collapse-title text-xl font-medium">
    Item 1
  </div>
  <div class="collapse-content">
    <p>Content 1</p>
  </div>
</div>
<div class="collapse collapse-plus bg-base-200 rounded-box">
  <input type="radio" name="accordion-2" />
  <div class="collapse-title text-xl font-medium">
    Item 2
  </div>
  <div class="collapse-content">
    <p>Content 2</p>
  </div>
</div>
```

### Accordion with Bordered Items

```html
<div class="join w-full">
  <div class="collapse collapse-arrow join-item border border-base-300">
    <input type="radio" name="accordion-3" checked="checked" />
    <div class="collapse-title text-xl font-medium px-4">
      Item 1
    </div>
    <div class="collapse-content px-4">
      <p>Content 1</p>
    </div>
  </div>
  <div class="collapse collapse-arrow join-item border border-base-300">
    <input type="radio" name="accordion-3" />
    <div class="collapse-title text-xl font-medium px-4">
      Item 2
    </div>
    <div class="collapse-content px-4">
      <p>Content 2</p>
    </div>
  </div>
  <div class="collapse collapse-arrow join-item border border-base-300">
    <input type="radio" name="accordion-3" />
    <div class="collapse-title text-xl font-medium px-4">
      Item 3
    </div>
    <div class="collapse-content px-4">
      <p>Content 3</p>
    </div>
  </div>
</div>
```

### Accordion with Icons

```html
<div class="flex flex-col gap-2">
  <div class="collapse collapse-arrow bg-base-200 rounded-box">
    <input type="radio" name="accordion-4" />
    <div class="collapse-title text-xl font-medium flex items-center gap-2">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
      Home
    </div>
    <div class="collapse-content">
      <p>Home content goes here.</p>
    </div>
  </div>
  <div class="collapse collapse-arrow bg-base-200 rounded-box">
    <input type="radio" name="accordion-4" checked="checked" />
    <div class="collapse-title text-xl font-medium flex items-center gap-2">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-6 h-6"><path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
      About
    </div>
    <div class="collapse-content">
      <p>About content goes here.</p>
    </div>
  </div>
</div>
```

### Accordion in Card

```html
<div class="card bg-base-100 w-96 shadow-xl">
  <div class="card-body">
    <h2 class="card-title">FAQ</h2>
    <div class="flex flex-col gap-2">
      <div class="collapse collapse-arrow bg-base-200 rounded-box">
        <input type="radio" name="accordion-5" checked="checked" />
        <div class="collapse-title text-lg font-medium">
          Question 1?
        </div>
        <div class="collapse-content">
          <p>Answer to question 1 goes here.</p>
        </div>
      </div>
      <div class="collapse collapse-arrow bg-base-200 rounded-box">
        <input type="radio" name="accordion-5" />
        <div class="collapse-title text-lg font-medium">
          Question 2?
        </div>
        <div class="collapse-content">
          <p>Answer to question 2 goes here.</p>
        </div>
      </div>
    </div>
  </div>
</div>
```

### Colored Accordion

```html
<div class="collapse collapse-arrow bg-primary text-primary-content rounded-box">
  <input type="radio" name="accordion-6" />
  <div class="collapse-title text-xl font-medium">
    Primary Item
  </div>
  <div class="collapse-content">
    <p>Primary colored content.</p>
  </div>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier class names
2. Accordion uses radio inputs. All radio inputs with the same name work together and only one of them can be open at a time
3. If you have more than one set of accordion items on a page, use different names for the radio inputs on each set
4. Replace {name} with a unique name for the accordion group
5. Replace {checked} with `checked="checked"` if you want the accordion to be open by default

## Related Components

- [Collapse](./collapse.md) - For independent collapsible sections
- [Tabs](./tab.md) - For tabbed content
