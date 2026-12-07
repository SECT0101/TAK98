# TAK98 – a TAK client for Windows 98

<p align="center"><img src="docs/logo.png" width="260" alt="TAK98 shield"></p>

[![Buy Me a Coffee](https://img.shields.io/badge/Buy_me_a_coffee-support-FFDD00?logo=buymeacoffee&logoColor=black)](https://www.buymeacoffee.com/sect0101)

**A TAK client for Windows 98.** One 640 KB program (it fits on a floppy), no installer, no runtimes. It runs on a Pentium II laptop with 64 MB of RAM and talks to ATAK, WinTAK and TAK Server over mesh, TLS and packet radio.

> Current version: 2.1.0

Also see [TAK XP](https://github.com/SECT0101/TAKXP) for Windows XP tablets and [DOS TAK](https://github.com/SECT0101/DOSTAK) for MS-DOS. All three talk to each other over mesh and packet radio.

## Screenshots

Taken on a CF-27 running Windows 98. Positions and contacts are demo data.

| USGS topo, range & bearing | USGS imagery | Night mode |
|---|---|---|
| ![USGS topo map with range and bearing](docs/screenshots/TAK98-day-topo.png) | ![USGS imagery map](docs/screenshots/TAK98-day-imagery.png) | ![Night mode](docs/screenshots/TAK98-night.png) |

## Features

- **Connections:** mesh (multicast SA, chat and direct messages, no server needed), TAK Server over **TLS 1.2 with client certificates** or plain TCP, and **packet radio** through a KISS TNC (amateur or government operation)
- **Gateway:** relays between the mesh, the server and the radio, so phones on a vehicle's Wi-Fi reach the TAK Server through one laptop
- **Maps:** USGS Topo, Imagery and Shaded Relief with a Hydrography overlay. Tiles are downloaded over HTTPS, kept on disk, and whole areas can be cached for offline use
- **Routing:** road directions online (OSRM) or offline from OpenStreetMap road data you download ahead of time (main roads for a whole state, all roads for chosen areas), off-road straight legs, and TAK routes sent and received. Turn-by-turn instructions, automatic rerouting, and map tiles saved along the route for offline use
- **Vehicle mode:** large touch buttons, follow me, track-up, red night mode, large speed and heading readout, navigation with turn arrows
- **TAK features:**
  - GeoChat (all rooms and direct), markers with iconsets, MIL-STD-2525-style frames
  - drawings (lines, areas, boxes, circles) sent and received, geofence alerts
  - 911 / In Contact / Ring The Bell alerts
  - range & bearing, range rings, breadcrumb trails
  - MGRS readout and "go to grid"
- **Channels:** turn your TAK Server channels (groups) on and off, and follow changes made elsewhere
- **Certificates:** enroll with a username and password (port 8446), a warning before your certificate expires, and advice when the server certificate does not match its address
- **Lists and alerts:** contacts and map items on separate tabs with columns you can move, resize, show and hide; map names all, auto (no overlaps) or off; a dark theme; and per-alert settings with your own WAV sounds
- **Data packages:** browse and download from the server, accept packages sent to you, and send your own (to the server or directly to mesh peers). KML/KMZ/CoT import
- **Field-ready:** sets the PC clock from GPS, a diagnostic log with crash reports, and an optional full CoT log for after-action review

## Requirements

| | |
|---|---|
| OS | Windows 98 / 98 SE / ME (also 95 + Winsock 2, NT4, 2000, XP) |
| CPU / RAM | Pentium II or better, 64 MB+ |
| GPS (optional) | NMEA 0183 on a serial port (4800/9600 baud) |
| Radio (optional) | KISS TNC on a second serial port |

## Quick start

1. Download `TAK98.EXE` from the latest release and copy it to a folder such as `C:\TAK98`.
2. Set the PC's date, time **and time zone**, or turn on *Set the PC clock from the GPS*.
3. Run it, open **File > Settings**, and set your callsign, team and role, then:
   - **Mesh:** tick *Mesh SA and chat*. Devices on the same LAN/Wi-Fi appear automatically.
   - **TAK Server:** tick *TAK Server*, enter host `tak.example.com`, port `8089`, tick *Use TLS*, and pick your PEM files under *Certificates*.

### Converting TAK certificates

TAK98 reads PEM files. Make them from your `.p12` files on any modern PC:

```
openssl pkcs12 -in truststore-root.p12 -nokeys -out ca.pem
openssl pkcs12 -in user.p12 -clcerts -nokeys -out client.pem
openssl pkcs12 -in user.p12 -nocerts -nodes -out client.key
```

The key is stored without a password. Give the laptop its own certificate that you can revoke, in a limited group.

## Packet radio

**File > Radio (TNC)** settings:

- **Amateur mode:** your callsign is the AX.25 source address on every frame, and nothing is encrypted.
- **Compact format:** short TAK98-to-TAK98 messages that a TAK98 gateway relays onto TAK.
- **Full CoT XML:** readable by any CoT-aware station, but several times larger.

## Repository layout

```
TAK98.EXE              # the program (same file as on the release)
src/                   # C source, Makefile and resources
├── main.c, map.c      # window, settings, contacts, chat; the map view
├── net98.c, conn.c    # mesh, TAK Server stream, TLS (BearSSL), HTTP
├── cot.c, pkg*.c      # CoT parsing; data packages and channels
├── route*.c, roaddl.c # online/offline routing and road-data download
├── ta.c               # built-in root certificates (Mozilla CA list)
├── art/               # icon and logo bitmaps
└── build_bearssl.sh   # builds the BearSSL library TAK98 links with
docs/
├── README.TXT         # the full user guide (also in the release zip)
├── licenses/          # BearSSL, stb_image and Mozilla CA license texts
├── screenshots/       # demo-data screenshots
├── logo.png           # the TAK98 logo
└── social-preview.png # link preview image
.github/
└── FUNDING.yml        # Buy Me a Coffee (Sponsor button)
```

## Building

TAK98 is cross-compiled with MinGW-w64 (i686):

```
cd src
python3 patch_bearssl_eku.py /path/to/BearSSL   # accept a critical EKU (needs mono)
sh build_bearssl.sh /path/to/BearSSL     # libbearssl98.a: no SSE/AES-NI/RDRAND
make BEARSSL=/path/to/BearSSL            # TAK98.EXE
```

The EXE links only to Windows 98 system DLLs, skips the C runtime start-up code, and uses no instructions newer than the Pentium Pro.

## Documentation

`docs/README.TXT` is the full user guide, the same file that ships next to the EXE. Third-party license texts are in `docs/licenses/`.

## Credits

- [BearSSL](https://bearssl.org/) by Thomas Pornin, MIT license
- [stb_image](https://github.com/nothings/stb) by Sean Barrett, public domain / MIT
- Root certificates: the [Mozilla CA list](https://wiki.mozilla.org/CA), MPL 2.0 (`docs/licenses/MOZILLA-CA.TXT`)
- Map data: U.S. Geological Survey, The National Map (public domain)
- Road data: © OpenStreetMap contributors, ODbL. Online directions: OSRM

## Legal

Use these programs only on networks and radio frequencies you own or are authorized to use, and follow your local radio rules (amateur operation: your callsign on every transmission, nothing encrypted). You are responsible for complying with all applicable laws and policies. This project is not affiliated with or endorsed by the TAK Product Center.

## License

[MIT](LICENSE) © 2026 SECT0101.
