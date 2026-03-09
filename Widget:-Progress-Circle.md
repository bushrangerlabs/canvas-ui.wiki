# Widget: Progress Circle

A circular progress indicator with segmented and counter-clockwise modes, and the same color range system as the Progress Bar.

**Category:** Display | **Default size:** 150 × 150px

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | Numeric entity source |
| Value | number | 50 | Static value. Supports entity binding. |
| Min Value | number | 0 | |
| Max Value | number | 100 | |
| Show Value | checkbox | true | Display the number in the center |
| Unit | text | `%` | |
| Counter-Clockwise | checkbox | false | Fill direction |

### Segmented Mode
| Property | Type | Default | Description |
|---|---|---|---|
| Segmented Mode | checkbox | false | Split the ring into discrete segments |
| Segment Count | number | 36 | Number of segments (12–72) |
| Segment Gap | number | 2 | Gap between segments in degrees |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Stroke Width | number | 8 | Ring thickness (1–50) |
| Progress Color | color | `#2196f3` | Filled arc color |
| Trail Color | color | `#d6d6d6` | Unfilled arc color |
| Text Color | color | `#000000` | Center value color |
| Text Size | number | 16 | Center value font size |
| Background Color | color | transparent | |

### Color Ranges
Same 4-range system as the [Progress Bar](Widget:-Progress-Bar) — enable **Use Color Ranges** to auto-change color based on value.

---


## Entity Binding

- **Entity ID** — drives the circle fill from a live entity state
- **Value** — can hold a binding expression for computed progress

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

- A large `strokeWidth` (30+) creates a solid filled disc effect instead of a thin ring
- **Segmented Mode** with 12 segments and a 3° gap looks like a clock face — useful for hour progress circles
- Pair with a **Value** or **Text** widget overlaid on top for a custom center label with different styling
