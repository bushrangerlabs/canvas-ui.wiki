# Widget: Graph

Plot live sensor values as a line, bar, or area chart. Values are accumulated as they arrive from the WebSocket connection — the graph builds up a history from the moment the canvas loads.

**Category:** Display | **Default size:** 400 × 250px

---

## Quick Start

1. Add a Graph widget
2. Set **Entity ID** to a numeric sensor
3. Choose **Chart Type**: `line`, `bar`, or `area`
4. Leave **Data Points** at 50 — the graph collects the last 50 state changes

> **Note:** The graph shows data from the current browser session, not historical HA data. It starts empty and fills as entity updates come in. For historical charts, use the HA `mini-graph-card` via the [Lovelace Card widget](Widget:-Lovelace-Card).

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | Numeric sensor to plot (required) |
| Chart Type | select | `line` | `line`, `bar`, or `area` |
| Data Points | number | 50 | Maximum number of data points to store (10–500) |
| Smooth Lines | checkbox | true | Smooth curves between data points (line/area only) |

### Display
| Property | Type | Default | Description |
|---|---|---|---|
| Show Legend | checkbox | true | Show entity name legend |
| Show Tooltip | checkbox | true | Show value on mouse hover |
| Show Grid | checkbox | true | Background grid lines |
| Show Axis Labels | checkbox | true | X/Y axis labels |
| Animation Duration (ms) | number | 300 | Transition animation speed |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Line/Bar Color | color | `#2196f3` | Primary data color |
| Fill Color | color | `rgba(33,150,243,0.2)` | Area fill color (area mode only) |
| Background Color | color | `#ffffff` | Chart background |
| Grid Color | color | `rgba(0,0,0,0.1)` | Grid line color |
| Text Color | color | `#000000` | Label text color |
| Border Radius | number | 4 | Widget corner radius |

---


## Entity Binding

- **Entity ID** — must reference a numeric sensor entity with recorded history. The widget fetches the entity's historical states from HA.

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

- For a dark-themed dashboard, set **Background Color** to `transparent` or a dark grey, and **Grid Color** / **Text Color** to light values
- A dark background with `#2196f3` line and `rgba(33,150,243,0.3)` fill in **area** mode looks great for power/energy monitoring
- Set **Data Points** high (200–500) for sensors that update frequently and you want to see longer trends
- For historical HA data, embed a `mini-graph-card` Lovelace card using the [Lovelace Card](Widget:-Lovelace-Card) widget
