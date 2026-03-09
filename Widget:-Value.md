# Widget: Value

Display a numeric entity value or static number with formatted output — decimal places, thousands separator, and optional prefix/suffix.

**Category:** Display | **Default size:** 150 × 60px

---

## Quick Start

1. Add a Value widget
2. Set **Entity ID** to a numeric sensor (e.g. `sensor.power_consumption`)
3. Set **Suffix** to the unit (e.g. `W`, `°C`, `%`)
4. Adjust font size and color for the display prominence you want

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | Numeric entity whose state is displayed. Supports entity binding. |
| Static Value | text | `"0"` | Value to show when no entity is set. Supports entity binding. |
| Prefix | text | — | Text before the number (e.g. `$`, `~`) |
| Suffix | text | — | Text after the number (e.g. `W`, `°C`, `kWh`) |
| Decimal Places | number | 1 | How many decimal places to show (0–10) |
| Thousands Separator | checkbox | true | Format large numbers with commas (e.g. `1,234.5`) |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Font Family | font | Arial | Font for the displayed value |
| Font Size | number | 32 | Size in pixels (8–120) |
| Font Weight | select | `bold` | `normal`, `bold`, `300`, `500` |
| Text Align | select | `center` | `left`, `center`, `right` |
| Text Color | color | `#ffffff` | Number text color |
| Background Color | color | transparent | Widget background |

---


## Entity Binding

- **Entity ID** — the primary numeric value comes from this entity's state
- **Static Value** — can hold a binding expression for advanced formatting. Example: `{sensor.temperature.state;round(1)}`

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

## Difference from Text Widget

| | Text Widget | Value Widget |
|---|---|---|
| Entity state display | Yes | Yes |
| Decimal formatting | No | Yes |
| Thousands separator | No | Yes |
| Prefix / Suffix | Yes | Yes |
| Default large font | No | Yes (`32px bold`) |
| Best for | Labels, status strings | Numbers, sensors, counters |
