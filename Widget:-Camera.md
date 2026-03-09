# Widget: Camera

Display a live camera stream from a Home Assistant camera entity using HA's native streaming.

**Category:** Media | **Default size:** 400 × 300px

---

## Requirements

- A HA camera entity (e.g. from the Frigate, Reolink, Ring, or generic camera integrations)
- Canvas UI must be running as a HA panel (the default) — camera streaming uses HA's native `ha-camera-stream` component which requires an active HA session

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| Camera Entity | entity | — | A `camera.*` entity (required) |
| Show Controls | checkbox | true | Show playback controls (play/pause, fullscreen) |
| Muted | checkbox | true | Mute the stream audio by default |
| Object Fit | select | `cover` | How the stream fills the widget: `cover` (crop to fill), `contain` (letterbox), `fill` (stretch), `none`, `scale-down` |

---

## Object Fit Options

| Option | Effect |
|---|---|
| `cover` | Stream fills the widget, cropping edges if needed. Most visually clean. |
| `contain` | Entire stream is visible with letterboxing. No cropping. |
| `fill` | Stream stretches to exactly fill the widget, ignoring aspect ratio. |
| `none` | Stream is shown at its native resolution. May overflow the widget. |
| `scale-down` | Like `contain` but never scales up beyond native resolution. |

---

## Notes

- The camera stream is rendered by HA's own streaming component — quality, latency, and format are determined by HA and the camera integration, not Canvas UI
- In **Edit Mode**, the camera stream is disabled (pointer events are blocked) to prevent accidental interaction while configuring
- The widget requires an active HA connection — camera feeds are not available in offline/preview mode

---


## Entity Binding

- **Entity ID** — must reference a `camera.*` entity. The widget uses the camera's stream URL from `entity_picture` or stream attributes.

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

- For a 2×2 camera grid, add four Camera widgets sized and positioned in a 2-column, 2-row layout
- To show a camera thumbnail that only plays on click, consider using an [Image](Widget:-Image) widget with a snapshot URL from HA's camera snapshot service
- If you see a "stream unavailable" placeholder, check that the camera entity is reachable and configured correctly in HA
