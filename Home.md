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
- **DOS-like command line** over USB serial and over the network (raw TCP, port 23).
- **WiFi station mode** with mDNS (`<hostname>.local`), NTP time sync, and an **FTP**
  server for transferring disk images to and from the SD card.
- **Firmware update** from the SD card *or* over the network (dual-OTA — a failed
  update never bricks the running firmware).
- **Batch files** and an `autoexec.bat` that runs at boot.
- All settings persist in non-volatile storage (**NVS**).

### Hardware connectors

The board carries both DE-9 and IDC-14 serial connectors wired as **DTE** (the FDC+
is **DCE**), so it plugs straight into the FDC+ serial port with a **straight-through**
cable. Null-modem cables and adapters are *not* required and will not work.

### Getting started

- **[Initial Setup](Initial-Setup)** — microSD card, first console session, WiFi,
  connecting to the FDC+, and mounting disks.
- **[Command Line Interface](Command-Line-Interface)** — the full command reference
  and batch files.
- **[Networking](Networking)** — WiFi, network console, FTP, time/timezone, and
  remote images over TNFS.
- **[Firmware Update](Firmware-Update)** — updating from SD or over the network.
- **[Assembly](Assembly)** — bill of materials and build notes.
- **[Installing Firmware](Installing-Firmware)** — building and flashing from source.

### Source and specification

- Repository: <https://github.com/deltecent/fdc-sds-pio>
- `DESIGN.md` in the repository is the single source of truth for behavior.
- Protocol and hardware reference:
  <https://deramp.com/downloads/altair/hardware/fdc+/>
