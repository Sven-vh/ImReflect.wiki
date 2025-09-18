# ImReflect - Type Settings Reference

## Supported Types Overview

| Type Category     | Supported Types                                     | Available Widgets                 | Default Widget |
| ----------------- | --------------------------------------------------- | --------------------------------- | -------------- |
| **Numeric Types** | All integral & floating point types (except `bool`) | Input, Slider, Drag               | Input          |
| **Boolean Type**  | `bool`                                              | Checkbox, Radio, Dropdown, Button | Checkbox       |
| **Enum Types**    | Any C++ enum                                        | Dropdown, Radio, Slider, Drag     | Dropdown       |

---

## Numeric Types

**Supported Types**: `int8_t`, `int16_t`, `int32_t`, `int64_t`, `uint8_t`, `uint16_t`, `uint32_t`, `uint64_t`, `float`, `double`, `int`, `long`, `short`, `char`, and any typedefs thereof.

### Widget Types

| Function      | Description                              | Available Options                      |
| ------------- | ---------------------------------------- | -------------------------------------- |
| `as_input()`  | Input field with step controls (default) | 
| `as_slider()` | Visual slider with range display         |
| `as_drag()`   | Drag control with speed multiplier       |

### Range & Validation

| Function                    | Description                                |
| --------------------------- | ------------------------------------------ |
| `min(T value)`              | Set minimum allowed value                  |
| `max(T value)`              | Set maximum allowed value                  |
| `clamp(bool enable = true)` | Enable automatic value clamping            |
| `step(T value)`             | Set step amount for input widgets          |
| `step_fast(T value)`        | Set fast step amount (Ctrl+click)          |
| `speed(float value)`        | Set drag speed multiplier for drag widgets |

### Format & Display

| Function                           | Description                       | Example          |
| ---------------------------------- | --------------------------------- | ---------------- |
| `format(string)`                   | Custom printf-style format string | `format("%.2f")` |
| `prefix(string)`                   | Text displayed before value       | `prefix("$")`    |
| `suffix(string)`                   | Text displayed after value        | `suffix(" kg")`  |
| `as_decimal()`                     | Format as decimal (`%d`)          | `123`            |
| `as_unsigned()`                    | Format as unsigned (`%u`)         | `123u`           |
| `as_hex(bool uppercase = false)`   | Format as hexadecimal             | `0x7b` or `0X7B` |
| `as_octal()`                       | Format as octal (`%o`)            | `173`            |
| `as_float(int precision = 3)`      | Float with precision              | `123.456`        |
| `as_scientific(int precision = 2)` | Scientific notation               | `1.23e+02`       |
| `as_percentage(int precision = 1)` | Percentage format                 | `12.3%`          |
| `width(int w)`                     | Set field width                   | `width(8)`       |
| `zero_pad(int width)`              | Zero-padded format                | `00123`          |

### Slider-Specific Flags

| Function               | Description                          |
| ---------------------- | ------------------------------------ |
| `logarithmic()`        | Enable logarithmic scaling           |
| `no_round_to_format()` | Disable automatic rounding to format |
| `no_input()`           | Disable text input on slider         |
| `wrap_around()`        | Enable value wrapping at boundaries  |
| `clamp_on_input()`     | Clamp values during text input       |
| `always_clamp()`       | Always enforce clamping              |

### Input-Specific Flags

| Function               | Description                          |
| ---------------------- | ------------------------------------ |
| `chars_decimal()`      | Allow only decimal characters        |
| `chars_hexadecimal()`  | Allow hexadecimal characters         |
| `chars_scientific()`   | Allow scientific notation characters |
| `read_only()`          | Make field read-only                 |
| `auto_select_all()`    | Auto-select all text on focus        |
| `enter_returns_true()` | Return true when Enter is pressed    |

---

## Boolean Type

**Supported Type**: `bool`

### Widget Types

| Function        | Description                  |
| --------------- | ---------------------------- |
| `as_checkbox()` | Standard checkbox (default)  |
| `as_radio()`    | True/False radio button pair |
| `as_dropdown()` | Dropdown selection           |
| `as_button()`   | Toggle button                |

### Text Customization

| Function             | Description                    | Default |
| -------------------- | ------------------------------ | ------- |
| `true_text(string)`  | Text displayed for true state  | "True"  |
| `false_text(string)` | Text displayed for false state | "False" |

---

## Enum Types

**Supported Types**: Any C++ enum (uses [`magic_enum`](https://github.com/Neargye/magic_enum) for automatic reflection)

### Widget Types

| Function        | Description                               |
| --------------- | ----------------------------------------- |
| `as_dropdown()` | Combo box with enum value names (default) |
| `as_radio()`    | Radio buttons for each enum value         |
| `as_slider()`   | Integer slider displaying enum names      |
| `as_drag()`     | Drag control displaying enum names        |

### Settings

| Function             | Description                 | Default |
| -------------------- | --------------------------- | ------- |
| `speed(float value)` | Drag speed for drag widgets | `0.01f` |

> **Note**: Enum names are automatically extracted and displayed. Radio buttons are evenly distributed with horizontal scrolling support when needed.

---

## Response Handling

All widget types provide the following response functions for interaction tracking:

| Function                       | Description                                                  |
| ------------------------------ | ------------------------------------------------------------ |
| `changed()`                    | Returns true if the value was modified this frame            |
| `hovered()`                    | Returns true if the widget is currently hovered              |
| `active()`                     | Returns true if the widget is currently active               |
| `activated()`                  | Returns true if the widget was just activated                |
| `deactivated()`                | Returns true if the widget was just deactivated              |
| `focused()`                    | Returns true if the widget currently has keyboard focus      |
| `clicked(mouse_button)`        | Returns true if the widget was clicked with specified button |
| `double_clicked(mouse_button)` | Returns true if the widget was double-clicked                |

---

*This documentation covers ImReflect library type support. For implementation details and advanced usage, see the main project documentation.*