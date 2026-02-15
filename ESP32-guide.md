# ESP32 BLE Active Proxy for Mammotion Lawn Mower

## Introduction

This guide outlines the process of creating an ESP32-based Bluetooth Low Energy (BLE) active proxy for Mammotion lawn mowers (such as Yuka or Luba models) using ESPHome. This proxy acts as an intermediary between your lawn mower and Home Assistant, extending the mower's range and providing a more stable connection to your home automation system.

### Note

You must use `esp-idf` as the framework and may need to initially flash it from a computer to get the partitions correct.

## Hardware Requirements

- ESP32 development board (e.g., ESP32-WROOM-32)
- USB cable for power and programming

## Software Requirements

- ESPHome
- Home Assistant

## Configuration

### Basic ESPHome Setup

Create a new file named `mammotion_proxy.yaml` with the following configuration:

```yaml
substitutions:
  name: bluetooth-proxy
  friendly_name: Bluetooth Proxy
packages:
  esphome.bluetooth-proxy: github://esphome/firmware/bluetooth-proxy/esp32-generic.yaml@main
esphome:
  name: ${name}
  friendly_name: ${friendly_name}
  name_add_mac_suffix: false

esp32:
  board: firebeetle32
  framework:
    type: esp-idf

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

api:
  encryption:
    key: { YOUR KEY }
logger:
ota:
  platform: esphome
improv_serial:

  #esp32_ble_tracker:
  # scan_parameters:
  # We currently use the defaults to ensure Bluetooth
  # can co-exist with WiFi In the future we may be able to
  # enable the built-in coexistence logic in ESP-IDF
  #  active: false

bluetooth_proxy:
  active: true

button:
  - platform: safe_mode
    name: Safe Mode Boot
    entity_category: diagnostic

  - platform: restart
    name: "Reboot Proxy"

# Used for debugging issues
# external_components:
#   - source: github://esphome/esphome@bluetooth-proxy-log-device-requests
#     components: bluetooth_proxy
#     refresh: 0s
```

### BLE Configuration

Add the following BLE configuration to enable the ESP32 to act as a proxy only for your lawn mower:

```yaml
esp32_ble_tracker:
  scan_parameters: # optional
    interval: 1100ms
    window: 1100ms
    active: true

esp32_ble:
  max_connections: 4

ble_client:
  - mac_address: XX:XX:XX:XX:XX:XX # Replace with your lawn mower's MAC address
    id: mower_ble_client

    on_connect:
      then:
        - logger.log: "Connected to Mammotion Lawn Mower"

    on_disconnect:
      then:
        - logger.log: "Disconnected from Mammotion Lawn Mower"

# Add the restart button
button:
  - platform: restart
    name: "Reboot Mammotion Proxy"
```

### Advanced Configuration Options

This configuration gives you a switch to disconnect the constant BLE connection and allow you to use the mower with the Mammotion app.

```yaml
packages:
  esphome.bluetooth-proxy: github://esphome/firmware/bluetooth-proxy/esp32-generic.yaml@main

esphome:
  name: esphome-web-a3d590
  friendly_name: ESPHome BLE Proxy C3
  min_version: 2025.5.0
  name_add_mac_suffix: false
  # Start connection on boot if the switch is enabled
  on_boot:
    priority: -10
    then:
      - if:
          condition:
            switch.is_on: termownator_switch
          then:
            - ble_client.connect: termownator

esp32:
  variant: ESP32C3
  board: esp32-c3-devkitm-1
  framework:
    type: esp-idf
    version: recommended

# Enable logging
logger:

# Enable Home Assistant API
api:
  encryption:
    key: { YOUR_KEY }

# Allow Over-The-Air updates
ota:
  - platform: esphome

improv_serial:

esp32_ble:
  max_connections: 4

esp32_ble_tracker:

ble_client:
  - mac_address: XX:XX:XX:XX:XX:XX
    id: termownator
    auto_connect: false # Managed by the switch logic
    on_disconnect:
      - if:
          condition:
            switch.is_on: termownator_switch
          then:
            - ble_client.connect: termownator

bluetooth_proxy:
  active: true

wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password

# This switch appears in Home Assistant to control the connection
switch:
  - platform: template
    name: "Termownator Connection"
    id: termownator_switch
    icon: "mdi:bluetooth"
    optimistic: true
    restore_mode: RESTORE_DEFAULT_ON
    on_turn_on:
      - ble_client.connect: termownator
    on_turn_off:
      - ble_client.disconnect: termownator
```

## Usage

1. Flash the ESP32 with the ESPHome configuration.
2. Position the ESP32 within range of both your Wi-Fi network and the Mammotion lawn mower.
3. The ESP32 will automatically connect to your Wi-Fi network and start scanning for the lawn mower.
4. Once connected you can add your mower in Home Assistant.

## Troubleshooting

- If the ESP32 fails to connect to Wi-Fi, it will create a fallback hotspot. Connect to this hotspot to reconfigure the Wi-Fi settings.
- Ensure the MAC address in the configuration matches your lawn mower's MAC address.
- Check the ESPHome logs for any connection issues or errors.

## Security Considerations

- Use strong passwords for Wi-Fi and OTA updates.
- Keep your ESP32 firmware up to date.
- Consider using a separate VLAN for your IoT devices, including this proxy.

## Future Improvements

- Implement more detailed status reporting and control options specific to your Mammotion lawn mower model.
- Add power management features to optimize battery life if running on battery power.
- Implement error handling and automatic reconnection strategies for improved reliability.

By following this guide, you should have a functional ESP32 BLE active proxy for your Mammotion lawn mower, enabling seamless integration with your Home Assistant setup.
