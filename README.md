# ESPHome Jackery P1 Smart Meter

ESPHome firmware configuration and flashing instructions for the **Jackery P1 Smart Meter Reader (model 4001)**, providing local DSMR readings to Home Assistant without relying on the vendor cloud.

## Why flash this P1 reader?

The Jackery P1 Smart Meter Reader is a compact, circular ("hockey puck") device with a short RJ12 cable, an onboard ESP32-C3, Wi-Fi and a status LED. Its hardware makes it a useful candidate for running ESPHome.

The main limitation of the original Jackery firmware is that it exposes a condensed set of smart-meter measurements rather than the complete DSMR telegram. This limits access to the information that the electricity meter already provides.

Replacing the stock firmware with ESPHome allows the device to read and decode DSMR telegrams directly, using ESPHome's native [DSMR component](https://esphome.io/components/sensor/dsmr/).

This provides:

- Native, local integration with Home Assistant through the ESPHome API.
- Access to additional DSMR fields supported by your meter, including per-phase measurements, tariff counters, gas consumption and meter information.
- Configurable sensors, update behaviour and automations.
- Custom functionality using the onboard button and status LEDs.
- Local firmware updates through ESPHome OTA after the initial wired installation.
- No dependency on the manufacturer's cloud for normal meter readings.

## Hardware compatibility

This project focuses on the circular, "hockey puck" style P1 readers sold by Jackery, Anker SOLIX and EcoFlow. Similar-looking hardware from these manufacturers may be suitable for the same approach, provided the microcontroller, flash configuration and GPIO assignments are compatible.

| Device | Compatibility |
| --- | --- |
| Jackery P1 Smart Meter Reader (model 4001) | Tested successfully: ESP32-C3 revision v1.1, 4 MiB flash, DSMR 5.0 |
| Anker SOLIX P1 reader (hockey puck design) | Candidate — not yet tested with this configuration |
| EcoFlow P1 reader (hockey puck design) | Candidate — not yet tested with this configuration |

A similar enclosure does not establish that the internal hardware is identical. Before flashing another model or hardware revision, verify its chip, flash size, security settings and pin assignments, and make a complete backup of its original firmware.

Contributions confirming compatibility with other variants are welcome.

## Get started

1. Read the [flashing guide](docs/FLASHING.md) in full.
2. Choose **Path A** (ESP32-S2/S3 USB bridge with BOOT/EN control) or **Path B** (basic 3.3V UART adapter, manual BOOT/EN with 4.7 kΩ resistor).
3. **Back up all 4 MiB of the original firmware** before flashing anything.
4. Adapt [jackery-p1.example.yaml](jackery-p1.example.yaml) and [secrets.yaml.example](secrets.yaml.example) to your setup.
5. Flash the ESP32-C3 factory image and connect the device to Home Assistant.

**Warning:** Firmware changes may void your warranty or render the device unusable. Never publish your original firmware dump: it can contain device-specific credentials. Use 3.3 V UART logic even when supplying regulated 5 V power to the confirmed P1 5 V pad.

This is an independent community project, not affiliated with or endorsed by Jackery. Licensed under MIT.
