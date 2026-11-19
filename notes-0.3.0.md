CamPer Stream Desktop Edition **0.3.0** for Windows and Linux: the first public release.

**Use it with CamPer Stream 0.3.0 or newer on the phone.**

### What it does
- Your phone becomes a webcam called **"CamPer Stream"** that Zoom, Teams, Discord, OBS and browsers can pick.
- **720p or 1080p**, at 15, 24 or 30 fps, or 60 and 120 fps where the phone's camera can, from the phone's own video encoder.
- **USB cable**, **Wi-Fi** (the PC finds the phone; protected by a 6-digit PIN and encrypted) or **Wi-Fi Direct** (no router needed).
- In a dim room, choose a steady picture (the PC brightens it) or a brighter, slower one. Mirror, switch camera, flashlight and the phone's battery level from the PC.
- Closes to the system tray. No ads.

### Install
- **Windows 10+:** run `CamPerStream-Desktop-Setup-0.3.0.exe`. It asks for admin rights once, to add the camera. It isn't code-signed yet, so Windows may say "Windows protected your PC": choose *More info* > *Run anyway*. The built-in Windows Camera app doesn't list cameras of this kind; Zoom, Teams, Discord, OBS, Chrome and Edge do.
- **Linux:** `sudo apt install ./camperstream_0.3.0_amd64.deb`. It installs v4l2loopback and switches the camera on. With Secure Boot, Ubuntu may ask for a password while installing and again once at the next restart ("Enroll MOK").

Checksums are in `SHA256SUMS.txt`.
