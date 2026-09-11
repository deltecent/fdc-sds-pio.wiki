This page walks you from an unconfigured board to a working disk server.

## 1. Install the microSD card

Disk images and other files live on a FAT-formatted microSD card. Before powering on
the board, insert the card into the slot located under the ESP32 USB connector.

Sample disk images and batch files are in the [`SDCARD/`](https://github.com/deltecent/fdc-sds-pio/tree/master/SDCARD)
directory of the repository — copy them to the root of the card.

## 2. Access the command line

Connect the ESP32's USB port to your computer. Using a terminal program — `TeraTerm`
on Windows, `Serial` or `screen` on macOS, or `pio device monitor -b 115200` — open
the serial port at **115200** baud. Press **ENTER** and you should see the prompt:

```
ESP32 FDC+ Serial Disk Server 1.0.2

FDC-SDS-ESP32>
```

`FDC-SDS-ESP32` is the default host name and also the command prompt. Type `?` (or
`help`) for a list of commands.

> **macOS note:** if the console floods with a repeating fragment of the last log
> line when you connect after the board has already booted, that is a bug in Apple's
> built-in CP210x driver (`AppleUSBSLCOM`), **not** the firmware. Press any key, or
> use `pio device monitor`, to clear it. Details and an Apple bug-report template are
> in [`docs/macos-serial-flood.md`](https://github.com/deltecent/fdc-sds-pio/blob/master/docs/macos-serial-flood.md).

## 3. Connect to WiFi (optional)

Connecting to WiFi lets you reach the command line over the network (Telnet/`nc`) and
manage files over FTP or TNFS. Once configured, the board only needs power — it no longer
has to be tethered to your computer. Set the SSID and password:

```
FDC-SDS-ESP32> ssid MyNetwork
SSID set to MyNetwork
* FDC-SDS-ESP32> pass MySecret
* FDC-SDS-ESP32> wifi on
```

The leading `*` in the prompt means the configuration has unsaved changes.

> **After flashing, you'll see one-time PHY/RF calibration warnings.** The first time you
> enable WiFi the log shows:
>
> ```
> W (266366) phy_init: failed to load RF calibration data (0x1102), falling back to full calibration
> W (266436) phy_init: saving new calibration data because of checksum failure, mode(2)
> ```
>
> and on the next boot or two, a shorter one:
>
> ```
> W (1615) phy_init: saving new calibration data because of checksum failure, mode(0)
> ```
>
> These are **normal and expected, not a fault.** A full-erase flash clears the radio's
> stored RF calibration, so the chip recalibrates and re-saves it — and the freshly
> written data fails its own checksum for a boot or two while it stabilizes. In practice
> it takes about **two full reboots** after flashing for the warnings to stop; WiFi works
> normally the whole time. (`0x1102` just means "no calibration stored yet"; `mode(2)` is
> a full calibration, `mode(0)` a partial one.)

Check the connection at any time with `wifi`:

```
FDC-SDS-ESP32> wifi
WiFi:  enabled
SSID:  MyNetwork
State: connected  IP 192.168.1.50
AP:    a1:b2:c3:d4:e5:f6  RSSI -55 dBm
```

`AP:` is the MAC of the access point it associated with. If several access points share
one SSID, the board connects to the strongest — see
**[Networking → Multiple access points](Networking#multiple-access-points-mesh--same-ssid)**.

Once connected, the device advertises itself over mDNS as `<hostname>.local` —
`FDC-SDS-ESP32.local` by default, or whatever you set with the `hostname` command — and
syncs its clock over NTP. See **[Networking](Networking)** for the network console, FTP,
remote (TNFS) images, and setting a custom host name.

## 4. Connect to the FDC+

Connect the board's serial port (DTE) to the FDC+ serial port (DCE) with a
**straight-through** RS-232 cable — no null-modem cable or adapter. Verify the FDC+ is
configured to use the Serial Drive Server and note its baud rate.

Set the board's baud rate to match the FDC+ with the `baud` command (403200 is the
FDC+ high-speed rate and the default):

```
* FDC-SDS-ESP32> baud 403200
```

Power on your S-100 system. The blue LED should begin flashing, indicating valid data
is arriving from the FDC+. If it does not flash, re-check the baud rate and the cable.
The `stats` command shows link diagnostics:

```
FDC-SDS-ESP32> stats
FDC+ link: 403200 baud
  STAT      386
  READ      0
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
  last      (none)
```

## 5. Mount disk images

Mount images onto virtual drives 0–3, then list the mount table:

```
* FDC-SDS-ESP32> mount 0 cpm22b23-56k.dsk
drive 0: cpm22b23-56k.dsk (337664 bytes)
* FDC-SDS-ESP32> mount 1 games.dsk
drive 1: games.dsk (337664 bytes)
* FDC-SDS-ESP32> mount
0: cpm22b23-56k.dsk (337664 bytes)
1: games.dsk (337664 bytes)
2: (empty)
3: (empty)
```

You can also mount a remote image directly over TNFS — see **[Networking](Networking)**:

```
* FDC-SDS-ESP32> mount 2 tnfs://myserver/cpm3.dsk
```

## 6. Save the configuration

`save` writes the current settings to NVS so they reload at the next boot — baud rate,
WiFi credentials, host name, FTP credentials, timezone, and the four mounted drives:

```
* FDC-SDS-ESP32> save
configuration saved
FDC-SDS-ESP32>
```

The `*` disappears from the prompt once the configuration is saved.

Your disk server is now ready for use.
