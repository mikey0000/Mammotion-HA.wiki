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
3. Media images are provided in ha-mammotion-map in `dist/assets`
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
    picture: /local/community/ha-mammotion-map/dist/assets/your_picture_name.png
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

### GeoJson Areas

You can add areas to the map by exporting the diagnostics data from Home Assistant and pulling out the generated_geojson data and saving it to /local/assets/map.json.

Then add the following to your map card:

```yaml
plugins:
  - name: geoJson
    url: /local/community/ha-mammotion-map/dist/geojson.js
    options:
      url: /local/assets/map.json
      offset_lat: -3.3
      offset_lon: 0.5
```

The offset allows you to make the same adjustment to the map as you would in the Mammotion app to align satellite view with the mower.

### Key Parameters:

- **`focus_entity`**: Keeps the map centered on your mower.
- **`history_start`**: Shows the path taken by the mower in the last 24 hours.
- **`tile_layers`**: We use ArcGIS World Imagery for a high-quality satellite view.

### Full Example

```yaml
type: custom:map-card
theme_mode: light
focus_entity: device_tracker.luba_vs563l6h_offset
tile_layer_url: /local/assets/tiles/{z}/{x}/{y}.png
zoom: 20
plugins:
  - name: geoJson
    url: /local/community/ha-mammotion-map/dist/geojson.js
    options:
      url: /local/assets/map.json
      offset_lat: -3.3
      offset_lon: 0.5
entities:
  - entity: device_tracker.luba_vs563l6h_offset
    picture: /local/community/ha-mammotion-map/dist/assets/mapbox_car_icon_map.png
    size: 20
    display: marker
    history_start: 24 hours ago
    history_line_color: blue
    history_show_dots: false
card_size: 7
tile_layers:
  - url: >-
      https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}
default_zoom: 20
tile_layer_options:
  maxZoom: 24
  maxNativeZoom: 21
  minZoom: 14
```
