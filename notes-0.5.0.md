MicraPhone Desktop Edition **0.5.0** for Windows and Linux.

**Use it with MicraPhone Mobile 0.5.0 or newer.** Wi-Fi connections are now encrypted, so 0.5.0 can't connect to older phone apps over Wi-Fi.

### What's new
- **Linux edition** for Debian 12, Ubuntu 22.04 and newer (PipeWire). It makes its own virtual mic called "MicraPhone", with no driver to install.
- **Encrypted Wi-Fi and Wi-Fi Direct**, protected by a 6-digit PIN shown on the phone.
- USB uses a private connection that other apps on the phone can't read.
- The Windows installer checks VB-CABLE's digital signature before installing it.

### Install
- **Windows 10+:** run `MicraPhone-Setup-0.5.0.exe`. It isn't code-signed yet, so Windows may say "Windows protected your PC": choose *More info* > *Run anyway*.
- **Linux:** `sudo apt install ./micraphone_0.5.0_amd64.deb`. For the global hotkeys (Premium), run `sudo usermod -aG input $USER` once, then log out and back in.

Checksums are in `SHA256SUMS.txt`.
