The command line is reachable two ways, both sharing the same command set:

- **Serial** — USB / UART0 at 115200 baud (`pio device monitor -b 115200`).
- **Network** — a minimal Telnet server on port 23 once WiFi is up
  (`telnet FDC-SDS-ESP32.local`). It negotiates character mode with server-side echo,
  so typing and backspace work. `nc FDC-SDS-ESP32.local 23` also works (its own local
  echo, no line editing).

Commands accept **unique prefixes** — `ver` runs `version`, `loop` runs `loopback` —
and the aliases shown below. The prompt is the host name; a leading `* ` means the
configuration has unsaved edits. Run `save` to persist changes to NVS.

Type `help` for the command list (alphabetical), or `help <command>` — the `?` alias
works too, so `? mount` is the same — for one command's full help: what it does, its
usage, and its valid arguments, including the baud rates, log levels, and timezones each
accepts. You never have to guess an argument; `help` lists the valid values. (Entering an
invalid argument still prints a short `usage:` line.)

## Command list

| Command | Alias | Parameters | Description |
| --- | --- | --- | --- |
| `help` | `?` | `[command]` | List commands, or show full help for one command |
| `version` | &nbsp; | &nbsp; | Show the firmware version |
| `baud` | &nbsp; | `[rate]` | Show / set the baud rate of the FDC+ serial link — not the USB console (the FDC+ S-100 board must match; 403200 is the high-speed rate) |
| `dir` | `ls` | `[spec \| subdir \| tnfs://url]` | List SD files (e.g. `dir *.dsk`), a subdirectory (`dir cpm`), or a TNFS directory; sorted, folders first |
| `type` | `cat` | `<file>` | Print a text file |
| `copy` | `cp` | `<src> <dst>` | Copy a file (SD ↔ SD, or to/from `tnfs://`; `<src>` may also be an `http(s)://` URL) |
| `rename` | `mv` | `<old> <new>` | Rename a file, or move it between directories |
| `delete` | `rm` | `<file>` | Delete a file from the SD card |
| `mkdir` | `md` | `<dir>` | Create a directory on the SD card |
| `rmdir` | `rd` | `<dir>` | Remove an empty directory from the SD card |
| `mount` | &nbsp; | `[<drive> <file\|tnfs://url>]` | Show the mount table, or mount an image on drive 0–3 |
| `unmount` | `umount` | `<drive>` | Unmount drive 0–3 |
| `dump` | &nbsp; | `[drive [track [len]]]` | Hex-dump a track buffer |
| `exec` | `run` | `<file>` | Run a batch file of commands |
| `stats` | &nbsp; | &nbsp; | Show FDC+ link statistics |
| `clear` | &nbsp; | &nbsp; | Zero the FDC+ statistics |
| `diag` | &nbsp; | &nbsp; | Print a full status report (version, config, WiFi, SD, drives, stats) to copy into a support email |
| `loopback` | `lb` | &nbsp; | FDC+ serial loopback self-test |
| `wifi` | &nbsp; | `[on\|off]` | Show WiFi status, or enable / disable WiFi |
| `ssid` | &nbsp; | `[ssid]` | Show / set the WiFi SSID |
| `pass` | &nbsp; | `<password>` | Set the WiFi password |
| `hostname` | &nbsp; | `<name>` | Set the device / host name (also the prompt and mDNS name) |
| `ftpuser` | &nbsp; | `<user>` | Set the FTP username |
| `ftppass` | &nbsp; | `<pass>` | Set the FTP password |
| `telnetd` | &nbsp; | `[on\|off]` | Show / enable / disable the Telnet console (:23); applies after `save` + `reboot` |
| `ftpd` | &nbsp; | `[on\|off]` | Show / enable / disable the FTP server (:21); applies after `save` + `reboot` |
| `tnfsd` | &nbsp; | `[on\|off]` | Show / enable / disable the TNFS file server (UDP :16384); applies after `save` + `reboot` |
| `time` | `date` | &nbsp; | Show the current time (set over NTP when WiFi is up) |
| `tz` | &nbsp; | `[zone]` | Show / set the timezone (`help tz` lists the US zones) |
| `update` | &nbsp; | `[local\|ota]` | Firmware update status, or install from SD / network |
| `log` | &nbsp; | `[level]` | Show / set the console log level |
| `save` | `write` | &nbsp; | Persist the configuration to NVS |
| `wipe` | &nbsp; | &nbsp; | Erase NVS and reload the compiled-in defaults |
| `logout` | `exit` | &nbsp; | Disconnect a network client |
| `reboot` | &nbsp; | &nbsp; | Clean shutdown and restart |

