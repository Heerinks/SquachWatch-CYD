# Unofficial builds: Waveshare ESP32-S3-Touch-LCD-3.5 / -C and 3.5B / 3.5B-C (v10, with the HD movie pack)

Prebuilt [SquachWatch-CYD](https://github.com/skizzophrenic/SquachWatch-CYD) firmware for the
Waveshare ESP32-S3-Touch-LCD-3.5 family, for use until the board support is merged:
https://github.com/skizzophrenic/SquachWatch-CYD/pull/158

v10 is the PR branch (commit 58728ae) rebased onto upstream master aa6ae43 (23 Dec 2026), so it
includes the project's newest changes, among them the fix for S3 boards hanging when they
restart into SPECTRUM. The builds include the JPEG decoder that SquachWatch Theater HD needs, so
the **HD movie pack** plays:
https://github.com/skizzophrenic/SquachWatch-CYD/releases/download/v1.55.2/squachwatch_theater_hd_pack.zip
(unzip it so the `theater` folder is at the top of a FAT32 microSD card).

These are **community builds, not official releases.** They are unsigned, so the in-menu
WiFi/Bluetooth update does not work for them (official updates are signed by the project's
key); flash a newer image over USB instead. Source: the `waveshare-s3-touch-lcd-35` branch of
this fork.

> **Check the back of your board first.** The silkscreen says `ESP32-S3-Touch-LCD-3.5` (ST7796
> display) or `ESP32-S3-Touch-LCD-3.5B` (AXS15231B display). Flashing the wrong file gives a
> screen of random coloured pixels; reflash the right one.

| File | For | Tested |
|---|---|---|
| `squachwatch-waveshare-s3-35-v10-merged.bin` | 3.5 / 3.5-C, screen at 80 MHz | Not run yet. The same code on the previous upstream base ran on a real 3.5-C: screen, touch, SD card, speaker and the HD pack all worked |
| `squachwatch-waveshare-s3-35-40mhz-v10-merged.bin` | same, screen at 40 MHz: use it if you see streaks or torn rows | Not run on v10 (an earlier build of this variant was reported working on a 3.5) |
| `squachwatch-waveshare-s3-35b-v10-merged.bin` | 3.5B / 3.5B-C (AXS15231B, QSPI) | Not run on v10; HD playback not run on a 3.5B. The earlier whole-frame build (test3) was reported working on a 3.5B; the 3.5B-C is untried |
| `squachwatch-waveshare-s3-35-gps-v10-merged.bin` | 3.5 / 3.5-C with a GPS module on the header (module TX to RXD / GPIO44) | Not tested on hardware |

Not tested on any board: the RTC with a backup battery and the GPS build.

## Flash (one file, offset 0x0)
1. Plug the board in over USB-C. If no port appears, hold BOOT while plugging in.
2. Use a web flasher such as https://espressif.github.io/esptool-js/ (Chrome or Edge): connect,
   flash address `0x0`, choose the .bin, Program.
   Or with esptool: `esptool.py --chip esp32s3 write_flash 0x0 <file>`
3. Press reset. First boot runs the touch calibration.

Wi-fi time: Settings > System > WIFI NETWORKS. Pins and notes: `docs/WAVESHARE-S3-35.md` in the PR.
Checksums are in `SHA256SUMS.txt`.
