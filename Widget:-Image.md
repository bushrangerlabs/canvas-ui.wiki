# Widget: Image

Display images from local uploaded files, external URLs, or camera entity snapshots.

**Category:** Media | **Default size:** 300 × 200px

---

## Image Sources (Priority Order)

1. **Local Image Path** — a file uploaded via the [File Manager](File-Manager) (highest priority)
2. **External URL** — any publicly accessible image URL
3. **Entity Picture** — the `entity_picture` attribute of the configured entity (e.g. a camera snapshot, person profile photo, or media player album art)

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| Camera Entity | entity | — | Entity whose `entity_picture` attribute to use as the image source |
| Local Image Path | file | — | Path to an uploaded file (e.g. `/local/canvas-ui/uploads/myimage.png`) |
| External URL | text | — | Full URL to an image (e.g. `https://example.com/image.jpg`) |
| Alt Text | text | `"Image"` | Accessibility text |
| Refresh Interval (ms) | number | 0 | Reload the image every N milliseconds. `0` = no auto-refresh. Use for camera snapshots. |
| Object Fit | select | `cover` | `contain`, `cover`, `fill`, `none`, `scale-down` |

---

## Common Use Cases

### Static image / logo
Upload your image via the File Manager, then set **Local Image Path** to its `/local/` URL.

### Camera snapshot (refreshing)
Set **Camera Entity** to your camera, and set **Refresh Interval** to `5000` (5 seconds) for a regularly-refreshed still image. This is less bandwidth-intensive than the live [Camera](Widget:-Camera) widget.

### Media player album art
Set **Camera Entity** to your `media_player.*` entity — it will use the `entity_picture` attribute, which is the currently playing album art.

### Person / user photos
Set **Camera Entity** to a `person.*` entity — it shows the person's profile picture.

---


## Entity Binding

- **Entity ID** — reads the `entity_picture` attribute for dynamic image URLs. Works with camera entities, person entities, and any entity that provides a picture URL.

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

- Use `object-fit: contain` for logos and icons to avoid cropping
- Use `object-fit: cover` for background-style images and camera snapshots
- For truly static backgrounds, upload an image via the File Manager and use it as an HTML `background-image` on a full-canvas-sized [Border](Widget:-Border) widget instead
- Paths in HA: files in `/config/www/` are accessible at `/local/` — `canvas-ui/uploads/` maps to `/local/canvas-ui/uploads/`
