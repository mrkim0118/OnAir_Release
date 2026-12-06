<p align="center">
  <img src="docs/icon.png" width="128" alt="OnAir icon">
</p>

<h1 align="center">OnAir</h1>

<p align="center">A compact, dark-themed screen recorder for Windows, written in native C++.</p>

<p align="center">Author: <b>Manggdy</b></p>

<p align="center"><b>English</b> | <a href="README.ko.md">한국어</a></p>

Pick an area with the red frame, press Record, and OnAir saves the screen and system audio to MP4 or WMV.

## Download

Get the latest release from the [Releases](https://github.com/mrkim0118/OnAir_Release/releases/latest) page:

- `OnAir-Setup-<version>.exe`: installer (installs to `C:\Program Files\OnAir` and adds Start menu and Desktop shortcuts)

## Features

- **One-click recording**: A single Record / Stop button with a live timer.
- **Capture area frame**: Drag the red frame by its handle to move it, or pull its edges to resize. Press `Esc` to hide it. **Full** captures every monitor at once.
- **Exact size input**: Double-click the size label to type the width and height in two number fields.
- **System audio**: Records what you hear (WASAPI loopback). The audio stays in sync with the video through silent passages.
- **Settings window**: Format, quality, frame rate and audio, saved automatically.
- **Multi-monitor aware**: The capture frame keeps its exact pixel size across monitors with different scaling. Areas larger than the encoder limit (4096×2304) are scaled down to fit.
- **Update check**: On launch, checks the latest GitHub release and asks whether to download and install the new version.

## Requirements

- Windows 10 or 11 (x64)

## Usage

### Setting the capture size

Double-click the size label (for example `1920 × 1080`) in the main window or on the red frame's handle. Two fields open: **[width] × [height]**. The `×` is fixed, and each field accepts digits only.

- `Tab`, or typing `x`, a space or a comma in the width field, moves to the height field, so typing `1920x1080` fills both.
- `Enter` applies, `Esc` cancels, and clicking elsewhere applies valid input.
- The top-left corner stays in place. The size is limited to 64 px minimum and to the full screen area at most, and the frame shifts if it would run off screen.
- An empty field beeps and keeps the editor open with that field selected.

### Settings

Open the settings window with the gear button. Changes are saved automatically.

| Option | Choices | Default |
|---|---|---|
| Format | MP4 (H.264 + AAC), WMV (WMV9 + WMA) | MP4 |
| Quality | Low / Standard / High / Max | High |
| Frame rate | 15 / 24 / 30 / 60 fps | 15 |
| System audio | On / Off | On |

## Data & Settings

| Data | Location |
|---|---|
| Recordings | `Videos\OnAir` (default) |
| Settings | `%LOCALAPPDATA%\OnAir\settings.ini` |

## Build from Source

Requires Visual Studio 2022 with the C++ desktop workload and a Windows 10/11 SDK.

### Build

Open OnAir.sln in Visual Studio and build `Release|x64`, or run:

```powershell
msbuild OnAir.sln /p:Configuration=Release /p:Platform=x64
```

The output is `OnAir\build\Release\OnAir.exe`.

### Release

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\Build-Installer.ps1
```

The script rebuilds `Release|x64`, signs `OnAir.exe` with the `CN=Manggdy` certificate, and builds `artifacts\installer\OnAir-Setup-<version>.exe` with [Inno Setup 6](https://jrsoftware.org/isinfo.php). Pass `-NoSign` to build without a certificate.

### Versioning

`OnAir/latest-version.txt` is the single source of the version number. The build compiles it into the app, and the publish script uses it for the release.

## Project Layout

| Path | Contents |
|---|---|
| `OnAir/` | Native Win32 app (the shipped product) |
| `OnAir.WinUI/` | Experimental WinUI 3 front-end (not part of the solution build) |
| `installer/OnAir.iss` | Inno Setup installer script |
| `scripts/Build-Installer.ps1` | Release build and installer packaging |
| `docs/` | README icon |

## Libraries

- [Inno Setup](https://jrsoftware.org/isinfo.php): installer
