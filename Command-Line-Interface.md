The command line is reachable two ways, both sharing the same command set:

- **Serial** — USB / UART0 at 115200 baud (`pio device monitor -b 115200`).
- **Network** — raw TCP on port 23 once WiFi is up (`nc FDC-SDS-ESP32.local 23`).
  `telnet` also works; stray IAC bytes are dropped (this is **not** a Telnet server).

Commands accept **unique prefixes** — `ver` runs `version`, `loop` runs `loopback` —
and the aliases shown below. The prompt is the host name; a leading `* ` means the
configuration has unsaved edits. Run `save` to persist changes to NVS.

## Command list

| Command | Alias | Parameters | Description |
| --- | --- | --- | --- |
| `help` | `?` | `[command]` | List commands, or show help for one command |
| `version` | &nbsp; | &nbsp; | Show the firmware version |
| `baud` | &nbsp; | `[rate]` | Show / set the FDC+ link baud rate (must match the FDC+; 403200 is the high-speed rate) |
| `dir` | `ls` | `[spec \| tnfs://url]` | List files on the SD card (e.g. `dir *.dsk`) or a TNFS directory |
| `type` | `cat` | `<file>` | Print a text file |
| `copy` | `cp` | `<src> <dst>` | Copy a file (SD ↔ SD, or to/from `tnfs://`) |
| `rename` | `mv` | `<old> <new>` | Rename a file on the SD card |
| `delete` | `rm` | `<file>` | Delete a file from the SD card |
| `mount` | &nbsp; | `[<drive> <file\|tnfs://url>]` | Show the mount table, or mount an image on drive 0–3 |
| `unmount` | `umount` | `<drive>` | Unmount drive 0–3 |
| `dump` | &nbsp; | `[drive [track [len]]]` | Hex-dump a track buffer |
| `exec` | `run` | `<file>` | Run a batch file of commands |
| `stats` | &nbsp; | &nbsp; | Show FDC+ link statistics |
| `clear` | &nbsp; | &nbsp; | Zero the FDC+ statistics |
| `loopback` | `lb` | &nbsp; | FDC+ serial loopback self-test |
| `wifi` | &nbsp; | `[on\|off]` | Show WiFi status, or enable / disable WiFi |
| `ssid` | &nbsp; | `[ssid]` | Show / set the WiFi SSID |
| `pass` | &nbsp; | `<password>` | Set the WiFi password |
| `hostname` | &nbsp; | `<name>` | Set the device / host name (also the prompt and mDNS name) |
| `ftpuser` | &nbsp; | `<user>` | Set the FTP username |
| `ftppass` | &nbsp; | `<pass>` | Set the FTP password |
| `time` | `date` | &nbsp; | Show the current time (set over NTP when WiFi is up) |
| `tz` | &nbsp; | `[zone]` | Show / set the timezone (`tz ?` lists US zones) |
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
suffix, so typing `cpm3` runs `cpm3.bat`. `exec <name>` (alias `run`) does the same
explicitly. Blank lines are skipped; lines beginning with `#` are echoed as comments.

If `/autoexec.bat` exists it runs once at boot — after the drives saved in NVS are
mounted and before the first prompt — which makes it a convenient place to mount a
disk set.

```
# cpm3.bat — mount a CP/M 3 disk set
mount 0 cpm3_v1.0_56K_disk1.dsk
mount 1 cpm3_v1.0_56k_disk2.dsk
mount 2 cpm3_v1.0_56k_build.dsk
umount 3
```

Running it:

```
FDC-SDS-ESP32> cpm3
drive 0: cpm3_v1.0_56K_disk1.dsk
drive 1: cpm3_v1.0_56k_disk2.dsk
drive 2: cpm3_v1.0_56k_build.dsk
drive 3: unmounted
```
