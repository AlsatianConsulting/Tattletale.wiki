# Android Permissions

Every permission the phone defines (about 2,000 on a Pixel 7), read from Android itself.

- **How Permissions Work**: install-time, runtime, special access and system-only permissions, and what "granted" means.
- One screen per runtime group (Location, Camera, Microphone, Contacts, Calendar, Phone, Call Logs, SMS, Photos/Video/Music, Nearby Devices, Body Sensors, Physical Activity, Notifications), **Health Connect** (one permission per data type), **Special Access**, **Install-Time**, and **Every Other Permission** (the rest, with Android's own descriptions, grouped by who can hold them).

Each screen opens with **When granted, an app can…**, then lists each permission with its protection level and which installed apps ask for it and hold it. For service grants (notification listener, accessibility, keyboard, autofill, VPN, device admin) it shows which apps offer one and which are switched on.

<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/50-how-permissions-work.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/51-perm-special-access.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/52-perm-health-connect.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/53-perm-every-other.png" width="250">

Do Not Disturb access and battery exemption are switches an app asks for; holding the permission does not mean the switch is on, and Android does not let one app see another's switch.
