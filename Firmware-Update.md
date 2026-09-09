The disk server can update its own firmware from a `firmware.bin` on the SD card, or
over the network from a GitHub repository. The ESP32 carries **two application slots**
(a dual-OTA partition table), so a failed or interrupted update always leaves the
running firmware intact and bootable.

## Checking status

Run `update` with no arguments to report the running version and every available
source. It installs nothing:

```
FDC-SDS-ESP32> update
running:  1.0.1
local:    /firmware.bin  (1310720 bytes, v1.0.1)
ota:      deltecent/fdc-sds-pio -> 1.0.1  (up to date)
install with 'update local' (SD) or 'update ota' (network)
```

- **running** — the version currently executing.
- **local** — a `/firmware.bin` staged on the SD card, if present (with its embedded
  version when it can be read).
- **ota** — the version offered by the configured repository (only queried when WiFi
  is connected).

## Update from the SD card

Copy a new `firmware.bin` to the root of the SD card (over FTP, or on your computer),
then:

```
FDC-SDS-ESP32> update local
```

The image is written into the standby slot and the device reboots into it. This works
without WiFi.

## Update over the network

`update ota` fetches `ota/version.txt` from the configured repository and, if it is
newer than the running build, streams `ota/firmware.bin` over HTTPS and reboots into
it:

```
FDC-SDS-ESP32> update ota
```

The repository defaults to **`deltecent/fdc-sds-pio`**. If the repository is already at
the running version, `update ota` reports "already up to date" and does nothing.

## Notes

- Because the two slots are independent, an update that fails to download or verify
  never overwrites the firmware you are running.
- The version reported by `update` and in the boot banner comes from `version.txt` in
  the project; the OTA version gate compares against `include/version.h`. A repository
  build keeps these in sync (a host-side test guards against drift).
