# MultiplayerPro
Local multiplayer for Minecraft on one Windows PC! Uses Win32 Raw Input and GLFW controller input to bind separate keyboards, mice, and controllers to each instance with no focus loss or pausing. Multi-KBM and full Controller Support are 100% working. Press F12 anytime to unbind. (NeoForge 1.21.1, Windows-only)

# MultiplayerPro

**True local multiplayer for Minecraft on a single Windows PC.**

MultiplayerPro is a client-side NeoForge mod that lets two or more players run separate Minecraft instances on the same computer—each with their own dedicated keyboard & mouse or game controller—without windows losing focus, pausing, or fighting over the Windows cursor. Tested and working in large modpacks like **All the Mods 10 (ATM10)**.

> **Current Status:**
> * **Multiple Keyboards & Mice:** 100% working
> * **Controller Support:** 100% working (virtual cursor, on-screen keyboard, Bedrock-style `X`/`Y` inventory actions, per-row keybind mapping, and Hold/Toggle modes)

---

## Requirements

- **OS:** Windows 10 / 11 *(Windows-only due to Win32 Raw Input)*
- **Mod Loader:** NeoForge `1.21.1`
- **Side:** Client-side only *(does not need to be installed on servers)*
- **Hardware:** One keyboard & mouse or one controller per player
- **Launcher:** Any launcher that supports running multiple instances at once (e.g., Prism Launcher, CurseForge, Modrinth App)

---

## Key Features

- **Separate Keyboards & Mice:** Bind physical keyboards and mice by unique Win32 device handle directly to each instance.
- **Full Controller Engine:** Mix and match KBM and controller players freely across instances (e.g., Player 1 on KBM, Player 2 on controller, or multiple controllers).
- **Virtual Cursor & Smooth Slider Scrubbing:** Navigate menus, inventories, and modpack GUIs with a customizable virtual cursor without hijacking the Windows cursor.
- **Bedrock-Style Inventory Controls:** Press **`Y`** to quick-move stacks in Survival/containers or grab a full stack in Creative; press **`X`** to grab or split half a stack.
- **Built-In On-Screen Keyboard:** Automatically opens for chat and text/search boxes on controller, complete with quick-command shortcuts and Shift/Enter handling.
- **Per-Row Controller Keybinds & Tuning:** Bind any vanilla or modded keybind directly in the Key Binds screen, toggle **Sneak** and **Sprint** between **Hold (`HLD`)** and **Toggle (`TGL`)**, and tune deadzones, look sensitivity, smoothing, and cursor speed/style.

---

## Step-by-Step Setup Guide

### 1. Install the Mod
Drop `multiplayerpro-0.1.0.jar` into the `mods` folder of **each** Minecraft instance you plan to run.

### 2. Launch & Arrange Your Windows
1. Launch both (or all) Minecraft instances.
2. Move each game window to its own monitor, or arrange them side-by-side on a single monitor.
  - *Tip: Use Borderless Windowed or standard Windowed mode rather than exclusive Fullscreen.*

### 3. Bind Your Keyboards, Mice & Controllers
- **Keyboard & Mouse Players:**
  1. On **Instance 1**, open the MultiplayerPro binding menu, click **Bind Keyboard**, and press any key on Player 1's keyboard.
  2. Click **Bind Mouse** and **left-click** with Player 1's mouse.
    - *Notice that your Windows cursor stays free!* MultiplayerPro knows another instance is still unbound so you can easily move over to set up the next player.
  3. Move over to **Instance 2**, bind Player 2's keyboard, and **left-click** with Player 2's mouse (or bind a controller).
  4. **The instant the last KBM instance binds its mouse**, MultiplayerPro automatically locks and hides the Windows cursor. Both players now have completely independent control of their own game windows.
- **Controller Players:**
  1. Open the MultiplayerPro binding menu on that instance, click **Bind Controller**, and press any button on that player's controller.
  2. Configure button mappings, **Hold (`HLD`) / Toggle (`TGL`)** modes for Sneak and Sprint, and stick/cursor settings under **Controls → Key Binds** and **Controller Tuning...**.

### 4. Play Together
- **Singleplayer LAN:** Open a world on one instance, press `Esc` → **Open to LAN**, and join from the other instance(s) via Multiplayer.
- **Servers:** Connect each instance to the same server as usual.

---

## Emergency Unbind (`F12`)

Need to click on Chrome, Discord, or your desktop?

> **Press `F12` on ANY keyboard at any time.**

This immediately unbinds all keyboards, mice, and controllers across all running instances and hands cursor control right back to Windows.

---

## How It Works Under the Hood

Standard Minecraft (and Windows) only supports one active cursor and one focused window at a time. MultiplayerPro solves this in four ways:

| Feature | How MultiplayerPro Handles It |
| :--- | :--- |
| **Separate Keyboards & Mice** | Uses the native **Win32 Raw Input API** to read hardware events directly by unique device handle, routing each player's physical hardware only to their bound Minecraft window. |
| **Dedicated Controller Input** | Reads GLFW gamepad and joystick states per bound instance, driving a virtual GUI cursor, on-screen keyboard, and direct container slot actions without needing window focus. |
| **No Pausing or Focus Loss** | Prevents Minecraft from pausing or dropping input when another window is clicked, allowing every instance to run at full responsiveness simultaneously. |
| **Smart Cursor Locking** | Each running instance tracks its bind state automatically. Once **every** open KBM instance has a mouse bound, MultiplayerPro engages Win32 `ClipCursor` and hides the OS cursor—preventing accidental clicks on the taskbar, desktop, or background apps. |

---

## Frequently Asked Questions (FAQ)

**My mouse is stuck and I can't click my desktop!**
Press **`F12`** on any keyboard. This is a hardcoded emergency unbind that instantly releases the Windows cursor and unbinds all active devices.

**Does this work on Mac or Linux?**
No. MultiplayerPro relies on Windows-specific Win32 APIs (`Raw Input` and `ClipCursor`), so it is Windows-only.

**Does the server need this mod?**
No. MultiplayerPro is 100% client-side.

**Can one player use a keyboard & mouse while another uses a controller?**
Yes! Each instance binds its own input devices independently, so you can mix KBM and controllers freely across instances.

**Does this work with large modpacks like All the Mods 10?**
Yes—MultiplayerPro is built for NeoForge `1.21.1` and works alongside large modpacks, including custom mod keybinds and container screens.

**Can I include this in my modpack?**
Yes! You are welcome to include MultiplayerPro in modpacks hosted on official platforms like Modrinth or CurseForge (as long as the mod file itself is not directly redistributed or modified).

---

## License

**All Rights Reserved** — Copyright (c) 2026 XxTheyLuvShyxX.
Free to download for personal use and to include in official Modrinth/CurseForge modpacks. Do not modify, reupload, or claim this mod or its source code as your own without permission.
