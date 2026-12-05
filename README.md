# PC Control

Control your Windows PC from your phone over the same Wi-Fi network. No app to install on the phone, just open a web page.

PC Control runs quietly in the system tray and serves a clean, dark, mobile-first web interface you can open from any browser on your local network.

> **Version 0.1**

## Features

- **Volume & media**: volume slider, mute, play/pause, previous/next track
- **YouTube remote**: search YouTube from your phone, tap a result and it plays on your PC. Includes controls for seek ±10s, fullscreen, captions and next video
- **Power**: lock, sleep, restart and shutdown (with confirmation), plus a shutdown timer (15/30/60 minutes or custom)
- **Live status**: CPU and RAM usage with live mini charts
- **Shortcuts**: Alt+Tab and Show Desktop
- **PIN protection**: keypad login, so other people on the same network can't control your PC
- **System tray app**: no console window, just a tray icon
- **Settings page** (accessible only from the PC itself):
  - QR code to connect your phone instantly
  - Change PIN
  - Run on Windows startup

## Requirements

- Windows 10 / 11
- PC and phone connected to the **same Wi-Fi / local network**

## Installation

### Option 1: EXE (recommended)

No Python needed.

1. Download `PCControl.exe` from the [Releases](../../releases) page.
2. Put it in any folder you like (e.g. `C:\Apps\PCControl\`).
3. Double-click `PCControl.exe`.
4. The settings page opens in your browser on first run. **Change the default PIN (`1234`).**
5. Scan the QR code with your phone camera and log in with your PIN.

> Windows SmartScreen or Defender may warn about an unknown app, since the EXE is not code-signed. Click **More info → Run anyway**.

### Option 2: Run from source (BAT)

1. Install [Python 3.12+](https://www.python.org/downloads/). Check **"Add Python to PATH"** during installation.
2. Clone or download this repository.
3. Open Command Prompt in the project folder and install the dependencies:
   ```
   pip install fastapi uvicorn pycaw comtypes psutil yt-dlp pyautogui pystray pillow qrcode
   ```
4. Double-click `run.bat`. The app starts in the system tray without a console window.
5. Change the default PIN on the settings page, then scan the QR code with your phone.

#### Build your own EXE

Double-click `build.bat`. It installs the dependencies plus PyInstaller and outputs `dist\PCControl.exe`.

## Usage

| Action | How |
|---|---|
| Open settings & QR code | Left-click the tray icon |
| Tray menu (address, startup, exit) | Right-click the tray icon |
| Connect from phone | Scan the QR code, or open `http://<your-pc-ip>:8000` |

When Windows Firewall asks for permission on first run, allow access on **Private networks**. Make sure your Wi-Fi is set to **Private**, not Public.

## Configuration

`config.json` is created next to the app on first run:

```json
{
  "pin": "1234",
  "port": 8000
}
```

- `pin`: 4–8 digits (easier to change from the settings page)
- `port`: change this if port 8000 is already in use, then restart the app

Errors are written to `pccontrol.log` in the same folder.

## Notes

- YouTube controls such as seek, fullscreen, captions and next video send keyboard shortcuts, so the YouTube browser window must be active on the PC. Play/pause works globally.
- Each video you play opens in a new browser tab.
- The settings page only works from the PC itself (`127.0.0.1`), so the PIN can't be viewed or changed from another device.
- Designed for trusted home networks only. Do not expose the port to the internet.

## Built with

[FastAPI](https://fastapi.tiangolo.com/) · [Uvicorn](https://www.uvicorn.org/) · [pycaw](https://github.com/AndreMiras/pycaw) · [psutil](https://github.com/giampaolo/psutil) · [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [PyAutoGUI](https://github.com/asweigart/pyautogui) · [pystray](https://github.com/moses-palmer/pystray) · [qrcode](https://github.com/lincolnloop/python-qrcode) · [PyInstaller](https://pyinstaller.org/)

## License

MIT
