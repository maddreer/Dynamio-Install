# Dynamio

A custom Windows desktop shell — a top bar, a dock, a launcher, window tiling and its own Alt+Tab — bundled with the WinRust tools (file manager, search, Task Manager, Notepad, Calculator and more). This repo holds the **installer only**; the source is private.

## Download

**[Download Dynamio-Setup.exe](https://raw.githubusercontent.com/maddreer/Dynamio-Install/builds/Dynamio-Setup.exe)**

Once installed, Dynamio updates itself from this repo — you only download once.

## ⚠️ Windows Defender will flag this — read before installing

Dynamio replaces some of Windows' built-in programs (Notepad, Calculator, Registry Editor, Media Player and a few others) so they open the WinRust versions instead. Defender treats that technique as a trojan and will quarantine part of the install. **It is a false positive**, but Defender will remove the file unless you allow it first.

Before running the installer, add these two folders as exclusions:

1. Open **Windows Security → Virus & threat protection → Manage settings → Exclusions → Add an exclusion → Folder**
2. Add **`C:\Program Files\wintools`**
3. Add **`C:\Program Files\Dynamio\starters`**

If your browser refuses to download the `.exe`, download it inside a zip or tell Chrome to "Keep" the file.

## Install

1. Add the two exclusions above.
2. Run **Dynamio-Setup.exe** (it needs administrator rights).
3. If anything looks missing later, open Dynamio's **Updates** page and use **Repair** — it re-downloads and restores anything that was removed.

## Uninstall

Settings → Apps, or the Start-menu uninstaller. It restores the Windows taskbar and the original programs.
