# Widget: Icon

Display icons with dynamic colors, outline modes, glow effects, rotation animation, and entity-driven fill animation. Supports 17,000+ icons from MDI, Font Awesome, React Icons, and more.

**Category:** Display | **Default size:** 80 × 80px

---

## Quick Start

1. Add an Icon widget
2. Click the **Icon** field in the Inspector to open the icon picker
3. Search for an icon (e.g. `lightbulb`, `thermometer`, `lock`)
4. Set **Entity ID** — the icon automatically switches to **Active Color** when the entity is `on`, `open`, `home`, or `unlocked`

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Icon | icon | `mdi:lightbulb` | The icon to display. Supports entity binding (entity state must be an icon identifier). |
| Entity ID | entity | — | Controls active/inactive color switching. Supports entity binding. |
| Color | color | `#ffffff` | Icon color when entity is off/inactive. Supports entity binding. |
| Active Color | color | `#ffc107` | Color when entity state is `on`, `open`, `home`, or `unlocked` |
| Icon Size (%) | number | 100 | Scale relative to widget size (10–200%) |

### Outline Mode
| Property | Type | Default | Description |
|---|---|---|---|
| Outline Mode | select | `none` | `none` = filled icon, `outline` = stroked outlines only, `filled` = filled with stroke |
| Stroke Width | slider | 2 | Outline stroke thickness in pixels (0–10) |

### Effects
| Property | Type | Default | Description |
|---|---|---|---|
| Glow Width | number | 0 | Glow blur radius in pixels (0 = no glow) |
| Glow Color | color | — | Glow color (defaults to icon color if blank) |
| Enable Shadow | checkbox | false | Drop shadow behind icon |
| Shadow Color | color | `#000000` | |
| Shadow Offset X | slider | 2 | Horizontal shadow offset (-20 to 20) |
| Shadow Offset Y | slider | 2 | Vertical shadow offset (-20 to 20) |
| Shadow Blur | slider | 4 | Shadow blur radius |

### Rotation Animation
| Property | Type | Default | Description |
|---|---|---|---|
| Enable Rotation | checkbox | false | Continuously rotate the icon |
| Rotation Speed | slider | 2 | Seconds per full rotation (0.5–10) |

### Fill Animation
Drive a partial-fill effect using an entity value — the icon is revealed by color from a configurable direction based on a 0–100 scale.

| Property | Type | Default | Description |
|---|---|---|---|
| Fill Direction | select | `bottom-up` | `bottom-up`, `top-down`, `left-to-right`, `right-to-left` |
| Fill Color | color | `#00ff00` | Color of the filled portion |
| Fill Image URL | text | — | Optional image to use as fill pattern |
| Cover Color | color | `#000000` | Color of the unfilled portion |
| Fill Entity | entity | — | Numeric entity controlling fill amount (0–100). Supports entity binding. |
| Fill Min Value | number | 0 | Entity value that means 0% fill |
| Fill Max Value | number | 100 | Entity value that means 100% fill |

---

## Icon Libraries

The icon picker includes:
- **MDI (Material Design Icons)** — 7,000+ icons, prefix: `mdi:`
- **Font Awesome** — `fa:` prefix for solid, `far:` for regular, `fab:` for brands
- **Bootstrap Icons** — `bi:` prefix
- **Ionicons** — `io:` prefix
- **React Icons (MD)** — `md:` prefix (Material Design via React Icons)
- **Emoji** — actual emoji characters

---


## Entity Binding

- **Icon** — binding expression that resolves to an icon identifier. Example: `{light.bedroom.state;array(LightOff,LightbulbOn)}`
- **Color** — change the icon tint from an entity. Example: `{input_text.icon_color}`
- **Entity ID** — controls the active/inactive color state (active when entity is `on`, `open`, `home`, or `unlocked`)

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

- **Fill Animation** + a battery icon + `sensor.battery_level` entity = animated battery level indicator
- **Rotation** + a fan icon + fan entity binding = visually spinning fan indicator
- **Glow** effect with a matching glow color creates a neon light panel look
- **Outline Mode** at a large size with low opacity creates a subtle background watermark effect
- Stack an Icon widget behind a Text widget to create icon+number combinations with precise positioning
