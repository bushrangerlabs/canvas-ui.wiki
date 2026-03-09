# Widget: Text

Display static text or live entity state values with full font customization.

**Category:** Basic | **Default size:** 200 × 50px

---

## Quick Start

1. Add a Text widget
2. To show a live entity: set **Entity ID** to any entity — the widget displays its state automatically
3. To show static text: leave Entity ID blank and type in **Static Text**
4. Adjust font, size, and color in the Inspector

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | When set, the widget displays this entity's state. Supports entity binding. |
| Static Text | text | `"Text"` | Text to display when no Entity ID is set. Supports entity binding (`{entity.state}`). |
| Prefix | text | — | Text prepended to the value (e.g. `Temperature: `) |
| Unit Suffix | text | — | Text appended to the value (e.g. `°C`, `%`, `kWh`) |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Text Color | color | `#ffffff` | Text color |
| Font Family | font | Arial | Font |
| Font Size | number | 16 | Size in pixels (8–72) |
| Font Weight | select | `normal` | `normal`, `bold`, `300`, `500` |
| Text Align | select | `left` | `left`, `center`, `right` |
| Vertical Align | select | `center` | Top, Center, or Bottom within the widget bounds |

---


## Entity Binding

- **Static Text** — full binding expression support including pipelines, multi-variable expressions and mixed text. Example: `Temp: {sensor.temperature;round(1)}°C`
- **Entity ID** — when set, the widget sources its display value from this entity's state (the text template can reference it via `{entity.state}`)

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

- When **Entity ID** is set, it takes priority over **Static Text**
- The **Prefix** and **Unit Suffix** fields are appended around the entity state value — useful for temperature, humidity, and energy sensors
- For numeric formatting (decimal places, thousands separator), use the **Value** widget instead
