# Advanced

| Screen | What's on it |
|---|---|
| Installed Apps | Every app you installed, newest first, with who installed it and when; a hash of the list with install times (near-unique) |
| Installed Apps Probe | What an app learns **without** the all-apps permission, by naming apps in its manifest: dating, health, religion, money, privacy tools, rooting tools, social, work; and how many apps answer the launcher intent |
| WebView Fingerprint | What a page inside an app sees: user agent, client hints, screen, languages, time zone, cores, memory, canvas, WebGL and audio hashes |
| Reinstall Survivors | The values an app gets back after you delete and reinstall it, and their combined hash |

<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/40-installed-apps.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/41-installed-apps-probe.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/42-webview.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/43-reinstall-survivors.png" width="250">

Reinstall Survivors was checked by uninstalling and reinstalling on the Pixel 7: every value, and so the hash, came back the same.
