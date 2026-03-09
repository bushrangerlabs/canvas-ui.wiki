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

## Tips

- Use as a news ticker, status banner, or notification strip at the top/bottom of a kiosk
- Bind the **Text** field to an `input_text` entity that an HA automation updates with alert messages
- Set **Scroll Speed** to 0 to static-display text without scrolling (use the Text widget instead in that case)
- The separator character is shown between the end of the message and the next repeat
