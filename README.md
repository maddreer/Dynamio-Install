<p align="center"><img src="pictures/banner.jpg" alt="Kitsune UI" width="820"></p>

# Kitsune UI

A whole new desktop for Windows 10 and 11: a top bar, a dock, a start menu, desktop widgets, window tiling and its own Alt+Tab, together with a full set of programs in the same look. It was called **Dynamio** before; everything from there is still in it.

https://github.com/user-attachments/assets/fdfe1e41-749b-49e4-b275-2f4620f6a50e

This repo holds the **installer only**; the source is private.

## Download

**[Download Kitsune UI](https://raw.githubusercontent.com/maddreer/Dynamio-Install/builds/Dynamio-Setup.exe)**

The file is still called `Dynamio-Setup.exe`, and it installs into `C:\Program Files\Dynamio`, so that older versions can update to it. You only download it once: after that, Kitsune UI updates itself from this repo.

## Seven styles

Switch between them any time in Settings. The bar, dock, start menu, widgets and programs all change together.

<table>
<tr>
<td width="50%"><img src="pictures/classic.jpg" alt="The Classic style"><br><b>Classic</b><br>A floating bar and dock that take their colors from your wallpaper.</td>
<td width="50%"><img src="pictures/wave.jpg" alt="The Wave style"><br><b>Wave</b><br>Bending glass, lyrics on the desktop and sound bars along the screen edges.</td>
</tr>
<tr>
<td width="50%"><img src="pictures/cards.jpg" alt="The Cards style"><br><b>Cards</b><br>Big weather, calendar, music and system cards on the desktop.</td>
<td width="50%"><img src="pictures/fluid.jpg" alt="The Fluid style"><br><b>Fluid</b><br>A side bar and a frame around the screen that panels flow out of.</td>
</tr>
<tr>
<td width="50%"><img src="pictures/bloom.jpg" alt="The Bloom style"><br><b>Bloom</b><br>Three islands on top, a giant clock, and a start menu that grows out of the dock.</td>
<td width="50%"><img src="pictures/flair.jpg" alt="The Flair style"><br><b>Flair</b><br>A slim black bar in three layouts, with panels that slide out of it.</td>
</tr>
<tr>
<td width="50%"><img src="pictures/coast.jpg" alt="The Coast style"><br><b>Coast</b><br>Dusk at the beach: dark glass, a line of light from pink to blue, neon lyrics, and a little town at the bottom that grows with the music.</td>
</tr>
</table>

*Example user and song. The pictures are from the promo video, apart from Coast, which was put together from test screenshots.*

## What's in it

![File manager and Task Manager in the same look](pictures/apps.jpg)

- **Programs that match:** file manager, search, Task Manager, Notepad, Calculator, photo viewer, media player, disk usage and more. They run inside the same process as the desktop.
- **Colors from your wallpaper:** everything follows when the wallpaper changes, or pick your own colors.
- **Music:** controls, live lyrics and sound bars for whatever is playing.
- **Weather:** forecast, radar maps and warnings.
- **Window tiling**, virtual desktops and several Alt+Tab styles. All of it can be turned off.
- **Holiday decorations**, if you want them.

| Keys | What they do |
|---|---|
| Win | Start menu |
| Win + E | File manager |
| Win + V | Clipboard history |
| Win + Shift + S | Screenshot |
| Win + F | Fill the screen, or put the window back |
| Win + 1 to 9 | Go to that virtual desktop |
| Win + / | Show every shortcut |
| Ctrl + Alt + Shift + R | Restart Kitsune UI if it looks broken |

## Goes well with Nightglass

[![Nightglass playing on a Kitsune UI desktop](pictures/nightglass.jpg)](https://github.com/maddreer/Nightglass)

[Nightglass](https://github.com/maddreer/Nightglass) is a free TIDAL player by the same maker. Its cover art and live lyrics show up on your desktop, and with **Match Kitsune UI** turned on in its settings, it wears the same style, glass and colors and changes when you switch. It needs a TIDAL subscription and isn't affiliated with TIDAL.

**[Get Nightglass](https://github.com/maddreer/Nightglass)**

## ⚠️ Windows Defender will flag this: read before installing

Kitsune UI replaces some of Windows' built-in programs (Notepad, Calculator, Registry Editor, Media Player and a few others) so they open its own versions instead. Defender treats that technique as a trojan and will quarantine part of the install. **It is a false positive**, but Defender will remove the file unless you allow it first.

Before running the installer, add these two folders as exclusions:

1. Open **Windows Security → Virus & threat protection → Manage settings → Exclusions → Add an exclusion → Folder**
2. Add **`C:\Program Files\wintools`**
3. Add **`C:\Program Files\Dynamio\starters`**

If your browser refuses to download the `.exe`, tell it to **Keep** the file. The installer isn't code-signed, so Windows may also warn that it is unrecognized. [latest.json](latest.json) lists its SHA-256, so you can check that your download is the real one.

## Install

**Don't install WinRust first.** Its programs are already built in, and the two can't share a PC. If WinRust is there, the setup offers to remove it for you (build 88 and newer).

1. Add the two exclusions above.
2. Run **Dynamio-Setup.exe** (it needs administrator rights).
3. If anything looks missing later, open the **Updates** page and use **Repair**. It downloads and restores anything that was removed.

## Uninstall

Settings → Apps, or the Start menu uninstaller. It restores the Windows taskbar and the original programs.

## Credits

Kitsune UI is built on [Dynamio](https://github.com/micro9854/Dynamio) and [WinRust](https://github.com/HuhDept/WinRust), both MIT or Apache-2.0. Their licenses are installed with it.

Four styles were inspired by Linux desktops: Wave by [inir-niri](https://github.com/Elvislrd/inir-niri), Cards by [end4pC](https://github.com/pctrade/end4pC), Fluid by [Caelestia](https://github.com/caelestia-dots/shell) and Flair by [minflair](https://github.com/t4lentles5/minflair). They were rebuilt from scratch for Windows, without their code or artwork.

Icons and fonts: Material Symbols (Apache-2.0), Google Sans Flex, Oswald and Roboto Condensed (OFL), and Solar Icons by 480 Design (CC BY 4.0).
