# Widget: Calendar

Display upcoming calendar events from a Home Assistant `calendar.*` entity.

**Category:** Display | **Default size:** 350 × 300px

---

## Quick Start

1. Add a Calendar widget
2. Set **Calendar Entity** to your `calendar.*` entity (e.g. `calendar.home`, `calendar.work`)
3. The widget shows upcoming events with date, time, and title

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Calendar Entity | entity | — | A `calendar.*` entity (required) |
| Max Events | number | 5 | Maximum events to display (1–20) |
| Days Ahead | number | 7 | How many days ahead to look for events (1–365) |
| Show Date | checkbox | true | Display the event date |
| Show Time | checkbox | true | Display the event start time |
| Show Location | checkbox | false | Display the event location if available |
| Compact Mode | checkbox | false | Reduced spacing for smaller widget sizes |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Background Color | color | `#ffffff` | Widget background |
| Header Color | color | `#2196f3` | Header bar color |
| Text Color | color | `#000000` | Event text color |
| Event Color | color | `#4caf50` | Accent color for event indicators |
| Border Radius | number | 4 | Corner rounding |
| Font Size | number | 14 | (10–24) |

---

## Date Labels

The widget shows relative date labels for easier reading:
- **Today** — events happening today
- **Tomorrow** — events happening tomorrow
- **Mon, Tue...** — day name for events 2–6 days away
- Full date for events further ahead

---

## Notes

- Canvas UI reads event data from the calendar entity's HA state and attributes, which HA populates from the next upcoming event. For a full multi-event list, HA needs to provide the event list via the entity's `forecast` or event attributes — behavior varies by calendar integration.
- For Google Calendar, use the **Google Calendar** integration (built-in HA)
- For CalDAV (Nextcloud, iCloud), use the **CalDAV** integration
- For local calendars, use the **Local Calendar** integration (built-in HA)

---


## Entity Binding

- **Entity ID** — must reference a `calendar.*` entity. The widget reads upcoming events from the calendar entity.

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

- For a dark-themed dashboard, set Background Color to a dark shade and Text Color to white/light grey
- Use **Compact Mode** for smaller-sized calendar widgets or when showing many events
- Place the Calendar widget in a panel-style layout column alongside a Weather widget for a combined daily overview area
