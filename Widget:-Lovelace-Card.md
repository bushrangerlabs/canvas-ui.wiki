# Widget: Lovelace Card

Embed any Home Assistant Lovelace card — built-in or custom (HACS) — directly on the Canvas UI canvas. Drag it anywhere, size it freely, and stack it with other widgets.

**Category:** Display | **Default size:** 300 × 200px

---

## Why Use This Widget?

Home Assistant has a huge ecosystem of Lovelace cards (mushroom, mini-graph, button-card, apexcharts, etc.). Rather than rebuilding them, Canvas UI lets you drop any card directly onto the canvas alongside native Canvas UI widgets — combining the best of both worlds.

---

## Quick Start

1. Add a Lovelace Card widget
2. In **Card Type**, select the card you want (or choose `other` for custom/HACS cards)
3. In **Card Configuration (YAML/JSON)**, paste your card's YAML configuration
4. The card renders immediately on the canvas

### Example: entities card
```yaml
type: entities
entities:
  - entity: light.living_room
  - entity: switch.fan
  - entity: sensor.temperature
title: Living Room
```

### Example: mushroom-entity card (HACS)
```yaml
type: custom:mushroom-entity
entity: light.living_room
name: Living Room Light
icon: mdi:lightbulb
```

---

## Properties Reference

### Card Configuration
| Property | Type | Default | Description |
|---|---|---|---|
| Card Type | select | `entities` | Pre-populated card type — sets a template in the config field |
| Card Configuration (YAML/JSON) | code editor | Example entities card | Full card config. Accepts YAML or JSON. |
| Card-Mod Styling (Optional) | code editor | — | Optional `card-mod` YAML for custom CSS styling of the card |

### Appearance
| Property | Type | Default | Description |
|---|---|---|---|
| Corner Radius | number | 12 | Card corner rounding (px) |
| Background Color | color | HA card bg | Card background (uses HA theme variable by default) |
| Background Opacity | number | 100 | 0–100% transparency |
| Enable Gradient | select | `no` | Add a gradient overlay |
| Gradient Color | color | `#2c2c2c` | Bottom gradient color |
| Gradient Direction | text | `180deg` | CSS gradient direction |
| Background Image URL | text | — | Optional background image behind the card |
| Border Width | number | 0 | |
| Border Style | select | `solid` | |
| Border Color | color | `#444444` | |
| Padding | number | 0 | Inner padding between widget edge and card |
| Box Shadow | text | `none` | CSS box-shadow value |
| Z-Index | number | 1 | Stacking order |

---

## Supported Card Types (Pre-configured templates)

| Type | Description |
|---|---|
| `entities` | Standard entities list card |
| `button` | Single entity button |
| `glance` | Multiple entity states at a glance |
| `picture-entity` | Entity picture with state overlay |
| `thermostat` | Climate control card |
| `sensor` | Sensor graph card |
| `gauge` | HA built-in gauge |
| `light` | Light control |
| `media-control` | Media player controls |
| `weather-forecast` | Weather card |
| `alarm-panel` | Alarm control panel |
| `custom:mushroom-entity` | Mushroom entity card (HACS) |
| `custom:mushroom-light` | Mushroom light card |
| `custom:mushroom-thermostat` | Mushroom thermostat |
| `custom:button-card` | Button Card (HACS) |
| `custom:mini-graph-card` | Mini Graph Card (HACS) |
| `other` | Blank config for any card type |

---

## Custom Card (HACS) Requirements

Custom HACS cards (mushroom, button-card, etc.) must be installed and loaded in Home Assistant. Canvas UI automatically loads card resources from HACS. If a custom card isn't rendering:

1. Verify the card is installed in HACS
2. Verify it's loaded in your Lovelace resources or via HACS frontend resources
3. Hard refresh the browser (Ctrl+Shift+F5)

---

## Card-Mod Styling

> **Requirement:** The [card-mod](https://github.com/thomasloven/lovelace-card-mod) HACS integration must be installed and loaded for styling to work. Without it, the Card-Mod Styling field is silently ignored. Install it via HACS → Frontend → search "card-mod".

Once card-mod is installed, use the **Card-Mod Styling** field to inject custom CSS into the card:

```yaml
style: |
  ha-card {
    background: transparent !important;
    border: none !important;
  }
```

---

## Notes

- The card receives a live `hass` object — entity states update in real-time
- Works in Canvas UI panel mode (standard installation) — limited functionality in standalone/kiosk builds without HA connection
- Layout cards (`vertical-stack`, `horizontal-stack`, `grid`) are supported; their child cards are configured normally within the card YAML

---


## Entity Binding

Widget content and entity configuration live inside `cardConfig` YAML — Canvas UI `entity_id` and `{...}` content bindings do not apply to the card itself. Use **Universal Style Bindings** (below) to drive the card's container appearance from entity state.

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

- Use `mini-graph-card` for beautiful historical charts of any HA sensor — much richer than the native Graph widget for historical data
- Use `custom:button-card` for highly styled, template-powered action buttons
- Set **Background Color** to `transparent` and **Border Width** to `0` to make the Lovelace card blend seamlessly into your Canvas UI theme
- Use **Background Opacity** to create a semi-transparent frosted card effect
