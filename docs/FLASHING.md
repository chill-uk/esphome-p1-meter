# Flashing ESPHome onto the Jackery P1 Smart Meter Reader

This guide explains how to replace the stock firmware on a **Jackery P1 Smart Meter Reader (model 4001)** with ESPHome so that DSMR readings are available locally in Home Assistant.

There are **two ways to connect to the ESP32-C3 bootloader**:

- **Path A — ESP32-S2 / ESP32-S3 USB-to-UART bridge with BOOT and EN control.** The bridge handles bootloader entry automatically.
- **Path B — ordinary 3.3 V USB-to-UART converter without DTR/RTS.** You enter the bootloader manually with a 4.7 kΩ resistor and the Jackery's EN pad.

Both paths use **the same backup, ESPHome image, flashing and recovery steps**.

> **Status:** Flashing ESPHome, DSMR reception, and restoration from a complete stock backup were successfully tested on **one Jackery P1 with ESP32-C3 revision v1.1 and 4 MiB flash**. This is a community project, not a Jackery-supported installation method. Other revisions may differ.
>
> **Important:** You must back up the complete original flash **before writing anything**. Its contents may include your device identity, Wi-Fi credentials and cloud provisioning secrets. Keep the backup private. Flashing may void your warranty or leave the device unusable if something goes wrong.

## What you need

- A Jackery P1, removed from its enclosure so you can access the programming pads.
- A suitable **low-voltage power source** for the P1 while flashing: a regulated 3.3 V output to the confirmed P1 3.3 V pad, a regulated 5 V output to the confirmed P1 5 V pad, or another appropriate board power input. Disconnect the P1 cable from the electricity meter.
- **Either** an ESP32-S2/S3 board running Espressif's `esp-usb-bridge` firmware **or** a USB-to-UART adapter with **3.3 V TTL levels**.
- Wires or a suitable temporary connection to the test pads.
- A **4.7 kΩ resistor** for the manual path (Path B).
- Python and `esptool`, and an ESPHome build for **ESP32-C3**.

**Powering the board:** Both powering the tested Jackery P1 from a programmer's **regulated 3.3 V output via its confirmed 3.3 V test pad**, and from a **regulated 5 V output via its confirmed 5 V pad**, have been reported successful on this hardware. Choose **one** supply method, ensure the programmer can deliver sufficient current, and connect a common GND. Never connect 5 V to the 3.3 V pad, and never apply 5 V UART logic to `U0RXD` (UART signals must remain 3.3 V). Do not combine the programmer's power output with another active supply, USB power, or the smart meter's P1 power unless the power-path design is verified. Disconnect the P1 cable from the electricity meter during programming.

## Identify the Jackery programming pads

On the examined board, the test pads are arranged as follows **in the same orientation as the photographed board**. Confirm the silkscreen before connecting anything; don't rely on wire colours.

| Pad | Label / description | Purpose |
| --- | --- | --- |
| 1 | 3.3 V rail | Confirmed 3.3 V rail; tested as a **3.3 V power input** |
| 2 | `GND` | Common ground |
| 3 | `EN` | ESP32-C3 reset / chip enable (active LOW) |
| 4 | `GPIO0` printed on the **PCB** | Bootloader strap; functionally ESP32-C3 **GPIO9** |
| 5 | `U0RXD` | ESP32-C3 UART0 RX (GPIO20) |
| 6 | `U0TXD` | ESP32-C3 UART0 TX (GPIO21) |

**PCB naming trap:** The pad printed `GPIO0` is the **bootloader strap** on the tested board. For ESP32-C3 silicon, the boot strap is GPIO9, *not* silicon GPIO0. This distinction matters if you are comparing to a generic ESP32-C3 pinout.

![Jackery P1 programming pads and wires](images/jackery-p1-programming-pads.jpeg)

The coloured circles in the photograph identify the **Jackery P1 board pads** (not universal USB-programmer wire colours):

| Colour | Jackery P1 signal |
|---|---|
| Red | 5 V power pad |
| Purple | 3.3 V power pad |
| Black | GND |
| Blue | EN (reset) |
| White | GPIO9 boot strap (PCB text `GPIO0`) |
| Yellow | `U0RXD` (P1 receive; connect programmer TX) |
| Green | `U0TXD` (P1 transmit; connect programmer RX) |

Use the **pad labels and signals**, not wire colours, when connecting a different programmer. The photo documents the tested board layout; other PCB revisions may differ.


## Path A — ESP32-S2 / ESP32-S3 bridge (automatic BOOT and EN)

