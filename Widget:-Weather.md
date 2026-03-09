# Widget: Weather

Display current weather conditions and a multi-day forecast from a Home Assistant `weather.*` entity.

**Category:** Display | **Default size:** 300 × 200px

---

## Quick Start

1. Add a Weather widget
2. Set **Weather Entity** to your `weather.*` entity (e.g. `weather.home`, `weather.openweathermap`)
3. The widget shows current conditions and a 5-day forecast by default

---

## Display Modes

| Setting | Description |
|---|---|
| **Normal** (default) | Current conditions with condition icon, temperature, humidity, wind, and forecast |
| **Compact Mode** on | Small layout: condition icon + temperature only, minimal space |
| **Show Forecast** off | Current conditions only, no forecast rows |

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Weather Entity | entity | — | A `weather.*` entity (required) |
| Compact Mode | checkbox | false | Minimized display |
| Show Forecast | checkbox | true | Show daily forecast rows |
| Forecast Days | number | 5 | Number of forecast days to show (3–7) |
| Show Humidity | checkbox | true | |
| Show Wind | checkbox | true | |
| Show Pressure | checkbox | false | |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Temperature Color | color | `#ffffff` | Temperature value color |
| Text Color | color | `#cccccc` | Condition text and details color |

---

## Weather Icons

The widget uses emoji for weather condition icons (☀️ ⛅ 🌧️ ❄️ ⛈️ etc.) — no icon library dependency required. This ensures weather icons always display correctly regardless of what icon packs are loaded.

---

## Data Source

Canvas UI reads the following from the `weather.*` entity:
- **State**: condition string (e.g. `sunny`, `cloudy`, `rainy`)
- **Attributes**: `temperature`, `humidity`, `wind_speed`, `pressure`, `forecast`

The `forecast` attribute provides the daily forecast array. If your weather integration doesn't populate `forecast` attributes, the forecast section will be empty.

---

## Compatible Weather Integrations

- **Met.no** (built-in HA, Northern Europe)
- **OpenWeatherMap** (HACS)
- **AccuWeather** (built-in HA)
- **Meteorologisk institutt** (met.no alternative)
- **Pirateweather** (HACS, global)
- Any integration that exposes a standard `weather.*` entity with forecast attributes

---


## Entity Binding

- **Entity ID** — must reference a `weather.*` entity. The widget reads current conditions and forecast data from its attributes.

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

- For a minimal kiosk header, use **Compact Mode** in a small widget size (200×80)
- For a detailed weather panel, combine a large normal-mode Weather widget with a Graph widget showing `sensor.temperature` history
