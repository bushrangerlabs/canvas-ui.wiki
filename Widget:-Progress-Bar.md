# Widget: Progress Bar

A linear progress indicator with multiple display modes and color range support.

**Category:** Display | **Default size:** 300 × 40px

---

## Quick Start

1. Add a Progress Bar widget
2. Set **Entity ID** to a numeric sensor, OR set **Value** to a static number
3. Set **Min** and **Max** to match your range

---

## Display Modes

| Mode | Description |
|---|---|
| `standard` | Solid filled bar |
| `segmented` | Bar split into discrete segments with configurable gaps |
| `graduated` | WiFi-style graduated bars (taller toward the high end) |
| `striped` | Animated diagonal stripe pattern |

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | Numeric entity source |
| Value | number | 50 | Static value (used when no entity set). Supports entity binding. |
| Min Value | number | 0 | Scale minimum |
| Max Value | number | 100 | Scale maximum |
| Show Value | checkbox | true | Display the numeric value as text on the bar |
| Unit | text | `%` | Unit displayed after the value |
| Orientation | select | `horizontal` | `horizontal` or `vertical` |
| Display Mode | select | `standard` | See Display Modes above |

### Segmented Mode
| Property | Type | Default | Description |
|---|---|---|---|
| Segment Count | number | 10 | Number of segments (2–50) |
| Segment Gap | number | 4 | Gap between segments in pixels |
| Empty Segments | select | `outline` | How unfilled segments look: `outline`, `dimmed`, or `invisible` |

### Graduated Mode
| Property | Type | Default | Description |
|---|---|---|---|
| Reverse Graduated | checkbox | false | Taller bars at the low end instead of high end |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Bar Color | color | `#2196f3` | Fill color |
| Background Color | color | `#424242` | Unfilled track color |
| Text Color | color | `#ffffff` | Value label color |
| Border Radius | number | 0 | Rounded ends (pixels) |

### Color Ranges
Enable **Use Color Ranges** to automatically change the bar color based on the current value:

| Property | Default |
|---|---|
| Range 1: 0–25 | Red `#f44336` |
| Range 2: 26–50 | Green `#4caf50` |
| Range 3: 51–75 | Blue `#2196f3` |
| Range 4: 76–100 | Yellow `#ffeb3b` |

You can customize all four range boundaries and colors.

---

## Tips

- **Segmented** mode works well for battery level, signal strength, and step-based progress
- **Graduated** mode resembles WiFi/audio level indicators
- **Color Ranges** in reverse (red at top, green at bottom) works great for tank levels, remaining capacity, etc.
- For vertical orientation, the bar fills from bottom to top by default