## Configuration and persistence

Edits stay in RAM (the `* ` prompt marks unsaved changes) until you run `save`, which
writes them to NVS. Saved settings reload on the next boot: the FDC+ baud rate, WiFi
credentials, host name, FTP credentials, timezone, OTA repository, and the four mounted
drives. `wipe` erases the NVS namespace and returns everything to the compiled-in
defaults.

## Batch files

If you type a command that is not one of the built-ins above, the firmware looks for a
matching batch file on the SD card. `<name>` is tried as given and then with a `.bat`
suffix, so typing `cpm3` runs `cpm3.bat` and `basic/basic5` runs `basic/basic5.bat`.
`exec <name>` (alias `run`) does the same explicitly, which is mainly useful for a batch
file whose name has no `.bat` extension. Blank lines are skipped; lines beginning with
`#` are echoed as comments.

If `/autoexec.bat` exists it runs once at boot — after the drives saved in NVS are
mounted and before the first prompt — which makes it a convenient place to mount a
disk set.

**A batch runs from its own folder.** `basic/basic5` runs the file, and while it
runs, bare names inside it resolve relative to the batch's directory — so `basic5.bat`
in `basic/` mounts an image sitting next to it with just `mount 0 "Disk BASIC 5.0.dsk"`
(no `basic/` prefix). That makes a
disk-set folder **self-contained and relocatable**: drop `basic/` anywhere on the card
and its batch still works, no paths to edit. Nested batches stack (an inner batch
resolves under its parent's folder), and a `mount` made inside a batch is stored
root-relative, so it re-mounts correctly at boot. A batch can't climb out of its folder
(`..` is rejected), and the **interactive prompt always runs at the SD root** — there is
no `cd`; a working directory exists only while a batch is running.

```
# cpm3.bat — mount a CP/M 3 disk set
mount 0 cpm3_v1.0_56K_disk1.dsk
mount 1 cpm3_v1.0_56k_disk2.dsk
mount 2 cpm3_v1.0_56k_build.dsk
umount 3
```

Running it — each line of the batch file is echoed as it runs, followed by that
command's own output:

```
FDC-SDS-ESP32> cpm3
# cpm3.bat — mount a CP/M 3 disk set
mount 0 cpm3_v1.0_56K_disk1.dsk
drive 0: cpm3_v1.0_56K_disk1.dsk (337664 bytes)
mount 1 cpm3_v1.0_56k_disk2.dsk
drive 1: cpm3_v1.0_56k_disk2.dsk (337664 bytes)
mount 2 cpm3_v1.0_56k_build.dsk
drive 2: cpm3_v1.0_56k_build.dsk (337664 bytes)
umount 3
drive 3 unmounted
```

## Command examples

The prompt below is the default host name; a leading `* ` (omitted here) would mean
there are unsaved changes.

### General

`help` — list every command (alphabetically) with a one-line summary:

```
FDC-SDS-ESP32> help
Commands:
  baud             Show or set the FDC+ link speed
  clear            Reset FDC+ statistics to zero
  copy/cp          Copy a file (SD/TNFS, or HTTP src)
  ...
  wifi             Show WiFi status, or turn it on/off
  wipe             Erase saved settings; restore defaults

Type 'help <command>' for full help on one command.
```

`help <command>` (or the `?` alias) shows that command's full help — a description, its
usage, and its valid arguments. For commands with a fixed set of values, that set is
listed, so you never have to enter a bad argument to discover the valid ones:

```
FDC-SDS-ESP32> help baud
baud - Show or set the FDC+ link speed

Sets the speed of the serial link to the FDC+ board - not this USB console,
which is unaffected. The FDC+ S-100 board must be set to the same rate or the
two cannot talk. A new rate applies immediately; run 'save' to keep it across
reboots.
usage: baud [<rate>]        (with no rate, shows the current speed)
valid rates: 9600 19200 38400 57600 76800 115200 230400 403200 460800
```

`version` — show the firmware version:

```
FDC-SDS-ESP32> version
ESP32 FDC+ Serial Disk Server 1.0.2
```

`reboot` — clean shutdown and restart:

```
FDC-SDS-ESP32> reboot
Rebooting...
```

`logout` (alias `exit`) — disconnect a network (Telnet) client:

```
FDC-SDS-ESP32> logout
Goodbye
```

It only applies to network sessions; on the USB serial console it does nothing (and
`Ctrl-D` is likewise ignored there):

```
FDC-SDS-ESP32> logout
logout applies only to network sessions
```

### Files and storage

`dir` (alias `ls`) — list SD files, optionally with a wildcard. Entries are sorted with
subdirectories first (each shown with a trailing `/`), then files, in case-insensitive
alphabetical order, under a header naming the directory:

```
FDC-SDS-ESP32> dir
Directory of /
     <DIR>  cpm/
     <DIR>  games/
        43  autoexec.bat
    337664  cpm22b23-56k.dsk
2 file(s), 2 dir(s), 337707 bytes
FDC-SDS-ESP32> dir *.dsk
Directory of /
    337664  cpm22b23-56k.dsk
1 file(s), 337664 bytes
```

`dir tnfs://<host>/<path>` — list a directory on a TNFS server (a trailing `/` marks a
subdirectory):

```
FDC-SDS-ESP32> dir tnfs://myserver/disks
  cpm3.dsk
  games.dsk
  archive/
3 item(s)
```

`type` (alias `cat`) — print a text file:

```
FDC-SDS-ESP32> type autoexec.bat
mount 0 cpm22b23-56k.dsk
mount 1 games.dsk
```

`copy` (alias `cp`) — copy a file. Each endpoint may be an SD-card name or a `tnfs://`
URL, so this also transfers to or from a TNFS server. The **source** may additionally be
an `http://` or `https://` URL, to pull an image straight from a web server (source only
— HTTP has no upload path; `https://` is verified against the bundled CA roots):

```
FDC-SDS-ESP32> copy tnfs://myserver/disks/cpm3.dsk cpm3.dsk
copied 337664 bytes
FDC-SDS-ESP32> copy https://deramp.com/.../CPM22-8MBS-56K.DSK cpm22.dsk
copied 8978432 bytes
```

A web pull streams to end-of-file (a GET can't seek), so the byte count is whatever the
server sends; redirects are followed. Requires WiFi to be connected.

`rename` (alias `mv`) and `delete` (alias `rm`). `rename` also **moves** a file when the
destination is in another directory:

```
FDC-SDS-ESP32> rename games.dsk games.old
renamed games.dsk -> games.old
FDC-SDS-ESP32> mv games.old archive/games.old
renamed games.old -> archive/games.old
FDC-SDS-ESP32> delete archive/games.old
deleted archive/games.old
```

#### Subdirectories

The SD card can be organized into folders. Every command that takes a filename accepts a
path into a subdirectory — `mount 0 cpm/disk1.dsk`, `type docs/readme.txt`,
`copy a.dsk backup/a.dsk` — resolved against the card root. Paths stay inside the root: a
leading `/`, a `\` separator, and any `..` parent reference are rejected.

`mkdir` (alias `md`) creates a directory and `rmdir` (alias `rd`) removes an empty one:

```
FDC-SDS-ESP32> mkdir cpm
created cpm
FDC-SDS-ESP32> copy cpm22b23-56k.dsk cpm/cpm22b23-56k.dsk
copied 337664 bytes
FDC-SDS-ESP32> dir cpm
Directory of /cpm
    337664  cpm22b23-56k.dsk
1 file(s), 337664 bytes
FDC-SDS-ESP32> rmdir cpm
cpm: directory not empty
```

At the **interactive prompt there is no "current directory"** — filenames are resolved
from the card root, so a subdirectory path is spelled out in full each time, and there is
no `cd` command. The one exception is a **running batch file**, which runs from its own
folder: bare names inside it resolve relative to the batch's directory, so a disk-set
folder is self-contained and relocatable. See [Batch files](#batch-files) above.

### Drives

`mount` — with no arguments, show the mount table; with a drive and file, mount an
image (a local file or a `tnfs://` URL):

```
FDC-SDS-ESP32> mount
0: cpm22b23-56k.dsk (337664 bytes)
1: (empty)
2: (empty)
3: (empty)
FDC-SDS-ESP32> mount 1 games.dsk
drive 1: games.dsk (337664 bytes)
```

`unmount` (alias `umount`) — free a drive:

```
FDC-SDS-ESP32> unmount 1
drive 1 unmounted
```

`dump [drive [track [len]]]` — hex-dump a track buffer. With no arguments it shows the
current buffer; given a drive it reads that track first. Defaults are drive 0, track 0,
and **256 bytes**. For example, `dump 0` on a CP/M disk shows the boot track:

```
FDC-SDS-ESP32> dump 0
drive 0 track 0, 256 bytes:
00000000: 80 00 01 f3 31 00 b1 3e 80 d3 08 3e 00 d3 08 db  ....1..>...>....
00000010: 08 e6 08 c2 04 00 3e 04 d3 09 db 08 e6 02 c2 17  ......>.........
00000020: 00 db 08 e6 40 ca 2c 00 3e 02 d3 09 c3 17 00 01  ....@.,.>.......
00000030: 03 3d 21 00 b1 af 32 e5 00 22 e7 00 79 32 e6 00  .=!...2.."..y2..
00000040: c5 cd 58 00 c1 c2 00 00 05 ca 00 c7 0c 3e 20 91  ..X..........> .
00000050: c2 36 00 4f 3a e5 00 3c c3 33 00 cd 71 00 21 e6  .6.O:..<.3..q.!.
00000060: 00 56 14 1e 04 2a e7 00 06 80 1a 77 23 13 05 c2  .V...*.....w#...
00000070: 67 00 fb c9 3a e5 00 21 e4 00 be c8 77 da 81 00  g...:..!....w...
00000080: 3e 01 d3 ff 8d 00 00 00 00 80 00 01 09 21 00 20  >............!. 
00000090: 74 25 c2 84 00 1e 20 cd a3 00 7e b7 ca 8b 00 e5  t%.... ...~.....
000000a0: 23 cd b0 00 e1 c2 8b 00 af 77 1d c2 8b 00 c9 db  #........w......
000000b0: 09 1f da a3 00 e6 1f 67 24 2e 00 c9 e5 01 85 01  .......g$.......
000000c0: db 08 b7 fa b4 00 db 0a 77 80 47 23 0d ca ce 00  ........w.G#....
000000d0: db 0a 77 80 47 23 0d c2 b4 00 2b 96 96 2b 46 e1  ..w.G#....+..+F.
000000e0: 04 c0 4e 91 23 96 23 96 c0 3a e5 00 f6 80 b9 c9  ..N.#.#..:......
000000f0: ff 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00  ................
```

Read a specific track and length with `dump <drive> <track> <len>`, e.g.
`dump 0 1 4096`.

### FDC+ link and diagnostics

`baud` — show or set the FDC+ link rate (must match the FDC+):

```
FDC-SDS-ESP32> baud
baud 403200
FDC-SDS-ESP32> baud 460800
baud set to 460800 (applies to FDC+ link)
```

An unsupported rate lists the valid ones:

```
FDC-SDS-ESP32> baud 12345
unsupported baud; use one of:
  9600 19200 38400 57600 76800 115200 230400 403200 460800
```

`stats` — show FDC+ link counters; `clear` zeroes them:

```
FDC-SDS-ESP32> stats
FDC+ link: 403200 baud
  STAT      386
  READ      42
  WRIT      0
  rd-retry  0
  not-rdy   0
  cmd-csum  0     (bad command header from FDC)
  data-csum 0     (bad WRIT track data from FDC)
  cmd-tmo   0     (command header truncated)
  data-tmo  0     (WRIT track data incomplete)
  fifo-ovf  0     (RX overflow: bytes lost, ISR starved)
  frame-err 0     (RX framing: baud / electrical)
  unknown   0
  last      STAT sel=0 map=0x0003
FDC-SDS-ESP32> clear
statistics cleared
```

The counters name **where** in a transaction a fault happened. The board is a passive
responder — it only ever validates bytes the FDC sends *to* it — so a checksum or
timeout counter tells you which direction and which stage failed:

| Field | Meaning |
| --- | --- |
| <code>FDC+&nbsp;link</code> | The baud rate currently programmed on the FDC+ serial link. |
| `STAT` | `STAT` commands answered (the FDC polls this continuously to read the drive-mount bitmap). |
| `READ` | `READ` commands that returned track data. |
| `WRIT` | `WRIT` commands accepted — write data received and the `WSTA` acknowledgement sent. |
| <code>rd&#8209;retry</code> | A `READ` that repeated the previous drive/track. The FDC re-reads when it rejects our response (bad CRC on its end, or a timeout); it sends no error packet, so this repeat is the only signal that a `READ` failed on the FDC side. |
| <code>not&#8209;rdy</code> | `READ`/`WRIT` addressed to an unmounted or out-of-range drive (or a write that failed to the SD card). |
| <code>cmd&#8209;csum</code> | A 10-byte command **header** from the FDC failed its checksum — the command packet was corrupted on the wire. |
| <code>data&#8209;csum</code> | A `WRIT` **track payload** from the FDC failed its checksum — the write data was corrupted on the wire. The board answers `WSTA` code 2. |
| <code>cmd&#8209;tmo</code> | A command header started but the full 10 bytes never arrived (truncated header). |
| <code>data&#8209;tmo</code> | A `WRIT` track payload (or its trailing checksum) never fully arrived. |
| <code>fifo&#8209;ovf</code> | The UART's hardware RX FIFO (or the driver ring) overflowed — bytes were **lost** because the receive interrupt was starved (a scheduling problem). This is the hardware mechanism *behind* a `csum`/`tmo`. |
| <code>frame&#8209;err</code> | The UART flagged a **framing error** — a start/stop bit landed wrong, so a byte was mis-sampled. This points at a **baud mismatch or an electrical/noise** problem, not software. |
| `unknown` | Unrecognized 4-byte command mnemonics on the link. |
| `last` | The most recent FDC operation and its outcome, e.g. `STAT sel=0 map=0x0003` or `READ d0 t1 len4096 ok`. |

A steadily climbing `STAT` with the blue LED flashing means the link is healthy. When
`cmd-csum`/`data-csum` (corrupted bytes) or `cmd-tmo`/`data-tmo` (missing bytes) climb,
the two hardware counters say *why*: **`frame-err`** means the bits are being sampled
wrong — a baud mismatch or electrical/grounding/noise problem (try a lower baud, e.g.
`baud 230400`, and check wiring); **`fifo-ovf`** means bytes were dropped because the
receive interrupt was starved. Rising `rd-retry` means the FDC keeps re-reading — it is
rejecting the data the board sends (often the board out-running a slow host on `READ`).
`loopback` (jumper FDC+ TX↔RX) isolates the board's own UART from the cable and host.

`loopback` (alias `lb`) — serial self-test (jumper FDC+ TX↔RX first):

```
FDC-SDS-ESP32> loopback
loopback: jumper FDC+ TX<->RX, sending 256-byte pattern...
loopback OK: 256/256 bytes matched
```

`diag` — print one self-contained status report. It gathers everything the individual
commands show — firmware and hardware, the saved (NVS) configuration, WiFi, the SD card
and whether an `autoexec.bat` is present, the mount table, and the FDC+ counters — into a
single block meant to be **copied out of the console and pasted into a support email**. It
changes nothing, and never prints a password (only whether one is set):

```
FDC-SDS-ESP32> diag
==== FDC+ Serial Disk Server diagnostics ====
Firmware:  ESP32 FDC+ Serial Disk Server 1.0.2
ESP-IDF:   5.4.0
Chip:      ESP32 rev v3.1, 2 core(s)
MAC:       a1:b2:c3:d4:e5:f6
Uptime:    0d 01:23:45
Free heap: 94636 bytes (min 91692 since boot)
Last boot: power-on
Time:      Wed 2026-09-09 14:32:07 PDT

-- Configuration (NVS) --
Saved:     yes
Hostname:  FDC-SDS-ESP32
FDC+ baud: 403200
Log level: warn
Timezone:  PST8PDT
FTP user:  fdc (password set)
Services:  telnetd on, ftpd on, tnfsd on
OTA repo:  deltecent/fdc-sds-pio

-- WiFi --
WiFi:      enabled
SSID:      MyNetwork (password set)
State:     connected  IP 192.168.1.50
AP:        a1:b2:c3:d4:e5:f6  RSSI -55 dBm
mDNS:      FDC-SDS-ESP32.local

-- SD card --
SD card:   present
autoexec.bat: none

-- Drives --
0: cpm22b23-56k.dsk (337664 bytes)
1: (empty)
2: (empty)
3: (empty)

-- FDC+ link --
Link:      403200 baud
STAT 386  READ 42  WRIT 0  rd-retry 0  not-rdy 0  unknown 0
cmd-csum 0  data-csum 0  cmd-tmo 0  data-tmo 0  fifo-ovf 0  frame-err 0
Last op:   STAT sel=0 map=0x0001
==== end diagnostics ====
```

A few lines are worth knowing when you read a report:

- **`Last boot`** is why the board last reset — `power-on`, `software (reboot/update)`
  after a `reboot` or firmware update, or `brownout (power dip)` / `panic / exception` if
  something went wrong.
- **`Saved: NO - unsaved changes`** means the person edited settings but never ran `save`,
  so what you see will not survive a reboot.
- **`SSID ... (password set)`** and **`FTP user ... (password set)`** confirm a credential
  is stored without revealing it; `unset` means it is blank.

### WiFi and network

`wifi` — status, or `wifi on` / `wifi off`:

```
FDC-SDS-ESP32> wifi
WiFi:  enabled
SSID:  MyNetwork
State: connected  IP 192.168.1.50  RSSI -55 dBm
```

`ssid` and `pass` — WiFi credentials (`ssid` with no argument shows the current SSID):

```
FDC-SDS-ESP32> ssid MyNetwork
SSID set to MyNetwork
FDC-SDS-ESP32> pass MySecret
WiFi password set
```

`hostname` — show or set the device name (also the prompt and mDNS/FTP name):

```
FDC-SDS-ESP32> hostname altair-disk
hostname set to altair-disk
```

`ftpuser` and `ftppass` — FTP credentials (apply on the next connection after `save`):

```
FDC-SDS-ESP32> ftpuser patrick
FTP username set to patrick (save; applies on next connect)
FDC-SDS-ESP32> ftppass hunter2
FTP password set (save; applies on next connect)
```

`telnetd`, `ftpd`, and `tnfsd` — enable or disable each network service on its own. With
no argument each reports its state; `on` / `off` changes it. None of these services use a
password, so turning off the ones you don't need is worthwhile on public or untrusted
WiFi. The change is saved with `save` and takes effect on the next `reboot`:

```
FDC-SDS-ESP32> tnfsd
TNFS server is enabled
FDC-SDS-ESP32> ftpd off
FTP server disabled (save, then reboot to apply)
FDC-SDS-ESP32> telnetd off
Telnet console disabled (save, then reboot to apply)
```

### Time

`time` (alias `date`) — show the clock (set over NTP when WiFi is up):

```
FDC-SDS-ESP32> time
Wed 2026-09-09 14:32:07 PDT
```

`tz` — show or set the timezone; `help tz` lists the built-in zones (or pass a raw POSIX
TZ string):

```
FDC-SDS-ESP32> help tz
tz - Show or set the timezone

Used by 'time'. Accepts a US zone name (listed below) or a raw POSIX TZ
string. A change applies immediately.
usage: tz [<zone>]          (with no zone, shows the current setting)
zones (name -> POSIX TZ):
  UTC       UTC0
  Eastern   EST5EDT
  Central   CST6CDT
  Mountain  MST7MDT
  Arizona   MST7
  Pacific   PST8PDT
  Alaska    AKST9AKDT
  Hawaii    HST10
FDC-SDS-ESP32> tz Pacific
timezone set to PST8PDT
```

### Firmware and configuration

`update` — firmware status, or `update local` / `update ota` to install (see
**[Firmware](Firmware)**):

```
FDC-SDS-ESP32> update
running:  1.0.2
local:    /firmware.bin  (1184912 bytes, v1.0.3)
ota:      deltecent/fdc-sds-pio -> 1.0.3  (newer)
install with 'update local' (SD) or 'update ota' (network)
```

`update local` / `update ota` install the image regardless of its version — newer,
older, or the same — so an intentional rollback or re-flash is never refused.

`log` — show or set the console log level:

```
FDC-SDS-ESP32> log
log level: warn
FDC-SDS-ESP32> log info
log level set to info (save to persist)
```

`exec` (alias `run`) — run a batch file (see **Batch files** above):

```
FDC-SDS-ESP32> exec cpm3
```

`save` (alias `write`), `wipe` — persist or reset the configuration:

```
FDC-SDS-ESP32> save
configuration saved
FDC-SDS-ESP32> wipe
NVS erased; defaults restored
```
