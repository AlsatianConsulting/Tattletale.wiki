# Troubleshooting

| What you see | Why, and what to do |
|---|---|
| A row has a lock | Tattletale doesn't have that permission or switch. Open it and tap Allow or Open Settings. |
| "Allow" does nothing | You denied it twice; Android stops asking. Settings › Apps › Tattletale › Permissions. |
| Location shows no satellites | Indoors; GPS needs sky. The 4-second listen is short on purpose. |
| Nearby Devices lists nothing | Bluetooth is off, or nothing is advertising nearby in 6 seconds. |
| Accessibility shows "Nothing yet" | Open another app for a moment, then come back. |
| Health Data says not available | Health Connect is missing or needs an update (Android 13 and older: install it from Play). |
| Kernel shows "release only" | Android 16 refuses `/proc/version` to apps; the kernel release comes from the system property. |
| Device admin won't turn off from Settings | Use Turn off on Tattletale's Device Admin screen; the app removes itself. |
| Uninstall is blocked | Device admin is on: Turn off first. |
