# PC Control

Control your Windows PC from your phone over the same Wi-Fi network. Nothing to install on the phone: just open a web page.

PC Control runs quietly in the system tray and serves a clean, dark, mobile-first web interface you can open from any browser on your local network.

**[Download the latest release](../../releases/latest)** · **[What's new](../../releases)**

## Features

- **Volume & media**: volume slider, mute, play/pause, previous/next track
- **YouTube remote**: search YouTube from your phone, tap a result and it plays on your PC. Includes seek, fullscreen, captions and next-video controls
- **Trackpad & keyboard**: use your phone as a touchpad (tap, right click, scroll, drag) and type text to your PC
- **Power**: lock, sleep, restart and shutdown, plus a shutdown timer
- **Live status**: CPU and RAM usage with mini charts
- **PIN protection**: keypad login so other people on your network can't control your PC
- **Bilingual**: English and Indonesian
- **System tray app**: no console window. A settings page (only accessible from the PC) shows a QR code to connect, lets you change the PIN, and can run the app on Windows startup

See the [release notes](../../releases) for the changes in each version.

## Requirements

- Windows 10 / 11
- PC and phone connected to the **same Wi-Fi / local network**

## Installation

### Option 1: EXE (recommended)

No Python needed.

1. Download **`PCControl.exe`** from the [latest release](../../releases/latest).
2. Put it in any folder you like, e.g. `C:\Apps\PCControl\`.
3. Run `PCControl.exe`. The settings page opens on first run.
4. **Change the default PIN (`1234`).**
5. Scan the QR code with your phone camera and log in.

> Windows SmartScreen may warn about an unknown app because the EXE is not code-signed. Click **More info → Run anyway**.

**Updating:** exit the app from the tray icon, then replace `PCControl.exe` with the new one. Your `config.json` (PIN and settings) is kept.

### Option 2: Run from source (BAT)

1. Install [Python 3.12+](https://www.python.org/downloads/). Check **"Add Python to PATH"** during installation.
2. Download or clone this repository.
3. Open Command Prompt in the project folder and install the dependencies:
   ```
   pip install -r requirements.txt
   ```
4. Run `run.bat`. The app starts in the system tray with no console window.
5. Change the default PIN on the settings page, then scan the QR code with your phone.

**Updating:** download the new source, then run `pip install -r requirements.txt` again.

#### Build the EXE yourself

Run `build.bat`. It installs the dependencies and PyInstaller, then outputs `dist\PCControl.exe`.

## Usage

| Action | How |
|---|---|
| Open settings & QR code | Left-click the tray icon |
| Tray menu (address, startup, exit) | Right-click the tray icon |
| Connect from phone | Scan the QR code, or open `http://<your-pc-ip>:8000` |
| Change language | Phone: Status tab or login screen · PC: settings page |

When Windows Firewall asks on first run, allow access on **Private networks**. Make sure your Wi-Fi is set to **Private**, not Public.

### Trackpad gestures

| Gesture | Action |
|---|---|
| Swipe one finger | Move cursor |
| Tap | Left click (tap twice to double-click) |
| Two-finger tap | Right click |
| Two-finger swipe | Scroll |
| Tap, then hold and move | Drag |

## Configuration

`config.json` is created next to the app on first run:

```json
{
  "pin": "1234",
  "port": 8000,
  "lang": "en"
}
```

- `pin`: 4–8 digits (easier to change from the settings page)
- `port`: change it if port 8000 is already in use, then restart the app
- `lang`: `en` or `id` (language of the settings page and tray menu)

Errors are written to `pccontrol.log` in the same folder.

## Notes

- YouTube seek, fullscreen, captions and next video work by sending keyboard shortcuts, so the YouTube window must be active on the PC. Play/pause works globally.
- The settings page only works from the PC itself (`127.0.0.1`). The PIN can't be viewed or changed from another device.
- Designed for trusted home networks. Do not expose the port to the internet.

## Built with

[FastAPI](https://fastapi.tiangolo.com/) · [Uvicorn](https://www.uvicorn.org/) · [pycaw](https://github.com/AndreMiras/pycaw) · [psutil](https://github.com/giampaolo/psutil) · [yt-dlp](https://github.com/yt-dlp/yt-dlp) · [PyAutoGUI](https://github.com/asweigart/pyautogui) · [pystray](https://github.com/moses-palmer/pystray) · [qrcode](https://github.com/lincolnloop/python-qrcode) · [PyInstaller](https://pyinstaller.org/)

## License

MIT
