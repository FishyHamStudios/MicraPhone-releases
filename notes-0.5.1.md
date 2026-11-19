MicraPhone Desktop Edition **0.5.1** for Windows and Linux.

**Use it with MicraPhone Mobile 0.5.1 or newer.** The Wi-Fi PIN check is new, so 0.5.1 can't connect to older phone apps over Wi-Fi or Wi-Fi Direct. (MicraPhone Mobile 0.5.1 still connects to 0.5.0 PCs, so you can update the phone first.)

### What's new
- **A stronger PIN check** on Wi-Fi and Wi-Fi Direct (CPace): a device pretending to be your phone or PC now gets one guess per connection, instead of a way to test every PIN afterwards. The PIN is also hidden from screenshots and screen recordings on the phone.
- **Less delay**: the PC keeps a smaller buffer, so your voice arrives sooner.
- **No more crackle or noise burst just after connecting**: some phones' mics send a burst of noise while they start up; the phone now waits for the mic to settle, and the PC mutes anything that slips through. Catching up after a Wi-Fi hiccup no longer clicks.
- A Wi-Fi Direct network left behind by a closed app is cleaned up when you next connect.
- Windows: a sharp taskbar icon. USB: no leftover adb connections after you disconnect.

### Install
- **Windows 10+:** run `MicraPhone-Setup-0.5.1.exe`. It isn't code-signed yet, so Windows may say "Windows protected your PC": choose *More info* > *Run anyway*.
- **Linux:** `sudo apt install ./micraphone_0.5.1_amd64.deb`. For the global hotkeys (Premium), run `sudo usermod -aG input $USER` once, then log out and back in.

Checksums are in `SHA256SUMS.txt`.
