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
| **Survey** | Live map of Wi-Fi APs, BLE devices and cell towers with GPS positions. A one-line status bar shows the session timer, distance, GPS accuracy and live counts. The device list has signal bars and one-tap type filters with counts. |
| **Drive Mode** | A landscape dashboard for a car mount: huge counts, a heading-up map and one big Stop button. New alerts turn the screen red and are spoken aloud. Open it with the car button next to Start. |
| **Hunt** | Flags Bluetooth trackers that stay with you over distance and time, plus rogue or spoofed access points, each with a one-tap **Hunt it** action. Hunting shows a gauge with the signal strength and a zone (Hot, Warm, Cool or Cold), with optional beeps that speed up as you get closer, and vibration. |
| **Watchlist** | Sends a notification when a device you're watching comes into range. |
| **Sessions** | Past sessions grouped by day, each with a heatmap and a track view you can replay. |
| **Settings** | What to collect, scan timing, alerts and geofence, hardware, export and the Windows link. |
| **Offline maps** | Download map tiles for an area ahead of time so the map works without a data connection. |
| **Linux engine** *(optional, root)* | Installs a Debian chroot that adds monitor-mode capture of client devices and probe requests. Without root, the app uses standard Android APIs only. |
| **Link** | A local HTTP server (port 8777) for the Windows viewer. It's off by default, and each new computer has to be approved on the phone. |

### Windows viewer

| | |
| --- | --- |
| **Live map** | The running survey on a large map, with a stats rail and the latest alert. The device list is a drawer under the map (Ctrl+D). |
| **Drive dashboard** | Full-screen tiles for a laptop on the passenger seat or a second monitor (F11). New alerts turn the alert tile red and are spoken aloud. |
| **Devices** | Searchable device table with signal bars, a details panel and **Map** and **Hunt** actions. |
| **Hunt** | Follow a target's signal from the PC, and show the estimated position with its uncertainty ring on the map. |
| **Sessions** | Saved surveys with a **Replay track** button that plays the GPS track on the map. |
| **Signals, Analysis** | Every AP ever recorded, with a timeline of the sessions it was heard in, plus security and channel analysis. |
| **Settings** | Connection (USB, Wi-Fi or Bluetooth) and a watchlist editor that syncs with the phone. |

### Web server *(optional)*

[`web/`](web/) contains **Wardrive Atlas**, a PHP and MySQL server that the app can upload surveys to for long-term storage and analysis. Setup is in [`web/README.md`](web/README.md).

## Requirements

| To | You need |
| --- | --- |
| Run the Android app | Android 7.0 or later (API 24). Root only for the Linux engine. |
| Run the Windows viewer | Windows 10 version 1809 or later, with the [WebView2 runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (already part of Windows 11). |

## Download

Get the latest build from [Releases](https://github.com/Gl33ch3r/Wardrive/releases/latest):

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
