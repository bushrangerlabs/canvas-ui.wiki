# Widget: Gauge

A circular gauge for displaying numeric sensor values with configurable color zones, needle styles, and gauge types.

**Category:** Display | **Default size:** 200 × 200px

---

## Quick Start

1. Add a Gauge widget
2. Set **Entity ID** to a numeric sensor (e.g. `sensor.cpu_usage`)
3. Set **Min** and **Max** to match the sensor's range (e.g. 0–100 for a percentage)
4. Set **Unit** to the unit string (e.g. `%`, `°C`, `W`)

---

## Gauge Types

| Type | Description |
|---|---|
| `radial` | Full-circle gauge (270° sweep, most common) |
| `grafana` | Grafana-style semicircle gauge |
| `semicircle` | Classic half-circle speedometer style |

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | Numeric entity to display |
| Minimum Value | number | 0 | Gauge scale minimum |
| Maximum Value | number | 100 | Gauge scale maximum |
| Unit | text | — | Unit displayed below the value |
| Gauge Type | select | `radial` | See Gauge Types above |

### Needle
| Property | Type | Default | Description |
|---|---|---|---|
| Needle Only Mode | checkbox | false | Render only the needle — useful for overlaying on a custom background |
| Needle Type | select | `needle` | `needle`, `arrow`, or `blob` |
| Needle Color | color | `#ffffff` | |
| Needle Length | slider | 0.7 | Fraction of radius (0.3–1.0) |
| Needle Width | number | 15 | Width in pixels (5–30) |
| Elastic Animation | checkbox | true | Needle bounces slightly when it reaches the target value |

### Zones / Arc
| Property | Type | Default | Description |
|---|---|---|---|
| Show Arc/Zones | checkbox | true | Show the colored arc behind the needle |
| Arc Width | slider | 0.2 | Arc thickness as fraction of radius (0.05–0.5) |
| Zone 1 Color | color | `#5BE12C` (green) | Color of the first (lowest) zone |
| Zone 1 Limit (%) | number | 33 | Upper boundary of zone 1 as % of range |
| Zone 2 Color | color | `#F5CD19` (yellow) | Color of the middle zone |
| Zone 2 Limit (%) | number | 66 | Upper boundary of zone 2 as % of range |
| Zone 3 Color | color | `#EA4228` (red) | Color of the upper zone |

### Labels
| Property | Type | Default | Description |
|---|---|---|---|
| Show Value Label | checkbox | true | Show the current value number in the center |
| Show Tick Labels | checkbox | true | Show min/max numbers at the arc ends |
| Text Color | color | `#ffffff` | Color for all text labels |
| Value Font Size | number | 24 | Size of the central value text (12–48) |

---


## Entity Binding

- **Entity ID** — drives the gauge needle from the entity's numeric state. The entity should return a number in the configured min–max range.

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

- For CPU/memory/temperature, set zones: 0–60% green, 60–80% yellow, 80–100% red
- Enable **Needle Only Mode** and place the gauge over a custom background image for embedded-instrument looks
- Multiple gauges of **semicircle** type arranged side by side create a car dashboard row effect
- The **Elastic Animation** gives a satisfying physical feel — disable it for realtime performance monitoring if you need instant needle response
