# Tabs · daisyUI

Tabs can be used to show a list of links in a tabbed format.

[Official Documentation](https://daisyui.com/components/tab/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `tabs` | component | Tabs container |
| `tab` | part | Individual tab item |
| `tab-content` | part | Tab content panel |
| `tabs-box` | style | Boxed style tabs |
| `tabs-border` | style | Bordered style tabs |
| `tabs-lift` | style | Lifted style tabs |
| `tab-active` | modifier | Active tab |
| `tab-disabled` | modifier | Disabled tab |
| `tabs-top` | placement | Tabs on top (default) |
| `tabs-bottom` | placement | Tabs on bottom |

## Basic Syntax

### Using buttons

```html
<div role="tablist" class="tabs {MODIFIER}">
  <button role="tab" class="tab">Tab</button>
</div>
```

### Using radio inputs

```html
<div role="tablist" class="tabs tabs-box">
  <input type="radio" name="my_tabs" class="tab" aria-label="Tab" />
</div>
```

## Examples

### Basic Tabs

```html
<div role="tablist" class="tabs">
  <button role="tab" class="tab">Tab 1</button>
  <button role="tab" class="tab tab-active">Tab 2</button>
  <button role="tab" class="tab">Tab 3</button>
</div>
```

### Boxed Tabs

```html
<div role="tablist" class="tabs tabs-box">
  <button role="tab" class="tab">Tab 1</button>
  <button role="tab" class="tab tab-active">Tab 2</button>
  <button role="tab" class="tab">Tab 3</button>
</div>
```

### Bordered Tabs

```html
<div role="tablist" class="tabs tabs-bordered">
  <button role="tab" class="tab">Tab 1</button>
  <button role="tab" class="tab tab-active">Tab 2</button>
  <button role="tab" class="tab">Tab 3</button>
</div>
```

### Lifted Tabs

```html
<div role="tablist" class="tabs tabs-lift">
  <button role="tab" class="tab">
    <span class="tab-label">Tab 1</span>
  </button>
  <button role="tab" class="tab tab-active">
    <span class="tab-label">Tab 2</span>
  </button>
  <button role="tab" class="tab">
    <span class="tab-label">Tab 3</span>
  </button>
</div>
```

### Tabs with Icons

```html
<div role="tablist" class="tabs">
  <button role="tab" class="tab">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"></path></svg>
    Home
  </button>
  <button role="tab" class="tab tab-active">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"></path></svg>
    About
  </button>
  <button role="tab" class="tab">
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="w-4 h-4 stroke-current"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 8l7.89 5.26a2 2 0 002.22 0L21 8M5 19h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"></path></svg>
    Contact
  </button>
</div>
```

### Tabs with Content (using JavaScript)

```html
<div class="tabs tabs-box">
  <button class="tab tab-active" onclick="switchTab(event, 'content1')">Tab 1</button>
  <button class="tab" onclick="switchTab(event, 'content2')">Tab 2</button>
  <button class="tab" onclick="switchTab(event, 'content3')">Tab 3</button>
</div>
<div id="content1" class="tab-content">Content 1</div>
<div id="content2" class="tab-content hidden">Content 2</div>
<div id="content3" class="tab-content hidden">Content 3</div>
<script>
  function switchTab(event, contentId) {
    // Remove active class from all tabs
    document.querySelectorAll('.tab').forEach(t => t.classList.remove('tab-active'));
    // Add active class to clicked tab
    event.target.classList.add('tab-active');
    // Hide all content
    document.querySelectorAll('.tab-content').forEach(c => c.classList.add('hidden'));
    // Show selected content
    document.getElementById(contentId).classList.remove('hidden');
  }
</script>
```

### Tabs with Radio Inputs (CSS-only)

```html
<div role="tablist" class="tabs tabs-lifted">
  <input type="radio" name="my_tabs" role="tab" class="tab" aria-label="Tab 1" checked />
  <div role="tabpanel" class="tab-content bg-base-100 border-base-300 rounded-box p-6">
    Tab 1 content
  </div>
  <input type="radio" name="my_tabs" role="tab" class="tab" aria-label="Tab 2" />
  <div role="tabpanel" class="tab-content bg-base-100 border-base-300 rounded-box p-6">
    Tab 2 content
  </div>
  <input type="radio" name="my_tabs" role="tab" class="tab" aria-label="Tab 3" />
  <div role="tabpanel" class="tab-content bg-base-100 border-base-300 rounded-box p-6">
    Tab 3 content
  </div>
</div>
```

### Disabled Tab

```html
<div role="tablist" class="tabs">
  <button role="tab" class="tab">Tab 1</button>
  <button role="tab" class="tab tab-active">Tab 2</button>
  <button role="tab" class="tab tab-disabled" disabled>Tab 3 (disabled)</button>
</div>
```

### Bottom Tabs

```html
<div role="tablist" class="tabs tabs-box tabs-bottom">
  <button role="tab" class="tab">Tab 1</button>
  <button role="tab" class="tab tab-active">Tab 2</button>
  <button role="tab" class="tab">Tab 3</button>
</div>
```

### Tabs with Badges

```html
<div role="tablist" class="tabs">
  <button role="tab" class="tab">
    Inbox
    <div class="badge badge-secondary">99+</div>
  </button>
  <button role="tab" class="tab tab-active">
    Sent
  </button>
  <button role="tab" class="tab">
    Drafts
    <div class="badge badge-warning">3</div>
  </button>
</div>
```

### Responsive Tabs

```html
<div role="tablist" class="tabs tabs-lg md:tabs-md">
  <button role="tab" class="tab">Tab 1</button>
  <button role="tab" class="tab tab-active">Tab 2</button>
  <button role="tab" class="tab">Tab 3</button>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of the style/size class names
2. Radio inputs are needed for tab content to work with tab click
3. If tabs gets a background then every tab inside it becomes rounded from both top corners
4. Use `tab-active` to mark the currently active tab
5. Use `tab-disabled` for disabled tabs

## Related Components

- [Menu](./menu.md) - For navigation menus
- [Button](./button.md) - For button styling
