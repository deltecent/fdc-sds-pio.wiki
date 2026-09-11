## Overview

The **ESP32 FDC+ Serial Disk Server** (`fdc-sds-pio`) is a self-contained serial
drive server compatible with the [FDC+ Enhanced Floppy Disk Controller](https://deramp.com/fdc_plus.html)
for the Altair 8800. It also works with any system that speaks the FDC+ serial
protocol without an FDC+, such as
[Serial CP/M](https://deramp.com/downloads/altair/software/8_inch_floppy/CPM/CPM%202.2/Serial%20Disk%20CPM%202.2%20(thru%2088-2SIO)/),
[Serial CP/M with 8 MB disks](https://deramp.com/downloads/altair/software/8_inch_floppy/CPM/CPM%202.2/Serial%20Disk%208Mb%20CPM%202.2%20(thru%2088-2SIO)/),
or [Serial FLEX](https://deramp.com/downloads/swtpc/software/FLEX/FLEX%20on%20MP-S%20(serial%20FLEX)/).

This firmware is a **from-scratch rewrite** of the original
[fdc-sds-esp32](https://github.com/deltecent/fdc-sds-esp32) Arduino project, built
with **PlatformIO** on the native **Espressif ESP-IDF** toolchain (no Arduino core).
It serves up to four disk images (drives 0–3) — each from a microSD card or from a
remote **TNFS** server over the network — to the FDC+ over a high-speed UART; from the
Altair's point of view, real Altair/Pertec drives appear attached.

### Highlights

- **Up to four drives** (0–3), each backed by a disk-image file on the microSD card
  or a remote image over **TNFS**.
- **FDC+ serial protocol** (`STAT` / `READ` / `WRIT`), all FDC+ port speeds; the
  high-speed rate is 403200 baud.
- **DOS-like command line** over USB serial and over the network (Telnet, port 23).
- **WiFi station mode** with mDNS (`<hostname>.local`), NTP time sync, an **FTP**
  server, and a read/write **TNFS** file server for transferring disk images to and from
  the SD card.
- **Network services turn off independently** — the Telnet console, FTP, and the TNFS
  server each enable/disable on their own (`telnetd` / `ftpd` / `tnfsd`); none use a
  password, so switch off what you don't need on public WiFi.
- **Firmware update** from the SD card *or* over the network (dual-OTA — a failed
  update never bricks the running firmware).
- **Batch files** and an `autoexec.bat` that runs at boot.
- All settings persist in non-volatile storage (**NVS**).

### Compared to the Arduino firmware

This firmware keeps the same FDC+ wire protocol, pin map, and DOS-like command style as the
original [Arduino `fdc-sds-esp32`](https://github.com/deltecent/fdc-sds-esp32) (which ended
at 0.25), so from the Altair's side it behaves the same. What changed is the foundation and
the feature set:

| Area | Arduino firmware (≤ 0.25) | This firmware |
| --- | --- | --- |
| Framework | Arduino IDE + esp32 core; SimpleCLI / ESP Telnet / SimpleFTPServer libraries | Native **ESP-IDF**, built with PlatformIO; no Arduino core or libraries |
| Execution | One cooperative `loop()` interleaving FDC, CLI, Telnet, FTP | **FreeRTOS tasks**; the FDC+ serial task is pinned to core 1 and isolated, so its ~1 s timing holds during WiFi / FTP / `copy` |
| Firmware update | `/update.bin` from the SD card only | `update local` (SD) **and** `update ota` (GitHub over HTTPS); **dual-OTA**, rollback-safe; version read from the image |
| First-time flashing | Build it in the Arduino IDE | Prebuilt **merged image** + bundled cross-platform **flasher** (Python, no toolchain), or `pio run` |
| Finding the board | IP address only | **mDNS** — `<hostname>.local` |
| Clock | NTP, UTC only | NTP with **timezone** support (`tz`) → correct local time |
| FTP login | Hardcoded `fdc` / `fdc` | **Configurable** (`ftpuser` / `ftppass`); WPA2 required when a password is set |
| Remote images | — | Mount & `copy` over **TNFS**; `copy` from an **`http(s)://`** URL |
| File transfer to the card | FTP only | FTP **and** a read/write **TNFS file server** (UDP :16384); each service toggles on its own (`telnetd` / `ftpd` / `tnfsd`) |
| SD layout | Flat root | **Subdirectories** (`mkdir` / `rmdir`, `dir` descends); self-contained, relocatable disk-set folders |
| Diagnostics | `stats` | `diag` status report; statistics **split by transaction source** |
| Code | `.ino` sketches, `int` offsets | Module split with headers, **32-bit** offsets / sizes |

Moving a board from the Arduino firmware to this one is a one-time USB flash (the partition
table and NVS format differ) — see
**[Firmware → Migrating from the Arduino firmware](Firmware#migrating-from-the-arduino-firmware)**.

### Hardware connectors

The board carries both DE-9 and IDC-14 serial connectors wired as **DTE** (the FDC+
is **DCE**), so it plugs straight into the FDC+ serial port with a **straight-through**
cable. Null-modem cables and adapters are *not* required and will not work.

### Getting started

- **[Initial Setup](Initial-Setup)** — microSD card, first console session, WiFi,
  connecting to the FDC+, and mounting disks.
- **[Command Line Interface](Command-Line-Interface)** — the full command reference
  and batch files.
- **[Networking](Networking)** — WiFi, network console, FTP, the TNFS file server,
  time/timezone, and remote images over TNFS.
- **[Firmware](Firmware)** — updating a running board, flashing a new/blank ESP32, and
  building from source.
- **[Assembly](Assembly)** — bill of materials and build notes.

### Source and specification

- Repository: <https://github.com/deltecent/fdc-sds-pio>
- `DESIGN.md` in the repository is the single source of truth for behavior.
- Protocol and hardware reference:
  <https://deramp.com/downloads/altair/hardware/fdc+/>
