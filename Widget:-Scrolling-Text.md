# Widget: Scrolling Text

A right-to-left scrolling ticker that can display static text or a live entity state.

**Category:** Display | **Default size:** 400 × 60px

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Text | text | `"Scrolling text goes here..."` | The text to scroll. Supports entity binding. |
| Entity ID | entity | — | If set, scrolls the entity's state value |
| Scroll Speed | number | 50 | Pixels per second (10–200). Higher = faster. |
| Pause on Hover | checkbox | true | Pause scrolling when the mouse is over the widget |
| Separator | text | `"  •  "` | Text inserted between repetitions of the message |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Text Color | color | `#ffffff` | |
| Background Color | color | `#2196f3` | |
| Font Size | number | 18 | (10–72) |
| Font Family | font | Arial | |
| Font Weight | select | `normal` | `normal`, `bold`, `300`, `500` |

---


## Entity Binding

- **Text** — full binding expression support. Example: `{sensor.news_ticker}` or `{sensor.temperature;round(1)}°C outside`
- **Entity ID** — when set, the widget automatically scrolls the entity's current state as ticker text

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

- Use as a news ticker, status banner, or notification strip at the top/bottom of a kiosk
- Bind the **Text** field to an `input_text` entity that an HA automation updates with alert messages
- Set **Scroll Speed** to 0 to static-display text without scrolling (use the Text widget instead in that case)
- The separator character is shown between the end of the message and the next repeat
