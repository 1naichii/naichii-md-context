# Modal · daisyUI

Modal is used to show a dialog or a box when you click a button.

[Official Documentation](https://daisyui.com/components/modal/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `modal` | component | Modal container |
| `modal-box` | part | Modal content box |
| `modal-action` | part | Modal action buttons area |
| `modal-backdrop` | part | Modal backdrop/overlay |
| `modal-toggle` | part | Hidden checkbox to toggle modal |
| `modal-open` | modifier | Forces modal to be open |
| `modal-top` | placement | Top position |
| `modal-middle` | placement | Middle position (default) |
| `modal-bottom` | placement | Bottom position |
| `modal-start` | placement | Left position |
| `modal-end` | placement | Right position |

## Basic Syntax

### Using HTML dialog element (recommended)

```html
<button onclick="my_modal.showModal()">Open modal</button>
<dialog id="my_modal" class="modal">
  <div class="modal-box">{CONTENT}</div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

### Using checkbox (legacy)

```html
<label for="my-modal" class="btn">Open modal</label>
<input type="checkbox" id="my-modal" class="modal-toggle" />
<div class="modal">
  <div class="modal-box">{CONTENT}</div>
  <label class="modal-backdrop" for="my-modal">Close</label>
</div>
```

## Examples

### Basic Modal

```html
<button class="btn" onclick="my_modal_1.showModal()">Open Modal</button>
<dialog id="my_modal_1" class="modal">
  <div class="modal-box">
    <h3 class="font-bold text-lg">Hello!</h3>
    <p class="py-4">Press ESC key or click outside to close</p>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

### Modal with Actions

```html
<button class="btn" onclick="my_modal_2.showModal()">Open Modal</button>
<dialog id="my_modal_2" class="modal">
  <div class="modal-box">
    <h3 class="font-bold text-lg">Confirm Action</h3>
    <p class="py-4">Are you sure you want to proceed?</p>
    <div class="modal-action">
      <form method="dialog">
        <button class="btn">Cancel</button>
      </form>
      <form method="dialog">
        <button class="btn btn-primary">Confirm</button>
      </form>
    </div>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

### Modal with Form

```html
<button class="btn" onclick="my_modal_3.showModal()">Open Modal</button>
<dialog id="my_modal_3" class="modal">
  <div class="modal-box">
    <form method="dialog">
      <h3 class="font-bold text-lg">Contact Us</h3>
      <div class="py-4">
        <div class="form-control">
          <label class="label"><span class="label-text">Name</span></label>
          <input type="text" class="input input-bordered" />
        </div>
        <div class="form-control mt-4">
          <label class="label"><span class="label-text">Email</span></label>
          <input type="email" class="input input-bordered" />
        </div>
        <div class="form-control mt-4">
          <label class="label"><span class="label-text">Message</span></label>
          <textarea class="textarea textarea-bordered"></textarea>
        </div>
      </div>
      <div class="modal-action">
        <button class="btn btn-ghost">Cancel</button>
        <button class="btn btn-primary">Send</button>
      </div>
    </form>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

### Modal with Different Positions

```html
<!-- Top Modal -->
<button class="btn" onclick="my_modal_4.showModal()">Top Modal</button>
<dialog id="my_modal_4" class="modal modal-top">
  <div class="modal-box">
    <h3 class="font-bold text-lg">Top Modal</h3>
    <p class="py-4">This modal is positioned at the top</p>
    <div class="modal-action">
      <form method="dialog">
        <button class="btn">Close</button>
      </form>
    </div>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>

<!-- Bottom Modal -->
<button class="btn" onclick="my_modal_5.showModal()">Bottom Modal</button>
<dialog id="my_modal_5" class="modal modal-bottom">
  <div class="modal-box">
    <h3 class="font-bold text-lg">Bottom Modal</h3>
    <p class="py-4">This modal is positioned at the bottom</p>
    <div class="modal-action">
      <form method="dialog">
        <button class="btn">Close</button>
      </form>
    </div>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

### Modal with Close Button

```html
<button class="btn" onclick="my_modal_6.showModal()">Open Modal</button>
<dialog id="my_modal_6" class="modal">
  <div class="modal-box">
    <form method="dialog">
      <button class="btn btn-sm btn-circle btn-ghost absolute right-2 top-2">✕</button>
    </form>
    <h3 class="font-bold text-lg">Modal with close button</h3>
    <p class="py-4">Click the X button to close</p>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

### Responsive Modal

```html
<button class="btn" onclick="my_modal_7.showModal()">Open Modal</button>
<dialog id="my_modal_7" class="modal">
  <div class="modal-box w-11/12 max-w-5xl">
    <h3 class="font-bold text-lg">Responsive Modal</h3>
    <p class="py-4">This modal is responsive and adjusts to different screen sizes</p>
    <div class="modal-action">
      <form method="dialog">
        <button class="btn">Close</button>
      </form>
    </div>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

### Modal with Alert

```html
<button class="btn" onclick="my_modal_8.showModal()">Open Alert</button>
<dialog id="my_modal_8" class="modal">
  <div class="modal-box">
    <div role="alert" class="alert alert-warning">
      <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" class="stroke-current shrink-0 w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"></path></svg>
      <span>Warning: This action cannot be undone!</span>
    </div>
    <div class="modal-action">
      <form method="dialog">
        <button class="btn btn-ghost">Cancel</button>
        <button class="btn btn-warning">Proceed</button>
      </form>
    </div>
  </div>
  <form method="dialog" class="modal-backdrop">
    <button>close</button>
  </form>
</dialog>
```

## Rules

1. {MODIFIER} is optional and can have one of the modifier/placement class names
2. Add `tabindex="0"` to make modal focusable
3. Use unique IDs for each modal
4. For HTML dialog element modals, add `<form method="dialog">` for closing the modal with submit
5. Use `w-*` and `max-w-*` utilities to control modal width

## Related Components

- [Alert](./alert.md) - For alerts and messages
- [Dropdown](./dropdown.md) - For dropdown menus
- [Drawer](./drawer.md) - For side panels
