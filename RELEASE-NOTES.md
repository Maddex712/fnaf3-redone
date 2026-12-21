# FNaF 3 Redone for AYN Thor 1.1.1

An unofficial launcher and companion for the Steam release of Five Nights at Freddy's 3. The APK contains no game files. Import your own `FiveNightsatFreddys3.exe` from Steam build 1892839 on first launch. The app verifies it and runs it unmodified.

## Requirements
- ARM64 Android 8 or newer. Designed for the AYN Thor (dual screen). Other devices use the single-screen layout.
- Your own Steam copy of FNaF 3, build 1892839. Other builds are rejected.

## Playing on the Thor

- Tap **Cameras** or **Maintenance** to turn toward the panel and open it on the touchscreen. Both remain accessible during ventilation failure.
- Choose DXVK in **Settings → Renderer** for 60 fps on the Thor, or select WineD3D for about 30 fps.
- In Arcade, the lower screen shows movement controls for BB’s Air Adventure.

## Updating
Install over 1.1.0 or 1.0. Saves, points and unlocks are kept.

## Source and licences
`FNaF3-Redone-Thor-1.1.1-source.zip` holds the complete source of this app, including all changes, under the LGPL 2.1. It also contains the source of the display bridge (the `d3d9.dll` that sits between the game and Direct3D) and the Gladio and Vortek renderer source, which is part of Winlator. The licence list appears in the app under Settings, Open-source licenses.

Upstream source for the bundled runtime binaries:
- Winlator: https://github.com/brunodev85/winlator-app
- Wine 10.10: https://dl.winehq.org/wine/source/10.x/
- Box64 0.4.4: https://github.com/ptitSeb/box64
- Mesa (Turnip, VirGL, Zink): https://archive.mesa3d.org/
- DXVK 1.10.3 and 2.4.1: https://github.com/doitsujin/dxvk
- D8VK 1.0: https://github.com/AlpyneDreams/d8vk
- D7VK 1.11: DXVK-based Direct3D 7 layer, published by its authors on GitHub
- VKD3D-Proton 2.14.1: https://github.com/HansKristian-Work/vkd3d-proton
- cnc-ddraw 6.6: https://github.com/FunkyFr3sh/cnc-ddraw
- PulseAudio: https://www.freedesktop.org/wiki/Software/PulseAudio/
