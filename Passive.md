# Passive

Read by any app with no prompt and nothing for you to approve.

| Screen | What's on it |
|---|---|
| Device Identity | Android ID (per signing key), advertising ID, Widevine DRM ID and security level; the serial and IMEI Android refuses; maker, model, codename, chip; the phone's name |
| System Info | Android version and patch, build fingerprint, build date, bootloader, baseband, kernel; when the phone last started and how many times; developer options, USB and wireless debugging |
| Battery & Power | Level, charge in µAh, current, health, temperature, voltage, charge cycles, battery saver, thermal state |
| Storage | Capacity and free space to the byte; every volume with its ID |
| Display | Resolution, density, refresh rates, HDR, cutout, font scale, dark mode, brightness, timeout |
| Audio | Every input and output, including Bluetooth headphones and cars by product name; volumes |
| Cameras | Every camera: facing, pixels, sensor size, focal lengths (listing needs no permission) |
| Locale & Region | Languages, region, time zone, clock, units |
| Keyboards | Enabled and installed keyboards and their languages |
| Accessibility | Accessibility services on; text, contrast and animation settings |
| Device Motion | Two seconds of accelerometer, gyro, magnetometer, pressure, light, proximity; the accelerometer's calibration error |
| Sensors | Every sensor with its maker and range |
| Network | How you're connected, VPN, metered, DNS and private DNS, proxy; every interface's addresses |
| Telephony | Carrier, SIM and network country and codes, roaming, SIM state |
| Graphics & Features | GPU renderer and version; every system feature |
| Fonts | System fonts and their hash |
| This App's Install | When, from where, signing certificate |
| Clipboard | Whether it holds something, and of what type |

<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/10-device-identity.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/12-system-info.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/14-audio.png" width="250">
<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/15-cameras.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/16-device-motion.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/13-network.png" width="250">

## Worth knowing

- The **Android ID** is the same for every app from one developer, and comes back after a reinstall; only a factory reset changes it.
- **When the phone last started** is the same instant in every app, to the second: it links apps until the next reboot.
- **Connected headphones show by name** without the Bluetooth permission.
- On Android 16 the **Widevine ID** differs between apps; on older versions every app saw the same one.
