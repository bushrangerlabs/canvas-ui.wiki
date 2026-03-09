# Widget: Input Text

A text input field that syncs with `input_text` entities or sends text to any HA service.

**Category:** Control | **Default size:** 250 × 50px

---

## Quick Start

1. Add an Input Text widget
2. Set **Entity ID** to an `input_text.*` entity
3. The field shows the entity's current text value
4. Type and press Enter (or click away) to update the entity

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | `input_text` entity to sync with. Supports entity binding. |
| Placeholder | text | `"Enter text..."` | Grey hint text shown when field is empty |
| Label | text | — | Optional label shown above the input |
| Password Mode | checkbox | false | Mask characters with `●` |
| Show Password Toggle | checkbox | false | Show/hide toggle button for password mode |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Text Color | color | `#ffffff` | Input text color |
| Background Color | color | `#424242` | Input field background |
| Border Color | color | `#666666` | Input border color |
| Font Size | number | 14 | (10–32) |

---

## Flow Integration

The Input Text widget publishes its current value to the Flow System. Use a flow with **Widget Event → Input Text → value_change** to react to text entry and update other widgets or call HA services.

---

## Tips

- With **Password Mode**, this works well for PIN/code entry forms on kiosk dashboards
- Combine with the [Keyboard](Widget:-Keyboard) widget for touchscreen text entry without a physical keyboard
- Use with `input_text` helpers in HA if you need the entered value to be accessible by HA automations or scripts
