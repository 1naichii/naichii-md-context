# Calendar · daisyUI

Calendar includes styles for different calendar libraries. daisyUI provides styling support for popular calendar libraries like Cally, Pikaday, and React Day Picker.

[Official Documentation](https://daisyui.com/components/calendar/)

## Class Names

| Class | Type | Description |
|-------|------|-------------|
| `cally` | component | For Cally web component |
| `pika-single` | component | For the input field that opens Pikaday calendar |
| `react-day-picker` | component | For the DayPicker component |

## Basic Syntax

For Cally:
```html
<calendar-date class="cally">{CONTENT}</calendar-date>
```

For Pikaday:
```html
<input type="text" class="input pika-single">
```

For React Day Picker:
```html
<DayPicker className="react-day-picker">
```

## Examples

### Cally Web Component

```html
<calendar-date class="cally">
  <!-- Cally calendar content -->
</calendar-date>
```

### Pikaday Input

```html
<input type="text" class="input pika-single" placeholder="Select date" />
```

### Pikaday with Button

```html
<div class="join">
  <input type="text" class="input pika-single join-item" placeholder="Select date" />
  <button class="btn btn-primary join-item">Pick</button>
</div>
```

### React Day Picker

```jsx
import DayPicker from 'react-day-picker/dist/DayPicker';

<DayPicker className="react-day-picker" />
```

### React Day Picker with Custom Styling

```jsx
import DayPicker from 'react-day-picker/dist/DayPicker';

<DayPicker
  className="react-day-picker"
  modifiers={{
    birthday: new Date(2024, 12, 25),
  }}
  onDayClick={handleDayClick}
/>
```

## Rules

1. daisyUI supports Cally, Pikaday, and React Day Picker
2. Choose the appropriate class based on your calendar library
3. Each library requires its own installation and setup
4. Follow the official documentation for each library for implementation details

## Library Setup

### Cally
Cally is a web component for calendars. Install and use according to Cally documentation.

### Pikaday
Pikaday is a lightweight date picker. Install via npm:
```bash
npm install pikaday
```

### React Day Picker
React Day Picker is a flexible date picker for React. Install via npm:
```bash
npm install react-day-picker
```

## Related Components

- [Input](./input.md) - For date input fields
- [Button](./button.md) - For triggering date pickers
