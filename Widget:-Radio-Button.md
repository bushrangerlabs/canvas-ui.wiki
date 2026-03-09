# Widget: Radio Button

A group of radio buttons for single-selection from a list of options. Integrates with `input_select` and other HA entities.

**Category:** Control | **Default size:** 200 × 150px

---

## Quick Start

1. Add a Radio Button widget
2. Set **Entity ID** to an `input_select.*` entity
3. The radio buttons automatically populate from the entity's options list
4. The currently-selected option is highlighted — clicking another option calls `input_select.select_option`

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | Entity to control. For `input_select`, options are sent to `select_option`. For others, `set_value` is called. |
| Options | text | `"Option 1,Option 2,Option 3"` | Comma-separated display labels |
| Values | text | `"1,2,3"` | Comma-separated values sent to HA. If left blank, the display labels are used as values. |
| Orientation | select | `vertical` | `vertical` or `horizontal` layout |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Font Family | font | Arial | |
| Font Size | number | 14 | (8–24) |
| Text Color | color | `#ffffff` | Unselected option label color |
| Active Color | color | `#2196f3` | Selected radio button color |
| Background Color | color | transparent | |

---


## Entity Binding

- **Entity ID** — determines the currently selected option by reading the entity's state. Selecting an option writes its value back to the entity.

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

## Notes

- The **Options** field is always the display text; the **Values** field is what gets sent to HA. This lets you show human-readable labels while sending machine-readable values (e.g. show `Living Room` but send `living_room`).
- If you're using `input_select`, you can leave **Options** and **Values** blank — the widget reads the options list from the entity's attributes automatically.
- For a similar click-to-select pattern with full visual customization, use multiple [Button](Widget:-Button) widgets and use flows to handle the selected state.
