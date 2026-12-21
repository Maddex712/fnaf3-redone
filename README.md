# FNaF 3 Redone for Android and AYN Thor

Keep the office on the top screen and switch between Cameras and Maintenance on the lower touchscreen. FNaF 3 Redone runs your own Steam copy of Five Nights at Freddy’s 3 on Android. The APK contains no game files.

<div align="center">

[![Stars](https://img.shields.io/github/stars/Maddex712/fnaf3-redone?style=flat-square&label=Stars&logo=github)](https://github.com/Maddex712/fnaf3-redone/stargazers)
[![Downloads](https://img.shields.io/github/downloads/Maddex712/fnaf3-redone/total?style=flat-square&label=Downloads&color=brightgreen)](https://github.com/Maddex712/fnaf3-redone/releases)
[![Latest release](https://img.shields.io/github/v/release/Maddex712/fnaf3-redone?style=flat-square&label=Release)](https://github.com/Maddex712/fnaf3-redone/releases/latest)

[![Download APK](https://img.shields.io/badge/Download-APK-008CFF?style=for-the-badge)](https://github.com/Maddex712/fnaf3-redone/releases/latest)
[![WiiDS Discord](https://img.shields.io/badge/WiiDS%20Discord-Join%20us-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/vTEKP8wpQm)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Maddex712-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/maddex712)

</div>

![Redone title menu with New Game, Night 2, Arcade, Achievements, Desk Shop, Settings and Exit](docs/images/title.png)

## What you need

- An ARM64 device running Android 8 or newer. The AYN Thor supports two screens. Other devices use one screen.
- Your own Steam copy of Five Nights at Freddy's 3, **build 1892839**. The app checks the file's size and SHA-256 and rejects any other build.

## Install

1. Download the [FNaF 3 Redone APK](https://github.com/Maddex712/fnaf3-redone/releases/latest) and install it.
2. Copy `FiveNightsatFreddys3.exe` from your Steam install to the device.
3. Open the app, choose **Import Steam file**, and select the executable. It is verified and copied into the app.
4. Choose **Play**. The first launch takes longer while the app finishes setup.

![First-launch setup screen asking for the Steam executable](docs/images/setup.png)

Updating from 1.1.0 or 1.0 keeps your saves, points and unlocks.

## How it plays

- **During a night**, tap Cameras or Maintenance on the Security Desk. The office turns toward the selected panel above while its controls open below. Swap displays or switch to one screen in Settings.
- **Between nights**, use the Fazbear Shift Manager to choose a night, check records or visit the Desk Shop.
- **Arcade practice** gives each of the six minigames its own save. Press **Y** to open a guide.
- **Renderer** in Settings lets you choose DXVK for 60 fps on the Thor or WineD3D for about 30 fps.

## Screenshots

The Fazbear Shift Manager between nights.

| Arcade practice | Personnel record |
|---|---|
| ![Arcade practice list with six minigames and their nights](docs/images/arcade-practice.png) | ![Achievements with earned checks and progress](docs/images/personnel-record.png) |

| Desk shop | Settings |
|---|---|
| ![Desk shop showing the pocket moth on the desk](docs/images/desk-shop.png) | ![Settings for display, screen order, picture, renderer and controller](docs/images/shift-manager-options.png) |

Arcade movement controls appear on the lower screen.

| Practice session | Minigame controls |
|---|---|
| ![Arcade practice page for BB's Air Adventure](docs/images/arcade-practice-session.png) | ![Four large arrow keys for minigame movement](docs/images/arcade-controls.png) |

Press **Start** to pause.

![Pause menu with Exit game, Keep playing and Quit to title](docs/images/pause-menu.png)

Open **Settings → Open-source licenses** for the component list.

![Open-source licenses page](docs/images/licenses.png)

## Controls

| Button | Action |
|---|---|
| D-pad, left stick | Move through menus; in the office, look left and right |
| A | Select; in a night, click |
| B | Back |
| L1 / R1 | Switch Shift Manager tabs; in cameras, vent map / play audio |
| X | Raise or lower the camera monitor |
| L2 | Open or close maintenance |
| D-pad up and down | In maintenance, choose a system |
| R2 | Save a camera snapshot |
| Y | Mute the phone call |
| START | Pause menu |

All bindings can be changed under Settings, Controller mappings.

[Build from source](docs/BUILD.md)

## Licence

The app is based on Winlator and is distributed under the GNU Lesser General Public License 2.1 (see [LICENSE](LICENSE)). The bundled runtime components and their licences are listed in [NOTICE.txt](NOTICE.txt) and in the app under Settings, Open-source licenses. Upstream source links are in [RELEASE-NOTES.md](RELEASE-NOTES.md). The original Winlator readme is kept in [docs/WINLATOR-README.md](docs/WINLATOR-README.md).

Five Nights at Freddy's is the property of its owner. This project is not affiliated with or endorsed by them.
