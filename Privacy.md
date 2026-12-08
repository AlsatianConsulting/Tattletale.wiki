# Privacy

- **No internet permission.** Tattletale cannot send anything anywhere.
- **Nothing kept between runs.** Values are read when a screen opens.
- **Captures are discarded.** The camera frame and three seconds of sound are measured and thrown away.
- **Service data stays in memory.** Notification and accessibility events: the last few dozen, never written to storage, gone when the app stops.
- **Reports only on Share.** The JSON report is made when you tap Share and goes only where you send it. It holds everything on the screens, including identifiers: treat it as personal data.
- **No backups.** `allowBackup` is off.
