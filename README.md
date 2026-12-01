# ESPHome Jackery P1 Smart Meter

ESPHome firmware configuration and flashing instructions for the **Jackery P1 Smart Meter Reader (model 4001)**, providing local DSMR readings to Home Assistant without relying on the vendor cloud.

**Community-tested:** ESP32-C3 revision v1.1, 4 MiB flash, DSMR 5.0. Other hardware revisions may differ.

## Get started

1. Read the [flashing guide](docs/FLASHING.md) in full.
2. Choose **Path A** (ESP32-S2/S3 USB bridge with BOOT/EN control) or **Path B** (basic 3.3V UART adapter, manual BOOT/EN with 4.7 kΩ resistor).
3. **Back up all 4 MiB of the original firmware** before flashing anything.
4. Adapt [jackery-p1.example.yaml](jackery-p1.example.yaml) and [secrets.yaml.example](secrets.yaml.example) to your setup.
5. Flash the ESP32-C3 factory image and connect the device to Home Assistant.

**Warning:** Firmware changes may void your warranty or render the device unusable. Never publish your original firmware dump: it can contain device-specific credentials. Use 3.3 V UART logic even when supplying regulated 5 V power to the confirmed P1 5 V pad.

This is an independent community project, not affiliated with or endorsed by Jackery. Licensed under MIT.
