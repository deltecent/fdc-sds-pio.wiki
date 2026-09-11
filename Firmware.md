How you get firmware onto the board depends on the situation:

| Situation | Use |
| --- | --- |
| The board is already running this firmware and you want a newer version | [Update in place](#updating-a-board-thats-already-running) — no USB needed |
| A new or blank ESP32, or one you need to reflash/recover, and you don't want a toolchain | [Flash the prebuilt image](#installing-a-prebuilt-image-no-toolchain) |
| You're developing, or want to build it yourself | [Build from source with PlatformIO](#building-from-source-platformio) |
| The board is running the old **Arduino** firmware | [Migrate from the Arduino firmware](#migrating-from-the-arduino-firmware) |

The ESP32 carries **two application slots** (a dual-OTA partition table), so an in-place
update that fails or is interrupted always leaves the running firmware intact.

## Updating a board that's already running

Once this firmware is running, you never need USB to move to a newer version — it
updates itself from a `firmware.bin` on the SD card, or over the network from GitHub.

### Check status

`update` with no arguments reports the running version and every available source. It
installs nothing:

```
FDC-SDS-ESP32> update
running:  1.0.2
local:    /firmware.bin  (1184912 bytes, v1.0.3)
ota:      deltecent/fdc-sds-pio -> 1.0.3  (newer)
install with 'update local' (SD) or 'update ota' (network)
```

- **running** — the version currently executing.
- **local** — a `/firmware.bin` staged on the SD card, if present (with its embedded
  version).
- **ota** — the version offered by the configured repository, read from the published
  image itself (queried only when WiFi is connected). The `(newer)` / `(older)` /
  `(same version)` note is advice — it never stops an install.

### From the SD card

Copy a new `firmware.bin` to the root of the SD card (over FTP or TNFS, or on your
computer), then:

```
FDC-SDS-ESP32> update local
```

It reports the staged image's version, writes it into the standby slot, and reboots into
it. Works without WiFi.

### Over the network

`update ota` streams `ota/firmware.bin` from the configured repository over HTTPS and
reboots into it:

```
FDC-SDS-ESP32> update ota
```

The repository defaults to **`deltecent/fdc-sds-pio`**. Before flashing, `update ota`
reads the version embedded in the downloaded image and reports it against the running
build — newer, older, or the same — then installs it **either way**. There is no
"already up to date" refusal: running `update ota` always installs what the repository
is offering, so you can deliberately roll back to an earlier build or re-flash the
current version to recover a slot.

## Installing a prebuilt image (no toolchain)

For a new or blank ESP32 — or to reflash a board that won't boot — the repository
publishes a ready-to-flash **merged image** (bootloader + partition table + application
in one file) at
[`ota/merged.bin`](https://github.com/deltecent/fdc-sds-pio/raw/master/ota/merged.bin).
Flash it at offset **`0x0`**. No build or toolchain is required.

> **Prefer a specific version?** Each tagged release on the
> **[Releases page](https://github.com/deltecent/fdc-sds-pio/releases/latest)** attaches the
> same two binaries for that version — `merged.bin` (full flash, offset `0x0`) and
> `firmware.bin` (the app / OTA image, offset `0x10000`). The `ota/` links above always
> track the latest build on `master`; the Releases page pins them to a version (currently
> [1.0.4](https://github.com/deltecent/fdc-sds-pio/releases/tag/1.0.4)).

> The merged image contains **no NVS partition**, so writing it alone does not erase
> saved settings. When *migrating from the Arduino firmware*, erase first — see
> [below](#migrating-from-the-arduino-firmware).

### Bundled flasher script (recommended, any platform)

The repository ships a self-contained flasher at
[`tools/flasher.py`](https://github.com/deltecent/fdc-sds-pio/blob/master/tools/flasher.py).
It auto-detects the board's serial port, erases the flash, and writes `ota/merged.bin`
at `0x0` — the cross-platform equivalent of the Flash Download Tool. It needs **only
Python 3**: esptool and pyserial are bundled under `tools/vendor/`, so there is nothing
to `pip install` and no toolchain.

```
git clone https://github.com/deltecent/fdc-sds-pio.git
cd fdc-sds-pio
python3 tools/flasher.py
```

It prints the port, image, and size and asks for confirmation before writing anything.
Useful options:

| Option | Effect |
| --- | --- |
| `--list` | list serial ports (marks the one that looks like the board) and exit |
| `--probe` | identify the chip over USB (read-only) and exit |
| `--port <PORT>` | flash a specific port instead of auto-detecting |
| `--keep-config` | reinstall the firmware but **preserve** saved WiFi/host/timezone/drives |
| `--yes` | skip the confirmation prompt |

> By default the script performs a **full erase**, clearing saved settings (WiFi
> credentials, host name, timezone, mounted drives) for a clean factory install — pass
> `--keep-config` to keep them.

> After a full erase, the radio's stored RF calibration is gone, so the first WiFi enable
> and the next boot or two show one-time PHY calibration warnings (`failed to load RF
> calibration data (0x1102) ... full calibration`, then `saving new calibration data ...
> mode(2)`/`mode(0)`). This is expected, not a fault — the chip recalibrates and re-saves,
> and it takes about **two full reboots** for the saved calibration to settle, after which
> the warnings stop. See
> [Initial Setup → Connect to WiFi](Initial-Setup#3-connect-to-wifi-optional).

If auto-detect can't find the board, plug it in (some boards need you to hold **BOOT**
while connecting), run `--list` to see the ports, and pass the right one with `--port`.

### Espressif Flash Download Tool (Windows)

1. Download
   [`ota/merged.bin`](https://github.com/deltecent/fdc-sds-pio/raw/master/ota/merged.bin).
2. Launch the [Espressif Flash Download Tool](https://www.espressif.com/en/support/download/other-tools),
   choose **ChipType: ESP32**, **WorkMode: Develop**, **LoadMode: UART**.
3. Add one row, tick its checkbox, select `merged.bin`, and set the offset to **`0x0`**.
4. Select your **COM port** and set **SPEED** to `921600`.
5. Press **START**.

### esptool directly (manual fallback, any platform)

If you would rather not use the bundled script — or already have esptool installed
(`pip install esptool`) — flash the merged image yourself:

```
esptool.py --chip esp32 --port <PORT> --baud 921600 write_flash 0x0 merged.bin
```

After flashing, connect at 115200 baud, press ENTER, and you should see the banner and
the `FDC-SDS-ESP32>` prompt. Continue with **[Initial Setup](Initial-Setup)**.

## Building from source (PlatformIO)

This firmware is built with **PlatformIO** on the native **Espressif ESP-IDF**
toolchain (no Arduino core).

1. Install [PlatformIO](https://platformio.org/) (the CLI, or the VS Code extension).
   On macOS: `brew install platformio`.
2. Clone and build:

   ```
   git clone https://github.com/deltecent/fdc-sds-pio.git
   cd fdc-sds-pio
   pio run                        # build
   pio run -t upload              # flash over USB
   pio device monitor -b 115200   # serial console
   ```

The target board is the DOIT ESP32 DEVKIT V1 (4 MB flash); PlatformIO installs the
toolchain and framework automatically on the first build.

### Partition layout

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

### Flashing build artifacts manually

If you need to flash the artifacts yourself (for example after erasing the flash), they
are under `.pio/build/<env>/` after a `pio run`:

```
esptool.py --chip esp32 --port <PORT> --baud 921600 write_flash \
  0x1000  .pio/build/<env>/bootloader.bin \
  0x8000  .pio/build/<env>/partitions.bin \
  0x10000 .pio/build/<env>/firmware.bin
```

In most cases `pio run -t upload` is simpler and does the same thing.

### Regenerating the `ota/` payload

The files under `ota/` (`firmware.bin` and `merged.bin`) are the published
update/install payload. Rebuild them both from one build with:

```
tools/build-ota.sh
```

This keeps the two files in sync, and `pio test -e native` fails if the version
embedded in the committed binaries ever drifts from `include/version.h`.

## Migrating from the Arduino firmware

If your board is running the original
[fdc-sds-esp32](https://github.com/deltecent/fdc-sds-esp32) **Arduino** firmware, you
**cannot** switch to this firmware with either firmware's `update` command. An update
command only writes an application image into an OTA slot — it never rewrites the
bootloader or the partition table, and this firmware uses a **different partition table**
and **different NVS format** than the Arduino build:

| | Arduino app slots | This firmware |
| --- | --- | --- |
| app0 (ota_0) | `0x10000`, 0x140000 (1.25 MB) | `0x10000`, 0x1E0000 (1.875 MB) |
| app1 (ota_1) | `0x150000`, 0x140000 | `0x1F0000`, 0x1E0000 |
| other | `spiffs`, `coredump` | none (SD is the storage) |

So the switch is a **one-time USB flash** that installs the new bootloader, partition
table, and app together. **Erase the flash first** to clear the old Arduino
configuration from NVS (the merged image carries no NVS partition, so it won't clear it
for you).

Easiest — the [bundled flasher](#bundled-flasher-script-recommended-any-platform),
which erases by default:

```
python3 tools/flasher.py
```

Or the prebuilt image with the Flash Download Tool (Windows): press **ERASE**, then
flash
[`ota/merged.bin`](https://github.com/deltecent/fdc-sds-pio/raw/master/ota/merged.bin)
at **`0x0`** (see [above](#installing-a-prebuilt-image-no-toolchain)).

With esptool directly:

```
esptool.py --chip esp32 --port <PORT> erase_flash
esptool.py --chip esp32 --port <PORT> --baud 921600 write_flash 0x0 merged.bin
```

Or from source: `pio run -t erase` then `pio run -t upload`.

Then reconnect at 115200 baud — you should see the new banner and prompt. Reconfigure
WiFi, host name, timezone, and drives, then `save`. From here on, all updates use the
in-place `update local` / `update ota`; the USB flash is only for this one-time move.

## Notes

- Because the two app slots are independent, an in-place update that fails to download
  or verify never overwrites the firmware you are running.
- The version reported by `update` and in the boot banner comes from `version.txt`
  (ESP-IDF `PROJECT_VER`), which is stamped into every firmware image's descriptor
  (`esp_app_desc_t`) at build time. `update` reads the version straight out of the image
  — the staged SD file, or the repo download — so there is no separate version marker to
  keep in sync. Host-side tests (`pio test -e native`) guard `version.txt` against
  `include/version.h`, and the committed `ota/` binaries against both.
