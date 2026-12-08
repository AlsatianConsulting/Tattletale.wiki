# Reading the screens

The home screen lists every category in five sections, by what an app needs to get the data:

| Section | Colour | What it takes |
|---|---|---|
| Passive | green | Nothing: any app, no prompt |
| Needs Permission | orange | A runtime prompt |
| Special App Access | purple | A switch in Settings › Apps › Special app access |
| Advanced | pink | Special access, or a clever use of a public API |
| Android Permissions | blue | Not data: every permission the phone defines, and what it allows |

<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/01-home.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/02-home-needs-permission.png" width="250"> <img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/03-home-special-access.png" width="250">

A **lock** on a row means Tattletale doesn't have that permission or switch yet. Open the row and tap **Allow** (or **Open Settings**) to see exactly what an app gets once you say yes. Special-access screens have a **Turn off** button once on.

## Values

Each screen shows the values as this phone gives them. The coloured dot beside each says how far it can follow you:

- red: **a lasting identifier** (the Android ID, ad ID, phone number…)
- orange: **adds to a fingerprint** (model, build, screen, battery charge…)
- purple: **reveals something about you** (contacts, location, keyboards, health…)
- grey: **little use for tracking**

Tap **(i)** for what the value is, what it links to, what resets it, what it's commonly used for, and why it's rated as it is.

<img src="https://raw.githubusercontent.com/AlsatianConsulting/Tattletale/main/docs/screenshots/11-info-sheet.png" width="280">

**Read again** (top right) reads the values afresh. **Share** (home, top right) makes a JSON report of everything Tattletale can read now, for you to send where you choose.
