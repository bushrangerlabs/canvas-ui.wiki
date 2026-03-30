# Widget: Analog Clock

A fully SVG analog clock inspired by European station clocks. Choose from 12 dial styles, 15 hand designs for hour and minute, 9 second hand designs, and 4 axis cover shapes. Supports swinging (station), stepping, and sweeping second hand behaviors.

**Category:** Display | **Default size:** 300 × 300px

---

## Properties Reference

### Behavior

| Property | Type | Default | Description |
|---|---|---|---|
| Second Hand | select | `Swinging (station clock)` | Motion style: Swinging, Stepping, or Sweeping |
| Minute Hand | select | `Stepping` | Stepping or Sweeping minute hand motion |
| Pause Time (s) | slider | `1.5` | Seconds the swinging second hand pauses at 12 (0–5) |

### Style — Dial & Hands

| Property | Type | Default | Description |
|---|---|---|---|
| Dial Style | select | `Bauhaus` | Dial face design (see options below) |
| Hour Hand | select | `DIN 41092.3` | Hour hand shape (15 options) |
| Minute Hand | select | `DIN 41092.3` | Minute hand shape (15 options) |
| Second Hand | select | `Swiss` | Second hand shape (9 options) |
| Axis Cover | select | `Circle` | Shape of the centre pivot cover |

### Style — Colors

| Property | Type | Default | Description |
|---|---|---|---|
| Background | color | `transparent` | Widget background color |
| Dial | color | `#505050` | Dial face and markings color |
| Hour Hand | color | `#212121` | Hour hand color |
| Minute Hand | color | `#212121` | Minute hand color |
| Second Hand | color | `#d11e00` | Second hand color |
| Axis Cover | color | `#d11e00` | Centre pivot cover color |

### Style — Shadow

| Property | Type | Default | Description |
|---|---|---|---|
| Shadow Opacity | slider | `0.5` | Drop shadow opacity (0–1) |
| Shadow X | slider | `3` | Shadow horizontal offset (-10–10) |
| Shadow Y | slider | `3` | Shadow vertical offset (-10–10) |
| Shadow Blur | slider | `1` | Shadow blur radius (0–10) |
| Axis Cover Radius | slider | `9` | Size of the centre pivot dot (2–20) |

---

## Dial Style Options

| Value | Description |
|---|---|
| Bauhaus | Clean geometric marks |
| Austria | Austrian railway style |
| Vienna | Viennese station style |
| Points | Dot hour markers |
| DIN 41091.1 | German standard 1 |
| DIN 41091.3 | German standard 3 |
| DIN 41091.4 | German standard 4 |
| Roman Numerals | Classic roman numeral face |
| Palmerstone | Palmerstone style |
| Aubigny | Aubigny station style |
| Wandelhalle | Wandelhalle (concourse) style |
| None (image overlay) | Blank dial — place over a custom clock image |

---

## Hand Style Options

### Hour & Minute (15 each)
Bauhaus, German, Siemens, Siemens 2, DIN 41092.3, Big Bang, Wandelhalle, Zürich Enge, Ottensen, New York, Samurai, Westminster, Aubigny, Vienna, Palmerstone

### Second (9)
Bar, Bauhaus, German, DIN 41071.1, DIN 41071.2, Big Bang, Wandelhalle, Samurai, Swiss

---

## Usage Examples

### Classic station clock
- Dial: `Bauhaus`
- Hour/Minute: `DIN 41092.3`
- Second: `Swiss` (Swinging)
- Pause Time: `1.5s`

### Minimal modern
- Dial: `Points`
- Hour/Minute: `Bauhaus`
- Second: `Bar` (Sweeping)
- Axis Cover: `None`
- Shadow Opacity: `0`

### Image overlay (custom clock face)
- Dial: `None (image overlay)`
- Place an [Image widget](Widget:-Image) behind it with your clock face image
- Adjust hand colors to match your image

---

## Notes

- This is a **wall-clock widget** — it displays the browser's local time, not a HA entity
- The swinging second hand behavior faithfully reproduces the characteristic pause-and-swing of Swiss and German railway station clocks
- For best appearance, keep width and height equal (square aspect ratio)
- Background `transparent` lets the widget sit flush on any canvas background
