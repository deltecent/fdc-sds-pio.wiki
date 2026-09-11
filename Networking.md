Connecting the board to WiFi unlocks the network console, FTP and TNFS file transfer,
NTP time, and remote disk images over TNFS. All of it is optional — the server works
fully over USB serial alone, and each network service can be turned off on its own.

## WiFi (station mode)

The board joins your existing WiFi network as a client (station mode); it does not run
an access point. Set credentials, enable WiFi, then save:

```
FDC-SDS-ESP32> ssid MyNetwork
SSID set to MyNetwork
* FDC-SDS-ESP32> pass MySecret
* FDC-SDS-ESP32> wifi on
* FDC-SDS-ESP32> save
```

Check status at any time:

```
FDC-SDS-ESP32> wifi
WiFi:  enabled
SSID:  MyNetwork
State: connected  IP 192.168.1.50
AP:    a1:b2:c3:d4:e5:f6  RSSI -55 dBm
```

`wifi off` disables the radio; `wifi on` re-enables it. On the `AP:` line, the MAC is
the BSSID of the access point the board is currently associated with, and `RSSI` is its
signal strength in dBm (closer to zero is stronger; roughly −30 excellent, −67 solid,
below −80 marginal).

> **RSSI wanders even when nothing moves.** A 10–15 dB swing between successive `wifi`
> readings is normal — it reflects multipath, interference on the 2.4 GHz band, and the
> access point's own transmit variation, not a fault. The value shown is the last one
> the radio measured.

## Multiple access points (mesh / same SSID)

If several access points in your building broadcast the **same SSID** — a mesh system,
or separate APs sharing one network name — the board picks the **strongest** one when
it connects. At every connect it scans all channels and associates with the AP that has
the best signal, rather than the first one it happens to hear. The `AP:` line in `wifi`
shows which one it chose; compare that MAC against your APs to confirm.

That choice is made **only at connect time** (boot, or `wifi on` after `wifi off`). The
board is a plain station with no fast-roaming (802.11k/v/r): once associated it stays on
that AP until the link actually drops, even if a closer AP would now be stronger. It
does not hand off on its own. To force a fresh pick — for instance after moving the
board, or to steer it onto a specific nearby AP — cycle the radio:

```
FDC-SDS-ESP32> wifi off
FDC-SDS-ESP32> wifi on
```

It will rescan and reconnect to whichever AP is strongest at that moment, and `AP:`
will update to match.

