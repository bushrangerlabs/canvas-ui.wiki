# Widget: Keyboard

An on-screen keyboard for touch input on kiosk and tablet dashboards. Syncs input with focused text fields.

**Category:** Control | **Default size:** 800 × 300px

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Layout | select | `default` | `default` (QWERTY), `numeric` (number pad), `compact` (reduced key set) |
| Target Entity | entity | — | Optional: `input_text` entity that receives keyboard input |
| Show Display | checkbox | true | Show a text display bar above the keyboard |
| Draggable in View Mode | checkbox | true | Allow users to drag the keyboard to reposition it |
| Auto Show on Input Focus | checkbox | false | Automatically show/hide the keyboard when a text input is focused |
| Floating Mode | checkbox | false | Keyboard floats above other widgets (high z-index) |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Background Color | color | `#1e1e1e` | Keyboard background |
| Button Color | color | `#3b3b3b` | Individual key background |
| Button Text Color | color | `#ffffff` | Key label color |
| Button Hover Color | color | `#5a5a5a` | Key color on hover/press |
| Display Background Color | color | `#2a2a2a` | Text display bar background |
| Display Text Color | color | `#ffffff` | Text display bar text color |

---

## Keyboard Layouts

| Layout | Description |
|---|---|
| `default` | Full QWERTY with Shift, Backspace, Enter, Space |
| `numeric` | Number pad (0–9, decimal, backspace, enter) |
| `compact` | Reduced QWERTY with fewer special keys — better for small screens |

All layouts support **Shift** for uppercase and special characters.

---

## How It Works

The keyboard widget syncs with the currently focused `<input>` or `<textarea>` element on the page. When you tap a key:
1. The keypress is applied to the focused element
2. The display bar (if enabled) shows the accumulated text
3. When a **Target Entity** is set, pressing Enter sends the value to that entity

### Auto Show mode

With **Auto Show on Input Focus** enabled, the keyboard is hidden by default and appears automatically when the user taps any input field (including [Input Text](Widget:-Input-Text) widgets). It hides again when the field loses focus.

---


## Entity Binding

- **Target Entity** — determines which `input_text.*` entity receives keyboard input. The keyboard widget types into this entity's state.

### Universal Style Bindings

All properties in the **Style** tab accept `{...}` binding expressions. These resolve live from entity state on every widget:

| Property | Example |
|---|---|
| `backgroundColor` | `{input_text.accent_color}` |
| `backgroundImage` | `{input_text.wallpaper_url}` |
| `borderColor` | `{input_text.border_color}` |
| `borderStyle` | `{input_select.border_type}` |
| `backgroundSize` | `{input_select.bg_size}` |
| `backgroundPosition` | `{input_text.bg_position}` |
| `backgroundRepeat` | `{input_select.bg_repeat}` |

See [Entity Binding](Entity-Binding) for full binding syntax reference.

---

## Tips

- Size the keyboard to fill the bottom of the screen for a phone-style kiosk input experience
- Use **Numeric** layout + [Input Text](Widget:-Input-Text) for PIN entry on security panels
- **Floating Mode** + **Auto Show** creates a behavior similar to a software keyboard on a tablet
- Place the keyboard on a dedicated "input overlay" layer — use z-index and visibility flows to show/hide it as needed
