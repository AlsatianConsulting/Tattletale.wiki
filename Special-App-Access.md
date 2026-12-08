# Special App Access

Switches in Settings › Apps › Special app access, not prompts. Each screen says what an app with the switch can see, send and do, and shows the real data once you turn it on for Tattletale. Turn it off again with **Turn off**.

| Screen | Once on, Tattletale shows |
|---|---|
| Notification Access | Every notification in the shade, and each as it arrives or is dismissed: app, title, text, buttons |
| Accessibility | The text of the last screen read in another app, and each window change, tap and text change |
| All Files Access | Every file in shared storage by kind, and the most recently changed |
| App Usage | Time in each app over the last 7 days |
| Do Not Disturb Access | Your rules: who and what gets through |
| Device Admin | Encryption, active admin apps, failed unlock attempts |
| Alarms & Reminders | Your next alarm and the app that set it (any app can read this) |
| Unrestricted Battery | Every app exempt from battery limits |
| Display Over Other Apps, Install Unknown Apps, Modify System Settings | State, what the switch allows, current settings |

<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/30-notification-access.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/31-accessibility.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/32-all-files.png" width="250">
<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/33-app-usage.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/34-dnd.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/35-device-admin.png" width="250">

What the notification and accessibility services see is kept in memory only (the last few dozen items) and never saved. Tattletale's device admin asks only to watch unlock attempts; it never locks, wipes or sets policy, and Turn off removes it.
