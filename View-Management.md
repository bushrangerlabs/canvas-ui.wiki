# View Management

A **view** is one canvas page. Canvas UI supports multiple views — like separate screens or tabs — each with their own set of widgets, flows, and variables. This page covers creating, organising, and sharing views.

---

## The View Manager

Click **Views** in the toolbar to open the View Manager. Here you can see all your views, create new ones, reorder them, and manage them.

---

## Creating Views

1. Open the View Manager (toolbar → Views)
2. Click **+ New View**
3. Enter a name for the view (e.g. `Living Room`, `Security`, `Media`)
4. Optionally set a background color or image for the canvas
5. Click **Create**

The new view opens immediately and you're in Edit Mode ready to add widgets.

---

## Switching Views

- **In the toolbar**: Click the view name/tabs at the top to switch between views
- **Via a Button widget**: Set the button's Action to **Navigation** and select the target view — this works in both Edit and View mode
- **Via the Flow System**: Use a **Switch View** action in any flow
- **Direct URL**: Navigate to `http://YOUR_HA_ADDRESS/canvas-ui#VIEW_ID`

---

## Renaming and Reordering Views

In the View Manager:
- **Rename**: Click the pencil icon next to a view name
- **Reorder**: Drag views up or down to change the tab order
- **Delete**: Click the trash icon — this deletes the view and all widgets/flows on it (cannot be undone without a backup)

---

## View Settings

Select a view and click **Settings** (or the gear icon on the view) to configure:

| Setting | Description |
|---|---|
| **Name** | Display name for the view tab |
| **Background Color** | Canvas background color (default: dark grey) |
| **Background Image** | Set a background image (URL or uploaded file) |
| **Background Opacity** | Dim the background image |
| **Canvas Width / Height** | Fixed canvas size (useful for kiosk screens with known resolution) |
| **Scrollable** | Allow the canvas to scroll beyond screen bounds |

---

## Exporting a View

Exporting saves a view as a JSON file. Use this for:
- **Backups** before making major changes
- **Sharing** a view layout with others
- **Moving** a view between HA instances

### To export:
1. Open the View Manager and select the view you want to export
2. Click **Export** (or right-click → Export)
3. A JSON file is downloaded to your browser's downloads folder

The exported JSON contains all widget configurations, flows, and variables for that view. It does **not** contain entity states, uploaded files, or HA configuration.

### Exporting all views at once:
- Click **Export All** in the View Manager to download a JSON file containing every view

---

## Importing a View

1. Open the View Manager
2. Click **Import View**
3. Select the JSON file from your device
4. The view is added to your view list — it does not overwrite existing views
5. After importing, check that entity IDs match your HA setup and adjust if needed (entity names differ between HA instances)

---

## Sharing Views

To share a view with the community or another user:

1. Export the view JSON (see above)
2. Share the file directly, or paste the JSON content into a GitHub Gist, forum post, etc.
3. The recipient imports it via the View Manager

> **Tip:** Before sharing, replace your specific entity IDs with placeholder names (e.g. `your.entity_here`) so others can substitute their own.

---

## Backup and Restore

Canvas UI stores all configuration in a single file:
```
/config/www/canvas-ui/canvas-ui-config.json
```

**To back up fully:**
- Include this file in your HA backup
- Or manually download it via the HA File Editor add-on

**To restore:**
- Replace the file and reload Canvas UI in the browser

**Uploaded assets** (images, fonts) are stored in:
```
/config/www/canvas-ui/uploads/
```
Include this directory in your backups if you use uploaded files.

---

## Demo Views

Canvas UI ships with several demo view JSON files in the frontend directory. You can import these to see working examples of widget configurations:

- `demo-gauge-complete.json` — Gauge widget showcase
- `demo-button-complete.json` — Button widget with all action types
- `demo-knob-complete.json` — Knob widget configurations
- `demo-slider-complete.json` — Slider variants
- `demo-control-center.json` — Full control panel layout

Import any of these via View Manager → Import View to see them in action.
