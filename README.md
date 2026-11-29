# MultiplayerPro
Local multiplayer for Minecraft on one Windows PC! Uses Win32 Raw Input to bind separate keyboards and mice to each instance with no focus loss or pausing. Multi-KBM is 100% working; controller support is in active development. Press F12 anytime to unbind. (NeoForge 1.21.1, Windows-only)

# MultiplayerPro

**True local multiplayer for Minecraft on a single Windows PC.**

MultiplayerPro is a client-side NeoForge mod that lets two or more players run separate Minecraft instances on the same computer—each with their own dedicated keyboard and mouse—without windows losing focus, pausing, or fighting over the Windows cursor.

> **Current Status (v0.1.0):**
> * **Multiple Keyboards & Mice:** 100% working
> * **Controller Support:** In active development

---

## Requirements

* **OS:** Windows 10 / 11 *(Windows-only due to Win32 Raw Input)*
* **Mod Loader:** NeoForge `1.21.1`
* **Side:** Client-side only *(does not need to be installed on servers)*
* **Hardware:** One keyboard and one mouse per player
* **Launcher:** Any launcher that supports running multiple instances at once (e.g., Prism Launcher, CurseForge, Modrinth App)

---

## Step-by-Step Setup Guide

### 1. Install the Mod
Drop `multiplayerpro-0.1.0.jar` into the `mods` folder of **each** Minecraft instance you plan to run.

### 2. Launch & Arrange Your Windows
1. Launch both (or all) Minecraft instances.
2. Move each game window to its own monitor, or arrange them side-by-side on a single monitor.
   * *Tip: Use Borderless Windowed or standard Windowed mode rather than exclusive Fullscreen.*

### 3. Bind Your Keyboards & Mice
1. On **Instance 1**, open the MultiplayerPro binding menu, click **Bind Keyboard**, and press any key on Player 1's keyboard.
2. Click **Bind Mouse** and **left-click** with Player 1's mouse.
   * *Notice that your Windows cursor stays free!* MultiplayerPro knows another instance is still unbound so you can easily move over to set up the next player.
3. Move over to **Instance 2**, bind Player 2's keyboard, and **left-click** with Player 2's mouse.
4. **The instant the last instance binds its mouse**, MultiplayerPro automatically locks and hides the Windows cursor. Both players now have completely independent control of their own game windows.

### 4. Play Together
* **Singleplayer LAN:** Open a world on one instance, press `Esc` → **Open to LAN**, and join from the other instance(s) via Multiplayer.
* **Servers:** Connect each instance to the same server as usual.

---

## Emergency Unbind (`F12`)

Need to click on Chrome, Discord, or your desktop?

> **Press `F12` on ANY keyboard at any time.**

This immediately unbinds all keyboards and mice across all running instances and hands cursor control right back to Windows.

---

## How It Works Under the Hood

Standard Minecraft (and Windows) only supports one active cursor and one focused window at a time. MultiplayerPro solves this in three ways:

| Feature | How MultiplayerPro Handles It |
| :--- | :--- |
| **Separate Keyboards & Mice** | Uses the native **Win32 Raw Input API** to read hardware events directly by unique device handle, routing each player's physical hardware only to their bound Minecraft window. |
| **No Pausing or Focus Loss** | Prevents Minecraft from pausing or dropping input when another window is clicked, allowing every instance to run at full responsiveness simultaneously. |
| **Smart Cursor Locking** | Each running instance tracks its bind state automatically. Once **every** open instance has a mouse bound, MultiplayerPro engages Win32 `ClipCursor` and hides the OS cursor—preventing accidental clicks on the taskbar, desktop, or background apps. |

---

## Frequently Asked Questions (FAQ)

**My mouse is stuck and I can't click my desktop!**
Press **`F12`** on any keyboard. This is a hardcoded emergency unbind that instantly releases the Windows cursor.

**Does this work on Mac or Linux?**
No. MultiplayerPro relies on Windows-specific Win32 APIs (`Raw Input` and `ClipCursor`), so it is Windows-only.

**Does the server need this mod?**
No. MultiplayerPro is 100% client-side.

**When is controller support coming?**
Controller support is currently in active development and will be rolled out in a future update.

**Can I include this in my modpack?**
Yes! You are welcome to include MultiplayerPro in modpacks hosted on official platforms like Modrinth or CurseForge (as long as the mod file itself is not directly redistributed or modified).

---

## License

**All Rights Reserved** — Copyright (c) 2026 XxTheyLuvShyxX.
Free to download for personal use and to include in official Modrinth/CurseForge modpacks. Do not modify, reupload, or claim this mod or its source code as your own without permission.
