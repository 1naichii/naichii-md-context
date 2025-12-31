# Chat · daisyUI

Chat bubbles are used to show one line of conversation and all its data, including the author image, author name, time, etc.

[Official Documentation](https://daisyui.com/components/chat/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `chat` | component | Chat container |
| `chat-image` | part | Author avatar |
| `chat-header` | part | Chat header with name/time |
| `chat-footer` | part | Chat footer |
| `chat-bubble` | part | Message bubble |
| `chat-start` | placement | Left aligned |
| `chat-end` | placement | Right aligned |
| `chat-bubble-neutral` | color | Neutral colored bubble |
| `chat-bubble-primary` | color | Primary colored bubble |
| `chat-bubble-secondary` | color | Secondary colored bubble |
| `chat-bubble-accent` | color | Accent colored bubble |
| `chat-bubble-info` | color | Info colored bubble |
| `chat-bubble-success` | color | Success colored bubble |
| `chat-bubble-warning` | color | Warning colored bubble |
| `chat-bubble-error` | color | Error colored bubble |

## Basic Syntax

```html
<div class="chat {PLACEMENT}">
  <div class="chat-image"></div>
  <div class="chat-header"></div>
  <div class="chat-bubble {COLOR}">Message text</div>
  <div class="chat-footer"></div>
</div>
```

## Examples

### Basic Chat

```html
<div class="chat chat-start">
  <div class="chat-bubble">Hello!</div>
</div>
<div class="chat chat-end">
  <div class="chat-bubble">Hi there!</div>
</div>
```

### Chat with Avatar

```html
<div class="chat chat-start">
  <div class="chat-image avatar">
    <div class="w-10 rounded-full">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="chat-bubble">What kind of nonsense is this</div>
</div>
```

### Chat with Header and Footer

```html
<div class="chat chat-start">
  <div class="chat-image avatar">
    <div class="w-10 rounded-full">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="chat-header">
    <time class="text-xs opacity-50">12:45</time>
  </div>
  <div class="chat-bubble">What kind of nonsense is this</div>
  <div class="chat-footer opacity-50 text-xs flex gap-1">
    <span>Seen</span>
  </div>
</div>
```

### Chat with Colors

```html
<div class="chat chat-start">
  <div class="chat-bubble chat-bubble-neutral">Neutral message</div>
</div>
<div class="chat chat-start">
  <div class="chat-bubble chat-bubble-primary">Primary message</div>
</div>
<div class="chat chat-start">
  <div class="chat-bubble chat-bubble-secondary">Secondary message</div>
</div>
<div class="chat chat-start">
  <div class="chat-bubble chat-bubble-accent">Accent message</div>
</div>
<div class="chat chat-start">
  <div class="chat-bubble chat-bubble-success">Success message</div>
</div>
<div class="chat chat-start">
  <div class="chat-bubble chat-bubble-warning">Warning message</div>
</div>
<div class="chat chat-start">
  <div class="chat-bubble chat-bubble-error">Error message</div>
</div>
```

### Full Chat Interface

```html
<div class="chat chat-start">
  <div class="chat-image avatar">
    <div class="w-10 rounded-full">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="chat-header">
    <time class="text-xs opacity-50">12:45</time>
  </div>
  <div class="chat-bubble">What kind of nonsense is this</div>
</div>
<div class="chat chat-end">
  <div class="chat-image avatar">
    <div class="w-10 rounded-full">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="chat-header">
    <time class="text-xs opacity-50">12:46</time>
  </div>
  <div class="chat-bubble chat-bubble-primary">It was me who broke the vase.</div>
  <div class="chat-footer opacity-50 text-xs flex gap-1">
    <span>Seen at 12:46</span>
  </div>
</div>
```

### Chat with Typing Indicator

```html
<div class="chat chat-start">
  <div class="chat-image avatar">
    <div class="w-10 rounded-full">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="chat-bubble">
    <span class="loading loading-dots loading-sm"></span>
  </div>
</div>
```

### Grouped Messages

```html
<div class="flex flex-col gap-2">
  <div class="chat chat-start">
    <div class="chat-bubble">Message 1</div>
  </div>
  <div class="chat chat-start">
    <div class="chat-bubble">Message 2</div>
  </div>
  <div class="chat chat-start">
    <div class="chat-bubble">Message 3</div>
  </div>
</div>
```

### Chat with Image Message

```html
<div class="chat chat-start">
  <div class="chat-image avatar">
    <div class="w-10 rounded-full">
      <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
    </div>
  </div>
  <div class="chat-bubble">
    <img src="https://img.daisyui.com/images/stock/photo-1555541345-75d1a2bc596e.webp" class="rounded-lg mb-2" alt="Image" />
    Check out this image!
  </div>
</div>
```

## Rules

1. {PLACEMENT} is required and must be either `chat-start` or `chat-end`
2. {COLOR} is optional and can have one of the color class names
3. To add an avatar, use `<div class="chat-image avatar">` and nest the avatar content inside
4. Use `chat-header` for name and timestamp
5. Use `chat-footer` for read receipts or other metadata

## Related Components

- [Avatar](./avatar.md) - For user avatars
- [Bubble](https://daisyui.com/components/bubble/) - For message bubbles
