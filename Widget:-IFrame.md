# Widget: IFrame

Embed an external website, internal Canvas UI view, or entity URL inside a scrollable frame on the canvas.

**Category:** Containers | **Default size:** 400 × 300px

---

## URL Types

| Type | Description |
|---|---|
| `external` | Any URL (external website, local network page, HA frontend page) |
| `view` | Embed another Canvas UI view inside this one (kiosk sub-view) |
| `entity` | Use a HA entity's state value as the URL (dynamic URL from entity) |

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| URL Type | select | `external` | See URL Types above |
| URL | text | — | *(external)* The URL to embed |
| View ID | text | — | *(view)* Canvas UI view ID to embed |
| URL Entity | entity | — | *(entity)* Entity whose state contains the URL |
| Allow Fullscreen | checkbox | true | Allow the embedded page to request fullscreen |
| Sandbox | text | — | Iframe `sandbox` attribute value (advanced — leave blank for most use cases) |
| Scrollbars | select | `auto` | `auto`, `yes`, `no` — controls scrollbar display inside the iframe |

---

## Security Restrictions

Many websites block being embedded in iframes for security reasons (X-Frame-Options header). If a site shows a blank iframe or an error, it cannot be embedded — this is a restriction of the external site, not Canvas UI.

**Sites that work well in iframes:**
- Local network devices (routers, NAS, local cameras)
- Grafana dashboards (configure in Grafana to allow embedding)
- Home Assistant frontend pages (`/lovelace/...` etc.)
- Local HTML files served from HA's `/local/` directory

---

## Embedding Another Canvas UI View

Set **URL Type** to `view` and specify the **View ID**. Canvas UI constructs a kiosk URL (`#kiosk=VIEW_ID`) that loads the target view in kiosk mode (no toolbar, no chrome) inside the iframe.

This is useful for:
- A "screen-in-screen" effect showing a secondary camera or info panel
- Embedding a specialized sub-view without full navigation

---


## Entity Binding

- **Entity ID** — can drive the displayed URL via the entity's `entity_picture` or `url` attribute.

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

- For local Grafana dashboards, go to Grafana → Dashboard → Share → Embed to get the embed URL, then enable "Allow embedding" in Grafana's `grafana.ini`
- Set **Scrollbars** to `no` for clean embedded pages that are designed to fit their container
- The **Sandbox** attribute restricts what the embedded page can do (e.g. `allow-scripts allow-same-origin`) — leave blank unless you know you need specific restrictions
- In **Edit Mode**, the iframe content is blocked from interaction (pointer-events disabled) so you can drag and resize the widget normally