Because the choice is based on a single scan, it can occasionally miss the nearest AP
and land on a weaker one — you'll notice an unexpectedly low RSSI. This is most likely
right after a fresh flash, while the radio's RF calibration is still settling (see
**[Initial Setup → Connect to WiFi](Initial-Setup#3-connect-to-wifi-optional)**). Just
cycle `wifi off` / `wifi on` again; the next scan usually picks the nearest AP.

> On the 2.4 GHz band the other same-SSID APs are usually on the same or overlapping
> channels, so their traffic shows up as co-channel interference. This is a common
> reason RSSI looks lower or bounces more in a multi-AP house than a single-AP one — the
> link is still fine.

## mDNS

Once connected, the device advertises itself over mDNS as **`<hostname>.local`**
(default `FDC-SDS-ESP32.local`), so you can reach it by name without knowing its IP.
Change the name with `hostname` — it updates the prompt, the mDNS name, and the FTP
hostname together:

```
* FDC-SDS-ESP32> hostname altair-disk
hostname set to altair-disk
```

## Network console

The command line is served on **port 23** by a minimal Telnet server. Connect with
`telnet` or `nc`:

```
telnet FDC-SDS-ESP32.local
```

On connect it negotiates character-at-a-time mode with server-side echo, so typing and
backspace editing work normally over `telnet`. `nc FDC-SDS-ESP32.local 23` also works:
it skips negotiation, so it relies on its own local echo (no double echo) and just
lacks the server-driven line editing a `telnet` client gets. Use `logout` (or `exit`)
to disconnect a network session; the USB serial console is always available.

## Time and timezone

When WiFi is up, the clock is set automatically over NTP. Show it with `time` (alias
`date`):

```
FDC-SDS-ESP32> time
Wed 2026-09-09 14:32:07 PDT
```

Set your timezone with `tz`. `help tz` lists the built-in US zones (and their POSIX `TZ`
strings); you can also pass a raw POSIX `TZ` string:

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

The timezone is saved with `save` and restored at boot. Before NTP has synced (or with
WiFi off) `time` reports that the clock is not yet set.

## FTP server

With WiFi up, an FTP server runs on port 21 so you can upload `.dsk` images straight to
the SD card. It uses **passive (PASV) mode** for data transfers. The default login is
**`fdc` / `fdc`**; change it with `ftpuser` and `ftppass` (the new credentials apply
after `save` and a reconnect):

```
* FDC-SDS-ESP32> ftpuser patrick
* FDC-SDS-ESP32> ftppass hunter2
* FDC-SDS-ESP32> save
```

Ordinary FTP clients work out of the box with no special configuration — for example
`ncftp`, the command-line `ftp`, `lftp`, or a web browser:

```
ncftp -u fdc -p fdc FDC-SDS-ESP32.local
```

> **One session at a time.** The server handles a single client session — one control
> connection and one data transfer at a time. That is exactly how normal clients
> already behave, so you do not need to change anything. It only matters for clients
> configured to open *multiple parallel connections* to speed up transfers: the extra
> connections gain nothing here and may stall. If a client misbehaves, limit it to one
> connection (in FileZilla, Site Manager → Transfer Settings → *Limit number of
> simultaneous connections* → **1**; in WinSCP, set *Maximal number of transfers* to
> **1**).

In **FileZilla**, open Site Manager → **Transfer Settings**, check *Limit number of
simultaneous connections*, and set *Maximum number of connections* to **1**:

![FileZilla — limit simultaneous connections to 1](images/ftp-filezilla-connections.png)

In **WinSCP**, open Preferences → Transfer → **Background**, set *Maximal number of
transfers at the same time* to **1**, and clear *Use multiple connections for single
transfer*:

![WinSCP — maximal number of transfers set to 1](images/ftp-winscp-transfers.png)

## TNFS file server

Alongside FTP, the board also runs a **read/write TNFS file server** on **UDP port
16384**, serving the same SD card. It's a lighter-weight way to move `.dsk` images on and
off the card than a full FTP client — useful from scripts or a small command-line tool.
It is advertised over mDNS (`_tnfs._udp`) and needs nothing configured; it starts
automatically when WiFi comes up (unless disabled — see
[Turning services on and off](#turning-services-on-and-off) below).

> **Don't confuse this with the [TNFS client](#remote-disk-images-over-tnfs) below.** The
> *server* here lets a TNFS client on your computer read and write the board's SD card.
> The *client* (`mount tnfs://…`, `copy tnfs://…`, `dir tnfs://…`) is the board reaching
> *out* to a TNFS server elsewhere to serve a disk image. They are independent.

Any TNFS client works. A convenient pair of Python tools from this project:

- **[de-tnfs](https://github.com/deltecent/de-tnfs)** — a TNFS client, to browse and
  transfer files to/from the board's card.
- **[de-tnfsd](https://github.com/deltecent/de-tnfsd)** — a TNFS server for your
  computer, which the board's TNFS *client* can `mount` / `copy` from.

```
$ tnfsls tnfs://FDC-SDS-ESP32.local/
$ tnfscp game.dsk tnfs://FDC-SDS-ESP32.local/game.dsk     # upload to the card
$ tnfscp tnfs://FDC-SDS-ESP32.local/cpm3.dsk cpm3.dsk     # download from the card
```

> **No password.** The TNFS server has no authentication — anyone who can reach the board
> on UDP 16384 can read and write the card. On a public or untrusted network, turn it off
> with `tnfsd off` (see below).

## Remote disk images over TNFS

Instead of copying images to the SD card, you can serve them directly from a
[TNFS](https://github.com/FujiNetWIFI/spectranet/blob/master/tnfs/tnfs-protocol.md)
server on your network. Mount a remote image by URL:

```
* FDC-SDS-ESP32> mount 2 tnfs://myserver/disks/cpm3.dsk
drive 2: tnfs://myserver/disks/cpm3.dsk (337664 bytes)
```

A remote mount is saved like any other drive and re-opens automatically when WiFi
reconnects after a reboot. If WiFi is down when you mount it, the drive is deferred:

```
* FDC-SDS-ESP32> mount 2 tnfs://myserver/disks/cpm3.dsk
drive 2: tnfs://myserver/disks/cpm3.dsk (will mount when WiFi connects)
```

You can also browse a TNFS directory and copy files between TNFS and the SD card:

```
FDC-SDS-ESP32> dir tnfs://myserver/disks
FDC-SDS-ESP32> copy tnfs://myserver/disks/cpm3.dsk cpm3.dsk
```

`copy` also accepts an `http://` or `https://` URL as its **source**, so you can pull an
image straight from a web server (source only — HTTP has no upload path). `https://` is
verified against the bundled CA roots, and redirects are followed:

```
FDC-SDS-ESP32> copy https://deramp.com/.../CPM22-8MBS-56K.DSK cpm22.dsk
copied 8978432 bytes
```

## Turning services on and off

The three network services each enable or disable independently, and all three are **on
by default**:

| Command | Service | Port |
| --- | --- | --- |
| `telnetd` | Telnet console | TCP 23 |
| `ftpd` | FTP server | TCP 21 |
| `tnfsd` | TNFS file server | UDP 16384 |

With no argument each shows its state; `on` / `off` changes it. The change is saved with
`save` and **takes effect on the next `reboot`** (each service is started once at boot):

```
* FDC-SDS-ESP32> tnfsd off
TNFS server disabled (save, then reboot to apply)
* FDC-SDS-ESP32> save
* FDC-SDS-ESP32> reboot
```

**None of these services use a password** — anyone who can reach the board can use them.
On a public or untrusted network, turn off the ones you don't need (or disable WiFi
entirely with `wifi off`). A disabled service is also dropped from the mDNS
advertisement, so it isn't discoverable. The serial (USB) console is always available
regardless of these settings.
