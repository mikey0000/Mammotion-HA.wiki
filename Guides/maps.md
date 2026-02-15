# Maps Setup

This guide covers installing and configuring a custom GPS map card for your Mammotion mower using HACS and local resources.

## 1. Install Custom Repositories

First, you need to add the required repositories to HACS:

1. Open **HACS** in Home Assistant.
2. Click the **three dots** in the top right corner and select **Custom repositories**.
3. Add the following URLs one by one:
   - **Repository**: `https://github.com/nathan-gs/ha-map-card`
     - **Type**: `Dashboard`
   - **Repository**: `https://github.com/mikey0000/ha-mammotion-map`
     - **Type**: `Dashboard`
4. Click **ADD** for each.

## 2. Install the Map Card

1. In HACS, search for **Map Card**.
2. Install the plugin.
3. **Reload** your browser to ensure the frontend resource is detected.

## 3. Prepare Media Assets

To show a custom icon for your mower on the map:

1. Open a **File Manager** (like the File Editor or Samba) in Home Assistant.
2. Navigate to your `/config/www/` folder.
3. Create a new folder named `media` (if it doesn't already exist).
4. Upload your mower image (e.g., `luba_icon.png`) to this folder.
   - The public URL for this file will be `/local/media/your_picture_name.png`.

## 4. Configure the GPS Map Card

Add a **Manual Card** to your dashboard and paste the following YAML.

> [!IMPORTANT]
> Replace `device_tracker.your_luba_id` with your actual mower's entity ID.

```yaml
type: custom:map-card
focus_entity: device_tracker.your_luba_id
tile_layer_url: /local/map/{z}/{x}/{y}.png
zoom: 20
entities:
  - entity: device_tracker.your_luba_id
    picture: /local/media/your_picture_name.png
    size: 20
    display: marker
    history_start: 24 hours ago
    history_line_color: blue
    history_show_dots: false
card_size: 9
tile_layers:
  - url: "https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}"
    maxZoom: 22
```

### Key Parameters:

- **`focus_entity`**: Keeps the map centered on your mower.
- **`history_start`**: Shows the path taken by the mower in the last 24 hours.
- **`tile_layers`**: We use ArcGIS World Imagery for a high-quality satellite view.
