This firmware is built with **PlatformIO** using the native **Espressif ESP-IDF**
toolchain (no Arduino core). The supported way to install it on a fresh board is to
build from source and flash over USB. Once the firmware is running, all future updates
can be done in-place from the command line (see **[Firmware Update](Firmware-Update)**).

## Build and flash from source

1. Install [PlatformIO](https://platformio.org/) (the CLI, or the VS Code extension).
   On macOS: `brew install platformio`.
2. Clone the repository:

   ```
   git clone https://github.com/deltecent/fdc-sds-pio.git
   cd fdc-sds-pio
   ```

3. Build, flash over USB, and open the serial console:

   ```
   pio run                        # build
   pio run -t upload              # flash over USB
   pio device monitor -b 115200   # serial console
   ```

The target board is the DOIT ESP32 DEVKIT V1 (4 MB flash). PlatformIO installs the
correct toolchain and framework automatically on the first build.

After flashing, press ENTER in the serial console — you should see the banner and the
`FDC-SDS-ESP32>` prompt. Continue with **[Initial Setup](Initial-Setup)**.

## Partition layout

The board uses a dual-OTA partition table (required for the in-place `update` command).
`pio run -t upload` writes all of these for you:

| Name | Type | Offset | Size |
| --- | --- | --- | --- |
| bootloader | — | `0x1000` | — |
| partition table | — | `0x8000` | — |
| nvs | data | `0x9000` | `0x5000` |
| otadata | data | `0xe000` | `0x2000` |
| app0 (ota_0) | app | `0x10000` | `0x1E0000` |
| app1 (ota_1) | app | `0x1F0000` | `0x1E0000` |

There is no SPIFFS/FAT partition — all storage is on the microSD card.

## Recovering or reflashing over USB

If you ever need to flash the build artifacts manually (for example after erasing the
flash), you can use `esptool`. After a `pio run`, the artifacts are under
`.pio/build/<env>/`:

```
esptool.py --chip esp32 --port <PORT> --baud 921600 write_flash \
  0x1000  .pio/build/<env>/bootloader.bin \
  0x8000  .pio/build/<env>/partitions.bin \
  0x10000 .pio/build/<env>/firmware.bin
```

Replace `<PORT>` with your serial port and `<env>` with the PlatformIO environment
name. In most cases `pio run -t upload` is simpler and does the same thing.

## Updating an already-running board

You do **not** need to reflash over USB to move to a newer version. Use the built-in
firmware update — from the SD card (`update local`) or over the network
(`update ota`). See **[Firmware Update](Firmware-Update)** for details.
