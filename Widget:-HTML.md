# Widget: HTML

Render custom HTML content directly on the canvas. Useful for custom layouts, styled panels, embedded SVGs, or any display not covered by built-in widgets.

**Category:** Display | **Default size:** 400 × 300px

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| Use Entity HTML | checkbox | false | Read the HTML content from an entity's state instead of the field below |
| HTML Entity | entity | — | *(visible when Use Entity HTML is on)* Entity whose state contains the HTML to render |
| HTML Content | textarea | `<div>Enter HTML here</div>` | The HTML markup to render |
| Overflow | select | `auto` | How to handle content larger than the widget: `auto`, `hidden`, `scroll`, `visible` |
| Background Color | color | transparent | Widget background |
| Padding | number | 8px | Inner padding |

---

## Security Note

HTML content is rendered via `innerHTML`. Inline `<script>` tags are **not executed** — this is a browser security restriction when setting innerHTML directly. For dynamic behavior, use the [Flow System](Flow-System) with **Set Widget Property** actions to update the HTML content at runtime.

---

## Common Uses

### Custom styled info panel
```html
<div style="font-family: Arial; color: white; padding: 10px;">
  <h2 style="color: #2196f3;">Good Morning!</h2>
  <p>Temperature outside: warm</p>
</div>
```

### SVG icon or illustration
```html
<svg viewBox="0 0 100 100" width="100%" height="100%">
  <circle cx="50" cy="50" r="40" fill="#2196f3" />
  <text x="50" y="55" text-anchor="middle" fill="white" font-size="20">Hi</text>
</svg>
```

### Entity HTML via automation
Set **Use Entity HTML** on, bind to `input_text.dashboard_html`. Use an HA automation to update the `input_text` with dynamic HTML content (weather, alerts, custom cards).

---


## Entity Binding

HTML content is static — there is no live entity substitution inside the HTML string. Use **Universal Style Bindings** (below) to drive the widget's container appearance from entity state.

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

- Use `style` attributes inline in your HTML for the most control — no CSS class conflicts with HA themes
- For CSS animations (e.g. blinking, pulsing), inline `<style>` blocks **do** work inside innerHTML
- Keep HTML complexity low for good performance, especially on low-power kiosk devices