This path uses an ESP32-S2 or ESP32-S3 programmed with Espressif's **ESP USB Bridge** firmware, which exposes a virtual USB serial port and can control the target's BOOT and RESET lines through DTR/RTS.

### Set up the bridge

Follow the **official Espressif project and build instructions**:

- [Espressif ESP USB Bridge — source and setup](https://github.com/espressif/esp-usb-bridge)
- [ESP-IDF installation guide](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/get-started/)

In outline:

```bash
# After installing and activating a compatible ESP-IDF environment:
git clone https://github.com/espressif/esp-usb-bridge.git
cd esp-usb-bridge
idf.py set-target esp32s2  # Or esp32s3 for an S3-based bridge
idf.py menuconfig           # Bridge Configuration: select UART / BOOT / RESET GPIOs
idf.py build
# Flash the *bridge board itself* using its supported programming connection.
# See the upstream project for board-dependent first-flash instructions.
```

The GPIO mapping below is **the configuration that worked with an ESP32-S2 Mini** in this project. **Do not assume it is the default for every S2/S3 board**; set and verify the corresponding pins in the bridge configuration.

| Bridge GPIO | Jackery pad | Signal direction |
| --- | --- | --- |
| GPIO5 | `U0RXD` | Bridge TX → Jackery RX |
| GPIO6 | `U0TXD` | Bridge RX ← Jackery TX |
| GPIO4 | PCB `GPIO0` / BOOT | Target boot control |
| GPIO7 | `EN` | Target reset control |
| GND | `GND` | Common ground |

![ESP32-S2 bridge used during testing](images/esp32-s2-usb-bridge.jpeg)

![ESP32-S2 bridge connected to Jackery P1](images/jackery-p1-bridge-wiring.jpeg)

With the bridge running and plugged into your computer, locate its **virtual UART port** (for example `/dev/cu.usbmodem...` on macOS, `/dev/ttyACM0` on Linux, or `COMx` on Windows). This is the port for the *target Jackery*, not the port used to initially flash the bridge board.

Set the serial port in your terminal:

```bash
PORT=/dev/cu.YOUR_PORT
```

Check connectivity. The bridge should automatically assert BOOT and EN when esptool opens the port:

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 115200 \
  --before default_reset --after hard_reset chip_id
```

If the chip is detected, **continue at [Back up the original firmware](#back-up-the-original-firmware)**. When you use commands in subsequent sections, use the **Path A** command variants.

## Path B — basic USB-to-UART adapter without DTR/RTS (manual BOOT and EN)

This path works with a normal 3.3 V TTL USB-to-UART converter whose only usable signals are TX, RX and GND. **DTR and RTS are not required.**

### Wire the serial adapter

| USB-to-UART adapter | Jackery pad |
| --- | --- |
| TX (3.3 V logic) | `U0RXD` |
| RX | `U0TXD` |
| GND | `GND` |
| Regulated 3.3 V output (optional) | Confirmed P1 3.3 V pad; **or use the 5 V option below, not both** |
| Regulated 5 V output (optional) | Confirmed P1 5 V pad; **or use the 3.3 V option above, not both** |

**Power supply options (tested on the examined board):** A capable UART programmer may power the Jackery via its regulated **3.3 V output to the confirmed 3.3 V pad**, or via its regulated **5 V output to the confirmed 5 V pad**. Use only one supply, connect GND, and make sure the output supplies enough current for ESP32 startup and Wi-Fi. An external supply is also possible. Some USB-to-UART adapter VCC pins are not regulated, not selectable as expected, or cannot provide enough current: verify the actual output with a multimeter before connecting it. **5 V power is not 5 V serial logic**: TX/RX must use 3.3 V levels. Do not power the board simultaneously from a programmer and from USB/P1.

### Manually enter ESP32-C3 download mode

1. Disconnect power from the Jackery. Connect UART TX, RX and GND as described above.
2. Connect one end of a **4.7 kΩ resistor** to the Jackery **PCB pad marked `GPIO0` (BOOT)** and the other end to **GND**. Keep it in place during the reset.
3. Apply power to the Jackery.
4. **Pulse `EN` LOW:** briefly connect the `EN` pad to GND, then release it, **while BOOT remains pulled low**. This resets the ESP32-C3 and makes it sample the boot strap.
5. The ESP32-C3 samples GPIO9 **only when reset is released**. Once it enters ROM download mode, **you do not need to keep GPIO9 connected to GND**. For the easiest check, leave the 4.7 kΩ resistor attached until the first `chip_id` command succeeds; you can then remove it **without disconnecting power or resetting EN**.
6. Keep the device powered and in download mode for backup, flashing and verification. Removing the resistor does **not** make the chip leave download mode. **Any reset or power cycle with GPIO9 released will boot the installed firmware normally**, rather than returning to download mode. To enter download mode again, reconnect the resistor and pulse EN LOW, then release EN.

> **BOOT resistor timing:** **Hold GPIO9 LOW during reset only.** It is safe to leave the 4.7 kΩ resistor attached throughout flashing, but it is **not required** once download mode is entered. **Remove it before the final reset** to start ESPHome or the restored Jackery firmware. This applies to the PCB pad labelled `GPIO0`, which is the C3's GPIO9 boot strap.

The tested board also entered download mode when BOOT was held low **before power-up**, without a separate EN pulse. The EN sequence above is particularly useful when the unit is already powered.

Set your serial port:

```bash
PORT=/dev/cu.YOUR_PORT
```

Check connectivity **without asking esptool to perform automatic resets**:

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 115200 \
  --before no_reset --after no_reset chip_id
```

If this fails, recheck TX/RX crossing, shared ground, appropriate power, and the BOOT-low / EN-reset sequence. Then retry.

When the chip is detected, **continue at [Back up the original firmware](#back-up-the-original-firmware)**. Use the **Path B** command variants in the following sections.

## Back up the original firmware

**Do this before your first firmware write.** The tested board has **4 MiB** of flash (`0x400000` bytes). Verify the detected flash size on your hardware before assuming this length.

**Path A — automatic reset:**

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 230400 \
  --before default_reset --after hard_reset \
  read_flash 0x0 0x400000 jackery-original.bin
```

**Path B — already in manual download mode:**

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 230400 \
  --before no_reset --after no_reset \
  read_flash 0x0 0x400000 jackery-original.bin
```

Check the size and calculate a hash:

```bash
wc -c jackery-original.bin        # Expected: 4194304 bytes
shasum -a 256 jackery-original.bin
```

For added confidence, perform a second full read and compare hashes. Store the original firmware in a private, backed-up location. **Never commit a dump or unredacted serial log to a public repository.**

> **Baud rate:** `230400` was reliable with the tested ESP32-S2 bridge. If you see framing/time-out errors, lower to `115200`. `460800` previously caused framing errors on that specific setup.

## Build and download ESPHome

ESPHome is configured for the **ESP32-C3**, not the ESP32-S2/S3 programming bridge. Build using the [ESPHome Dashboard](https://esphome.io/guides/getting_started_hassio/) or your preferred ESPHome installation.

The verified P1 signals are:

| ESP32-C3 GPIO | Function |
| --- | --- |
| GPIO6 | DSMR UART receive, 115200 baud |
| GPIO7 | P1 Data Request enable (active HIGH) |
| GPIO10 | Onboard button (active LOW) |
| GPIO18 | Blue status LED (active LOW) |
| GPIO19 | Green status LED (active LOW) |

Use the repository's [example ESPHome configuration](../jackery-p1.example.yaml) and supply your own Wi-Fi credentials and API encryption key. The example uses native ESPHome DSMR decoding and a permanently enabled P1 request line.

**For the first wired flash, download the ESP32-C3 `firmware.factory.bin` image** (a complete factory image), not an application-only `firmware.bin` or `firmware.ota.bin`. The file names displayed by ESPHome may differ; verify the image type before proceeding.

## Flash ESPHome

Keep the original flash backup safe before proceeding. The following **overwrites the stock firmware**.

**Path A — bridge with automatic BOOT/EN:**

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 230400 \
  --before default_reset --after hard_reset \
  write_flash 0x0 firmware.factory.bin
```

**Path B — ordinary UART adapter, already in manual download mode:**

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 230400 \
  --before no_reset --after no_reset \
  write_flash 0x0 firmware.factory.bin
```

In Path B, after a successful flash **disconnect the BOOT-to-GND resistor**, then briefly pull `EN` to GND and release it to boot the new firmware. In Path A, the bridge normally resets the Jackery automatically.

Once connected to Wi-Fi, ESPHome can be updated through normal ESPHome OTA and exposed in Home Assistant. The Jackery's original cloud-based firmware updater is unrelated to ESPHome OTA.

## Restore your original Jackery firmware

You can undo the conversion if you retained the complete flash image from **the same physical device**. Enter download mode again using **Path A** or **Path B** above.

**Path A:**

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 230400 \
  --before default_reset --after hard_reset \
  write_flash 0x0 jackery-original.bin
```

**Path B:**

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 230400 \
  --before no_reset --after no_reset \
  write_flash 0x0 jackery-original.bin
```

For either path, verify the restored image while still in download mode (re-enter it if necessary):

```bash
python3 -m esptool --chip esp32c3 --port "$PORT" --baud 115200 \
  --before no_reset --after no_reset \
  verify_flash 0x0 jackery-original.bin
```

If you are on Path A and need to re-enter the bootloader automatically for verification, use `--before default_reset --after no_reset` instead. For Path B, remove BOOT-to-GND before resetting EN to boot the restored firmware. In the tested case the original Jackery firmware booted and reconnected to Wi-Fi and Jackery services.

## Serial output: confirm normal boot

After flashing or restoring firmware, **release the GPIO9/BOOT pull-down**, reset the board with EN and monitor the original Jackery UART0 TX pin (`U0TXD`) at **115200 baud, 8N1**. Connect programmer RX to Jackery TX and share GND; no boot strap is needed for normal logging.

For example, on macOS with a USB serial adapter:

```bash
screen /dev/cu.YOUR_PORT 115200
```

To exit `screen`, press **Ctrl+A**, then **K**, then **Y**. Close esptool before opening a serial monitor, since both need the same serial port.

The following is a **short, redacted excerpt from a successful restore of the stock Jackery P1 firmware**; version and boot details are genuine to the tested unit, but this is not a complete log:

```text
ESP-ROM:esp32c3-eco7-20230720
rst:0x1 (POWERON),boot:0xf (SPI_FAST_FLASH_BOOT)
I (31) boot: ESP-IDF v5.3.3 2nd stage bootloader
I (31) boot: chip revision: v1.1
I (48) boot.esp32c3: SPI Flash Size : 4MB
I (58) boot: Partition Table:
I (92) boot:  3 ota_0            OTA app          00 10 00010000 00190000
I (99) boot:  4 ota_1            OTA app          00 11 001a0000 00190000
I (366) boot: Loaded app from partition at offset 0x10000
I (389) app_init: Project name:     HB_P1
I (411) app_init: ESP-IDF:          v5.3.3
W (514) https_ota_app: Current Version:V1.01.112
I (3624) gpio: GPIO[10]| InputEn: 1| OutputEn: 0| OpenDrain: 0| Pullup: 1| Pulldown: 0| Intr:0
I (3624) button: IoT Button Version: 4.1.5
I (5944) wifi_manager: Connected to AP
I (6964) HTTP_SERVER: [HTTP server started]
I (8454) mqtt_app: MQTT_EVENT_CONNECTED
```

**What to look for:** `SPI_FAST_FLASH_BOOT` and `Loaded app from partition` mean the device booted its installed application. They **do not** indicate ROM download mode. If you see these while intending to flash, repeat the GPIO9-low / EN-reset sequence and use the appropriate esptool `--before` options. ESPHome logs will differ from the stock-firmware example.

**Privacy:** Stock Jackery firmware can print Wi-Fi passwords, device serial numbers, GUIDs, IP addresses, and MQTT authentication information in serial output. **Never publish an unredacted capture.**

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| `Failed to connect` | TX/RX are crossed, GND is common, Jackery is powered, BOOT is low **during** EN reset |
| Basic UART converter never enters bootloader | Hold GPIO9 LOW **during EN reset**; use `--before no_reset --after no_reset`. The resistor may be removed **after** successful entry, without resetting again |
| ESP32-S2/S3 bridge does not reset target | Confirm Bridge Configuration GPIO assignments and the BOOT/EN wiring |
| Flash communication errors at 460800 | Retry 230400 or 115200 baud |
| ESPHome starts but no meter readings | Check that GPIO7 request enable is HIGH and meter/cable is connected for *normal operation* |
| ESPHome warns about GPIO18/19 | Those pins are also ESP32-C3 native USB Serial/JTAG pins, but are verified LED outputs on this device |
| Restore boots incorrectly | Confirm you flashed the **complete 4 MiB backup from that same unit** at offset `0x0` |

## References

- [Espressif ESP USB Bridge](https://github.com/espressif/esp-usb-bridge)
- [ESP32-C3 boot mode selection](https://docs.espressif.com/projects/esptool/en/latest/esp32c3/advanced-topics/boot-mode-selection.html)
- [esptool advanced reset options](https://docs.espressif.com/projects/esptool/en/latest/esp32c3/esptool/advanced-options.html)
- [ESPHome DSMR component](https://esphome.io/components/sensor/dsmr/)

The guide documents a community-tested conversion on one device; it is not an assurance of compatibility or recovery on every Jackery P1 hardware revision.