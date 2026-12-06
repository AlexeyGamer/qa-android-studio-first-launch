# qa-android-studio-first-launch
First launch of Android Studio: creating a virtual device (AVD) in Device Manager, running the emulator for the first time — the start of mobile testing practice
# First Launch of Android Studio: Learning Project

A learning repository documenting my **first experience with Android
Studio**: installing the IDE, creating a virtual device (AVD) in
Device Manager, and running the emulator for the first time.
This is the starting point for my mobile testing practice.

## What Was Done

1. **Installed Android Studio** and opened a new project
   ("My Application", default template).
2. **Opened Device Manager** — the panel for managing virtual devices
   (View → Tool Windows → Device Manager).
3. **Created a virtual device** via the "Add Device" wizard:
   - Device: **Pixel 9 Pro XL**, 6.8", 1344 × 2992, 480 dpi
   - System image: **API 36.0 "Baklava", Android 16.0**
     (Google Play Intel x86_64 Atom System Image)
   - Google Play services included, ~1.6 GB image downloaded.
4. **Launched the emulator** — the device booted to the home screen
   with the standard set of apps (Play Store, Gmail, Photos, YouTube).

## Device Configuration

| Parameter        | Value                          |
|------------------|--------------------------------|
| Device           | Pixel 9 Pro XL                 |
| Screen           | 6.8", 1344 × 2992, 480 dpi     |
| API level        | 36.0 "Baklava"                 |
| OS version       | Android 16.0                   |
| Services         | Google Play                    |
| ABI              | x86_64                         |
| Translated ABI   | arm64-v8a                      |

## Observations

- **Device Manager has a default device.** After the first launch,
  Android Studio already offers a preconfigured AVD ("Medium Phone
  API 37.0"), so creating a custom device is optional — but useful
  for practicing different configurations.
- **Two images for the same API.** The system image list offers both
  a "Google Play" image and a "16 KB Page Size" variant for the same
  API level — worth understanding the difference when choosing.
- **The emulator takes a while on first run.** First boot includes
  image initialization; subsequent launches are noticeably faster.
- **Screenshot shortcut inside the emulator**: the floating toolbar
  shows "Take Screenshot Ctrl+Shift+S" — a built-in way to capture
  the device screen, useful for test evidence.

## Screenshots

- <img width="3440" height="1439" alt="device-manager-add-device png" src="https://github.com/user-attachments/assets/2957950b-1c15-46e0-a00b-1d79556e5e0c" />

- <img width="3440" height="1440" alt="emulator-first-run png" src="https://github.com/user-attachments/assets/29460f27-8cab-4269-ad4c-9ddcfd37f175" />


## Why This Matters for QA

Before testing Android apps, a QA engineer needs a device. Without
physical hardware, an AVD (Android Virtual Device) is the standard
solution: it emulates real devices with configurable API level,
screen size, and Google services. This launch is step one of the
mobile testing track.

## License

MIT
