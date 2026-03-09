# File Manager

The File Manager lets you upload images, custom fonts, and other static assets directly from the Canvas UI interface. Uploaded files are stored in your HA `/config/www/canvas-ui/` directory and can be used by any widget on any view.

---

## Opening the File Manager

Click the **📁 Files** icon in the toolbar.

---

## Uploading Files

1. In the File Manager, click **Upload File** (or drag and drop files onto the panel)
2. Select the file(s) from your device
3. The file uploads to `/config/www/canvas-ui/uploads/` on your HA server
4. Once uploaded, the file appears in the list and is immediately available for use

### Supported file types

| Type | Formats | Use in |
|---|---|---|
| Images | `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.svg` | Image widget, Button background, widget backgrounds |
| Fonts | `.ttf`, `.woff`, `.woff2` | Any widget with a Font Family field |
| Other | Any | IFrame widget (local HTML/JS pages) |

---

## Using Uploaded Files in Widgets

Once a file is uploaded, you can reference it in two ways:

### Via the File Picker

In the Inspector, fields that accept static files show a **📁 file picker icon**. Click it to browse uploaded files and select one. The field is populated automatically with the correct URL.

### Manually (URL path)

Uploaded files are served at:
```
/local/canvas-ui/uploads/your-filename.ext
```

You can type this path directly into any URL or image path field.

> **Note:** HA serves all files in `/config/www/` at the `/local/` URL path.

---

## Custom Fonts

Custom fonts unlock unique looks for clocks, dashboards, and branding.

### To use a custom font:

1. Upload your `.ttf`, `.woff`, or `.woff2` font file via the File Manager
2. Go to any widget with a **Font Family** field (Text, Value, Button, Digital Clock, etc.)
3. Click the Font Family picker
4. Your uploaded font appears in the **Custom Fonts** section — select it
5. The widget immediately renders with your custom font

### Popular free fonts for dashboards:

- **DSEG7 Classic** — LED/digital clock style (used by Digital Clock widget by default)
- **Orbitron** — Futuristic heads-up display style
- **Rajdhani** — Clean modern condensed font
- **Antonio** — Bold display font for labels and counters

Download from [Google Fonts](https://fonts.google.com) or [DaFont](https://www.dafont.com) and upload the `.ttf` file.

---

## Managing Uploaded Files

In the File Manager list:

- **Preview**: Click any image file to see a thumbnail preview
- **Copy URL**: Click the copy icon to copy the `/local/` URL to clipboard
- **Delete**: Click the trash icon to delete a file from the server

> **Warning:** Deleting a file that is currently used by a widget will cause that widget to show a broken image/fallback. Check for usages before deleting.

---

## Storage Location

All uploaded files are stored at:
```
/config/www/canvas-ui/uploads/
```

When you back up your HA configuration, this directory is included if you use the standard HA backup system. When moving Canvas UI to a new HA instance, copy this directory along with the Canvas UI config file.

---

## File Size and Limits

- There are no hard limits enforced by Canvas UI itself
- Very large images (e.g. uncompressed 4K photos) will slow down dashboard rendering — resize images to the display dimensions before uploading
- Recommended maximum: **2MB per image** for smooth performance on low-power devices (Raspberry Pi, etc.)
