# Table · daisyUI

Table can be used to show a list of data in a table format.

[Official Documentation](https://daisyui.com/components/table/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `table` | component | Table element |
| `table-zebra` | modifier | Alternating row colors |
| `table-pin-rows` | modifier | Pin rows during scroll |
| `table-pin-cols` | modifier | Pin columns during scroll |
| `table-xs` | size | Extra small table |
| `table-sm` | size | Small table |
| `table-md` | size | Medium table |
| `table-lg` | size | Large table |
| `table-xl` | size | Extra large table |

## Basic Syntax

```html
<div class="overflow-x-auto">
  <table class="table {MODIFIER}">
    <thead>
      <tr>
        <th></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th></th>
      </tr>
    </tbody>
  </table>
</div>
```

## Examples

### Basic Table

```html
<div class="overflow-x-auto">
  <table class="table">
    <thead>
      <tr>
        <th>Name</th>
        <th>Job</th>
        <th>Favorite Color</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Cy Ganderton</td>
        <td>Quality Control Specialist</td>
        <td>Blue</td>
      </tr>
      <tr>
        <td>Hart Hagerty</td>
        <td>Drywaller</td>
        <td>Purple</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Zebra Table

```html
<div class="overflow-x-auto">
  <table class="table table-zebra">
    <thead>
      <tr>
        <th>Name</th>
        <th>Job</th>
        <th>Favorite Color</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Cy Ganderton</td>
        <td>Quality Control Specialist</td>
        <td>Blue</td>
      </tr>
      <tr>
        <td>Hart Hagerty</td>
        <td>Drywaller</td>
        <td>Purple</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Table with Row Actions

```html
<div class="overflow-x-auto">
  <table class="table">
    <thead>
      <tr>
        <th>Name</th>
        <th>Email</th>
        <th>Action</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>John Doe</td>
        <td>john@example.com</td>
        <td>
          <button class="btn btn-sm btn-primary">Edit</button>
          <button class="btn btn-sm btn-error">Delete</button>
        </td>
      </tr>
    </tbody>
  </table>
</div>
```

### Table with Sizes

```html
<div class="overflow-x-auto">
  <table class="table table-xs">
    <thead>
      <tr>
        <th>Name</th>
        <th>Job</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Cy Ganderton</td>
        <td>Quality Control Specialist</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Table with Pin Rows

```html
<div class="overflow-x-auto h-96">
  <table class="table table-pin-rows">
    <thead>
      <tr>
        <th>Name</th>
        <th>Job</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Cy Ganderton</td>
        <td>Quality Control Specialist</td>
      </tr>
      <tr>
        <td>Hart Hagerty</td>
        <td>Drywaller</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Table with Pin Columns

```html
<div class="overflow-x-auto">
  <table class="table table-pin-cols">
    <thead>
      <tr>
        <th class="z-10">#</th>
        <th>Name</th>
        <th>Job</th>
        <th>Favorite Color</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="z-10">1</td>
        <td>Cy Ganderton</td>
        <td>Quality Control Specialist</td>
        <td>Blue</td>
      </tr>
      <tr>
        <td class="z-10">2</td>
        <td>Hart Hagerty</td>
        <td>Drywaller</td>
        <td>Purple</td>
      </tr>
    </tbody>
  </table>
</div>
```

### Table with Badges

```html
<div class="overflow-x-auto">
  <table class="table">
    <thead>
      <tr>
        <th>Name</th>
        <th>Job</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Cy Ganderton</td>
        <td>Quality Control Specialist</td>
        <td><div class="badge badge-success">Active</div></td>
      </tr>
      <tr>
        <td>Hart Hagerty</td>
        <td>Drywaller</td>
        <td><div class="badge badge-warning">Pending</div></td>
      </tr>
    </tbody>
  </table>
</div>
```

### Table with Avatar

```html
<div class="overflow-x-auto">
  <table class="table">
    <thead>
      <tr>
        <th>User</th>
        <th>Email</th>
        <th>Role</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>
          <div class="flex items-center gap-3">
            <div class="avatar">
              <div class="mask mask-squircle w-12 h-12">
                <img src="https://img.daisyui.com/images/stock/photo-1534528741775-53994a69daeb.webp" alt="Avatar" />
              </div>
            </div>
            <div>
              <div class="font-bold">Hart Hagerty</div>
              <div class="text-sm opacity-50">United States</div>
            </div>
          </div>
        </td>
        <td>hart@example.com</td>
        <td>Admin</td>
      </tr>
    </tbody>
  </table>
</div>
```

## Rules

1. {MODIFIER} is optional and can have one of each modifier/size class names
2. The `overflow-x-auto` class is added to the wrapper div to make the table horizontally scrollable on smaller screens
3. Use `table-pin-rows` to keep header rows visible during vertical scroll
4. Use `table-pin-cols` to keep first column visible during horizontal scroll
5. Use `table-zebra` for alternating row colors

## Related Components

- [Badge](./badge.md) - For table status badges
- [Avatar](./avatar.md) - For user avatars in tables
- [Button](./button.md) - For table action buttons
