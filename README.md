<div align="center">

<img src="assets/logo.png" width="112" height="112" alt="SoundPause logo" />

<h1>SoundPause</h1>

<p>Pause phone audio automatically when your PC mic or speakers kick in.</p>

<p>
  <a href="https://github.com/Automated-reality/soundpause-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/Automated-reality/soundpause-releases?style=flat-square&label=latest&color=00B8D9" alt="Latest release" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-0F172A?style=flat-square&logo=windows&logoColor=white" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Android-8.0%2B-0F172A?style=flat-square&logo=android&logoColor=3DDC84" alt="Android 8.0+" />
  <img src="https://img.shields.io/badge/network-100%25%20local-0F172A?style=flat-square" alt="100% local" />
</p>

</div>

---

## Download

| Platform | File | Notes | Download |
| :--- | :--- | :--- | :--- |
| Windows 10 / 11 | `SoundPause.exe` | Single file, no runtime install | [Download](https://github.com/Automated-reality/soundpause-releases/releases/latest/download/SoundPause.exe) |
| Android 8.0+ | `SoundPause.apk` | Signed APK, installs updates in place | [Download](https://github.com/Automated-reality/soundpause-releases/releases/latest/download/SoundPause.apk) |

Browse past versions on the [Releases](https://github.com/Automated-reality/soundpause-releases/releases) page.

## What it does

- Pauses phone media (YouTube, YouTube Music, podcasts, games) when any linked Windows PC starts using the microphone or playing sound.
- Resumes playback after a short delay you pick in the app.
- Handles phone calls your way: leave calls alone (default), mute your mic and lower call volume, or opt in to hang up.
- Links multiple Windows PCs to one phone with no Bluetooth pairing limit.
- Goes to sleep when you walk away from your computers so it doesn't waste battery.

## Quick setup

1. Install **`SoundPause.apk`** on your Android phone and allow **Bluetooth** and **Notifications**.
2. Open **Settings** in the app and copy your pairing code.
3. Run **`SoundPause.exe`** on each Windows PC.
4. Right-click the SoundPause tray icon, choose **Enter Phone Code...**, and paste the code.

Start speaking with voice dictation or play audio on your PC. Your phone pauses right away.

## Controls

| Action | What it does |
| :--- | :--- |
| `Ctrl + Alt + P` or left-click tray icon | Pause or resume your phone manually from Windows |
| **Wake Phone Now** | Sends a wake signal to a sleeping phone from your PC |
| **Pause when PC plays sound** | Turns automatic pause on or off when PC audio plays |
| **Travel mode** | Bluetooth only mode on Android for public Wi-Fi |
| **Ignored Apps** | Excludes apps like Zoom, Discord, or Teams from mic triggers |

## Privacy & security

- Runs strictly over local Wi-Fi (LAN UDP) and Bluetooth LE. No cloud servers, no accounts, no tracking.
- Uses a 120-bit pairing code and signs every packet with HMAC-SHA256, with replay protection.
- Stores your code locally using Windows DPAPI on PC and private app storage (`allowBackup="false"`) on Android.
- Includes a Kill Switch in Android Settings that stops all linked PCs and generates a new code immediately.

## Battery & permissions

- **Bluetooth:** Listens locally for signals from your paired Windows PCs.
- **Notifications:** Required by Android while SoundPause is actively listening at your desk. Hides automatically after 3 minutes away.
- **PC auto-wake / Stop optimizing battery usage (optional):** Android 12+ requires this exemption if you want your PC to automatically wake SoundPause when you return to your desk. SoundPause holds no CPU wake locks and still puts itself to sleep after 3 minutes away (using only hardware-filtered low-power Bluetooth at ~0.1%/hr). Typical total impact is roughly 1 to 3% over a full day. You can turn PC auto-wake off anytime in SoundPause Settings and switch Android back to Optimized battery usage.

## Updates

- **Windows:** Checks in the background and swaps in new releases automatically while keeping your code and settings.
- **Android:** Shows an **Update** button on the main screen for a 1-tap in-place update while keeping your code, computer names, and settings.

---

<div align="center">
  <sub>Built by Automated Reality</sub>
</div>
