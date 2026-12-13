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
- [Building](#building)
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
| **Survey** | Live map of Wi-Fi APs, BLE devices and cell towers with GPS positions. A heads-up panel shows the session timer, distance, GPS accuracy and live counts. |
| **Hunt** | Pick a device and walk toward it. A gauge shows the signal strength and a zone (Hot, Warm, Cool or Cold). Optional beeps get faster as the signal gets stronger, and vibration is available too. |
| **Intelligence** | Flags Bluetooth trackers that stay with you over distance and time, plus rogue or spoofed access points. Every finding has a one-tap **Hunt it** action. |
| **Watchlist** | Sends a notification when a device you're watching comes into range. |
| **History** | Past sessions grouped by day, each with a heatmap and a track view. |
| **Offline maps** | Download map tiles for an area ahead of time so the map works without a data connection. |
| **Linux engine** *(optional, root)* | Installs a Debian chroot that adds monitor-mode capture of client devices and probe requests. Without root, the app uses standard Android APIs only. |
| **Link** | A local HTTP server (port 8777) for the Windows viewer. It's off by default, and each new computer has to be approved on the phone. |

### Windows viewer

| | |
| --- | --- |
| **Live map** | The running survey on a large map, with a stats rail and the latest alert. |
| **Devices** | Searchable device table with a details panel and **Map** and **Hunt** actions. |
| **Hunt** | Follow a target's signal from the PC. |
| **Analysis, Signals, Sessions** | Review and compare saved surveys. |
| **Connection** | USB (adb), Wi-Fi or Bluetooth. |

### Web server *(optional)*

[`web/`](web/) contains **Wardrive Atlas**, a PHP and MySQL server that the app can upload surveys to for long-term storage and analysis. Setup is in [`web/README.md`](web/README.md).

## Requirements

| To | You need |
| --- | --- |
| Run the Android app | Android 7.0 or later (API 24). Root only for the Linux engine. |
| Build the Android app | JDK 21 and the Android SDK (compile SDK 37). Gradle 8.13 comes with the wrapper. |
| Run the Windows viewer | Windows 10 version 1809 or later, with the [WebView2 runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (already part of Windows 11). |
| Build the Windows viewer | .NET 10 SDK |

## Building

### Android

1. Create `local.properties` in the project root. This file isn't committed.

   ```properties
   sdk.dir=C\:\\Users\\you\\AppData\\Local\\Android\\Sdk

   # Optional API keys
   opencellid.key=YOUR_OPENCELLID_KEY   # cell tower locations
   mapbox.token=YOUR_MAPBOX_TOKEN       # Mapbox tiles (OpenStreetMap is used without it)

   # Optional release signing
   release.storeFile=C:/path/to/release.keystore
   release.storePassword=...
   release.keyAlias=...
   release.keyPassword=...
   ```

   Signing can also come from the `STRYKER_RELEASE_STORE_FILE`, `STRYKER_RELEASE_STORE_PASSWORD`, `STRYKER_RELEASE_KEY_ALIAS` and `STRYKER_RELEASE_KEY_PASSWORD` environment variables or `-P` properties.

2. Build the release APK:

   ```powershell
   .\gradlew.bat assembleRelease
   ```

   `build-wardrive-release.cmd` runs the same build and picks up JDK 21 from `%USERPROFILE%\.jdks` if it's there. The APK is written to `build\outputs\apk\release\Wardrive-release.apk`. Without signing details, the APK is unsigned.

3. Install it:

   ```powershell
   adb install -r build\outputs\apk\release\Wardrive-release.apk
   ```

### Windows

```powershell
# Build
dotnet build windows\WindowsViewer\WindowsViewer.csproj -c Release

# Self-contained single-file release in dist\windows\
dotnet publish windows\WindowsViewer\WindowsViewer.csproj -c Release -r win-x64 `
  --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true `
  -o dist\windows
```

When you share the viewer, ship `WardriveViewer.exe` together with `map.html`; the map won't load without it.

## Connecting the Windows viewer

1. On the phone, open **Tools**, tap **Wardrive Link** and turn on **Enable link**.
2. Start `WardriveViewer.exe`. It connects in this order:
   - **USB:** turn on USB debugging. The viewer sets up `adb` port forwarding itself, so `adb` must be on your `PATH`.
   - **Bluetooth:** pair the phone with the PC first.
   - **Wi-Fi:** the phone and PC must be on the same network. As a last resort, the viewer scans the local subnet for the phone.
3. Tap **Allow** in the notification that appears on the phone.

The viewer reads survey data and can start, pause or stop a survey and set a hunt target. Everything stays on your local network.

## Exports

From **History**, a session can be exported as:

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
│   └── wardrive/                    Survey, hunt, intelligence, link server, exports
├── src/main/res/                    Layouts, strings, themes
├── src/test/                        Unit tests
├── windows/WindowsViewer/           Windows viewer (WPF, .NET 10, WebView2 map)
├── web/                             Wardrive Atlas server (PHP + MySQL)
├── docs/                            Design mockups
└── build-wardrive-release.cmd       Signed release build
```

## Legal

Survey only networks and devices you're allowed to. Laws on capturing radio signals vary by country, and monitor-mode capture may need permission where you live. You are responsible for how you use this tool.

## License

[GPL-3.0](LICENSE)
