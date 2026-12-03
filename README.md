# Unofficial builds: Waveshare ESP32-S3-Touch-LCD-3.5 / -C

Prebuilt [SquachWatch-CYD](https://github.com/skizzophrenic/SquachWatch-CYD) firmware for the
Waveshare ESP32-S3-Touch-LCD-3.5 / -C, for use until the board support is merged:
https://github.com/skizzophrenic/SquachWatch-CYD/pull/158

These are **community builds, not official releases**. The built-in WiFi/Bluetooth update
does not work for them (official updates are signed by the project's key); flash a newer
image over USB instead. Source: the `waveshare-s3-touch-lcd-35` branch of this fork.

> **Check the back of your board first.** These are for the **ESP32-S3-Touch-LCD-3.5 and 3.5-C**
> (ST7796 display). They do **not** work on the **3.5B / 3.5B-C** (AXS15231B display): that board
> shows a screen of random coloured pixels. The silkscreen on the back says which you have.
> For the 3.5B / 3.5B-C there is an **experimental test image** below.

| File | For |
|---|---|
| `squachwatch-waveshare-s3-35-v6-merged.bin` | standard build, screen at 80 MHz |
| `squachwatch-waveshare-s3-35-40mhz-v6-merged.bin` | same, screen at 40 MHz: use this if you see streaks or torn rows |
| `squachwatch-waveshare-s3-35b-fullframe-test3-merged.bin` | **EXPERIMENTAL, for the ESP32-S3-Touch-LCD-3.5B / 3.5B-C only (AXS15231B display).** Built from Waveshare's examples; not yet tested on a real board. Please report what you see: https://github.com/skizzophrenic/SquachWatch-CYD/pull/158 |
| `squachwatch-waveshare-s3-35-gps-v6-merged.bin` | GPS module on the header (module TX to RXD / GPIO44). Not tested on hardware |

## Flash (one file, offset 0x0)
1. Plug the board in over USB-C. If no port appears, hold BOOT while plugging in.
2. Use a web flasher such as https://espressif.github.io/esptool-js/ (Chrome or Edge): connect,
   flash address `0x0`, choose the .bin, Program.
   Or with esptool: `esptool.py --chip esp32s3 write_flash 0x0 squachwatch-waveshare-s3-35-v4-merged.bin`
3. Press reset. First boot runs the touch calibration.

Wi-fi time: Settings > System > WIFI NETWORKS. Pins and notes: `docs/WAVESHARE-S3-35.md` in the PR.
Checksums are in `SHA256SUMS.txt`.
