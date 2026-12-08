# Installing

Android 10 (API 29) or later.

1. Download `Tattletale-release-<version>-<date>.apk` and `SHA256SUMS.txt` from the [latest release](https://github.com/AlsatianConsulting/Tattletale/releases/latest).
2. Check it: `shasum -a 256 -c SHA256SUMS.txt` (macOS/Linux) or `Get-FileHash` (Windows).
3. Install: open the APK on the phone and allow your browser or file manager to install apps, or `adb install -r Tattletale-release-*.apk`.

The release is signed with the Alsatian Consulting key. Certificate SHA-256:
`ae:be:54:0c:a2:d6:3a:7a:47:e5:ad:ef:d3:a9:be:4c:06:45:92:46:2e:3e:a1:82:dd:98:7d:12:69:b8:a2:03`
(`apksigner verify --print-certs Tattletale-release-*.apk`).

## If the install fails

| Message | What to do |
|---|---|
| `INSTALL_FAILED_UPDATE_INCOMPATIBLE` | A build signed with another key is installed (a debug build). Uninstall it first: `adb uninstall dev.alsatianconsulting.tattletale`. Its data goes with it. |
| `INSTALL_FAILED_OLDER_SDK` | The phone is older than Android 10. |
| "App not installed" with no reason | Free some space, or install with adb to see the reason. |
| Play Protect warns | Tattletale is not on Google Play. Choose "Install anyway"; it has no internet permission. |
