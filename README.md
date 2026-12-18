# Wardrive

Wireless survey tool for Android, with a companion viewer for Windows.

Wardrive maps the Wi-Fi access points, Bluetooth devices and cell towers around you as you move. It can lead you to a single device by signal strength, and it warns you when a tracker seems to be following you or when an access point looks suspicious. The Windows viewer connects to the phone and shows the same data live on a desktop screen.

<p align="center">
  <img src="docs/screenshots/android-survey.png" width="200" alt="Survey map">
  &nbsp;
  <img src="docs/screenshots/android-intelligence.png" width="200" alt="Intelligence">
  &nbsp;
  <img src="docs/screenshots/android-tools.png" width="200" alt="Tools">
</p>

## Contents

- [Screenshots](#screenshots)
- [Features](#features)
- [Requirements](#requirements)
- [Download](#download)
- [Connecting the Windows viewer](#connecting-the-windows-viewer)
- [Updates](#updates)
- [Exports](#exports)
- [Project layout](#project-layout)
- [Legal](#legal)
- [License](#license)

## Screenshots

### Android

| Survey | Intelligence | History | Tools |
| :---: | :---: | :---: | :---: |
| <img src="docs/screenshots/android-survey.png" width="190" alt="Survey map with live counts"> | <img src="docs/screenshots/android-intelligence.png" width="190" alt="Intelligence feed"> | <img src="docs/screenshots/android-history.png" width="190" alt="Session history"> | <img src="docs/screenshots/android-tools.png" width="190" alt="Tools"> |

### Windows viewer

**Live map**

![Windows viewer live map](docs/screenshots/windows-live-map.png)

**Sessions**

![Windows viewer sessions](docs/screenshots/windows-sessions.png)

## Features

### Android

| | |
| --- | --- |
| **Survey** | A dark topo map with contour lines, a compass strip with your MGRS grid reference, and devices as map symbols (■ AP, ◆ BLE, ○ client, ◇ probe, ▲ cell). The list shows signal bars, bearing and distance, one-tap type filters with counts, and a nearest-first sort. |
| **Coverage hexes** | Devices binned into ground hexagons (40–300 m) coloured by how many were found there. |
| **Drive Mode** | A landscape dashboard for a car mount: huge counts, a heading-up topo map with hexes, one big Stop button. New alerts turn the screen red and are spoken aloud. |
| **Hunt** | Trackers and rogue access points, each with **Hunt it**. Hunting shows a proximity gauge, a compass dial pointing at the estimated position with an uncertainty wedge, a distance range, and optional beeps and vibration. |
| **Watchlist** | Sends a notification when a device you're watching comes into range. |
| **Sessions** | Past sessions with hex-coverage thumbnails, track replay with a new-devices-per-minute histogram, and access-point history timelines. |
| **External GPS** | Use a paired Bluetooth GPS receiver (NMEA over SPP) instead of the phone's GPS. |
| **Offline maps** | Save map tiles for an area, framed on a grid with references at the corners. |
| **Updates** | Checks GitHub for a newer release, shows what's new, then downloads and verifies the APK. |
| **Linux engine** *(optional, root)* | Installs a Debian chroot that adds monitor-mode capture of client devices and probe requests. Without root, the app uses standard Android APIs only. |
| **Link** | A local HTTP server (port 8777) for the Windows viewer. It's off by default, and each new computer has to be approved on the phone. |

### Windows viewer

| | |
| --- | --- |
| **Live map** | The running survey on a topo map with map symbols, a compass strip, coverage hexes and a stats rail. The device list is a drawer under the map (Ctrl+D). |
| **Drive dashboard** | Full-screen tiles and a heading-up map for a laptop or second monitor (F11). The map works offline. New alerts are spoken aloud. |
| **Devices** | Searchable device table with signal bars, bearing and distance, a details panel and **Map** and **Hunt** actions. |
| **Hunt** | Follow a target's signal from the PC, with a bearing dial and the estimated position on the map. |
| **Sessions** | Saved surveys with hex-coverage thumbnails, a coverage map, a new-devices histogram and track replay. |
| **Signals, Analysis** | Every AP ever recorded with an offline map inset and a session timeline, plus security posture, encryption mix, busiest cell and channel load. |
| **Settings** | Connection (USB, Wi-Fi or Bluetooth), map options, a watchlist editor that syncs with the phone, and update checks. |

### Web server *(optional)*

[`web/`](web/) contains **Wardrive Atlas**, a PHP and MySQL server that the app can upload surveys to for long-term storage and analysis. Setup is in [`web/README.md`](web/README.md).

## Requirements

| To | You need |
| --- | --- |
| Run the Android app | Android 7.0 or later (API 24). Root only for the Linux engine. |
| Run the Windows viewer | Windows 10 version 1809 or later, with the [WebView2 runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (already part of Windows 11). |

## Download

Get the latest build from [Releases](https://github.com/Gl33ch3r/Wardrive/releases/latest). From 1.2 on, both apps check for updates themselves and offer to install them.

- **Android:** `Wardrive-<version>.apk`. Install it on the phone, or run `adb install -r Wardrive-<version>.apk`.
- **Windows:** `WardriveViewer-<version>-win-x64.exe`. Download and run it. It's a single file and needs no .NET install.

## Connecting the Windows viewer

1. On the phone, open **Settings**, tap **Wardrive Link** and turn on **Enable link**.
2. Start `WardriveViewer.exe`. It connects in this order:
   - **USB:** turn on USB debugging. The viewer sets up `adb` port forwarding itself, so `adb` must be on your `PATH`.
   - **Bluetooth:** pair the phone with the PC first.
   - **Wi-Fi:** the phone and PC must be on the same network. As a last resort, the viewer scans the local subnet for the phone.
3. Tap **Allow** in the notification that appears on the phone.

The viewer reads survey data and can start, pause or stop a survey and set a hunt target. Everything stays on your local network. Session replay and the AP timeline need Wardrive 1.1 or later on the phone.

## Updates

Both apps read [`update.json`](update.json) in this repository to find the newest release. It lists the version, release notes and, for each app, the download URL, size and SHA-256. A download whose hash doesn't match is discarded.

- **Android:** a popup offers the update; Android asks once for permission to install updates from Wardrive.
- **Windows:** a popup offers the update; the viewer downloads the new exe, closes, swaps it in and restarts.

## Exports

From **Sessions**, a session can be exported as:

| File | Format | Opens in |
| --- | --- | --- |
| `wigle.csv` | WiGLE CSV 1.4 | [WiGLE](https://wigle.net) upload |
| `kismet.netxml` | Kismet NetXML | Kismet-compatible tools |
| `wardrive.kml` | KML (Wi-Fi) | Google Earth |
| `cellular.kml` | KML (cell towers) | Google Earth |
| `wardrive.geojson` | GeoJSON | QGIS, geojson.io, web maps |

## Project layout

```
.
├── src/main/java/ph/gon/wardrive/   Android app (Java)
│   └── wardrive/                    Survey, drive mode, hunt, link server, exports
├── src/main/res/                    Layouts, strings, themes
├── src/test/                        Unit tests
├── windows/WindowsViewer/           Windows viewer (WPF, .NET 10, WebView2 map)
├── web/                             Wardrive Atlas server (PHP + MySQL)
└── docs/                            Design mockups and screenshots
```

## Legal

Survey only networks and devices you're allowed to. Laws on capturing radio signals vary by country, and monitor-mode capture may need permission where you live. You are responsible for how you use this tool.

## License

[GPL-3.0](LICENSE)
