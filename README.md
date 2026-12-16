# bright keys.

<p align="center">
  <img src="https://raw.githubusercontent.com/alaska14/brightkeys/main/docs/BrightKeys-Final-Card.png" alt="bright keys. by MonoLab" width="700">
</p>

<p align="center">
  <b>Restore dedicated keyboard backlight control to F5 and F6 on Apple Silicon MacBooks.</b><br>
  No drivers, no daemons · ~0% CPU · Native macOS HID remapping.
</p>

<p align="center">
  <a href="https://monolabapps.gumroad.com/l/brightkeys"><img src="https://img.shields.io/badge/Get_it_on_Gumroad-%242.99-FF90E8?style=flat-square&logo=gumroad" alt="Get it on Gumroad"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square" alt="License: MIT"></a>
</p>

---

## The Problem

On Apple Silicon MacBooks (M1, M2, M3, M4), Apple removed the dedicated keyboard backlight keys and replaced them with **Dictation (F5)** and **Focus Mode (F6)**. 

To get their keys back, users have historically had to install bloated tools like Karabiner-Elements—which run four separate background daemons, install virtual drivers, and drain battery life.

## The Solution

**bright keys.** restores native hardware keyboard backlight control to your F5 and F6 keys with **zero background bloat**:

* **F5 (Dictation / Mic)** $\rightarrow$ **Dims Keyboard Backlight** (`illumination_down`)
* **F6 (Focus / Moon)** $\rightarrow$ **Increases Keyboard Backlight** (`illumination_up`)

---

## Highlights

* **No Drivers, ~0% CPU:** Uses macOS's built-in HID key remapping (the same mechanism as `hidutil`). A tiny invisible helper (~10 MB RAM, idle) re-applies the mapping after wake.
* **Persistent Across Reboots:** Starts automatically with macOS so your keys always work.
* **Sleep & Wake Resilient:** Automatically re-arms when waking from sleep or connecting external displays.
* **Zero Menu Bar Clutter:** No menu bar or Dock icon. Open BrightKeys again to get a Keep Running / Quit dialog.
* **Plays Nice With Your Remaps:** Only adds its own F5/F6 mappings and leaves any existing key remaps untouched.

> **Tip:** If F5 still triggers Dictation, set System Settings → Keyboard → Dictation → Shortcut to **Off**.

---

## 🔔 Updates & Bug Reports

Reopen the app and its *Keep Running / Quit* dialog also offers **Update…** once a newer version is known, plus **Report a Bug…**, which opens a pre-filled issue with your app version, macOS build and Mac model already in it.

## Installation

> **Downloads:** [Gumroad](https://monolabapps.gumroad.com/l/brightkeys) is the canonical download. Each GitHub release also carries the same DMG next to a `.sha256` file — check it with `shasum -a 256 -c <name>.dmg.sha256`.


### Get BrightKeys on Gumroad (recommended)
**[monolabapps.gumroad.com/l/brightkeys](https://monolabapps.gumroad.com/l/brightkeys)** gives you the ready-to-use app as a DMG for **$2.99**, plus future updates — or get all four utilities together in the **[MonoLab 4-App Bundle](https://monolabapps.gumroad.com/l/suite)**. Open the DMG and drag `BrightKeys.app` to `/Applications`.

> **First launch:** MonoLab apps are not notarized by Apple yet. If macOS says the app can't be verified, right-click the app → **Open** (or System Settings → Privacy & Security → **Open Anyway**) once.

### Build from source
BrightKeys is open source (MIT). If you prefer to build it yourself, you need Apple's Command Line Tools (`xcode-select --install`):
```bash
git clone https://github.com/alaska14/brightkeys.git
cd brightkeys
./build.sh          # creates build/BrightKeys.app
```

### Uninstall
Open BrightKeys → **Quit BrightKeys** (this gives F5/F6 back to Apple's defaults), then drag it to the Trash and remove it from System Settings → General → Login Items.

---

## Part of the MonoLab Suite

Explore the full **[MonoLab](https://alaska14.github.io/monolab/)** native macOS utility suite — or get all four apps together in the **[MonoLab 4-App Bundle ($6.99, save 40%)](https://monolabapps.gumroad.com/l/suite)**, or install via **[Homebrew](https://github.com/alaska14/homebrew-monolab)** (`brew tap alaska14/monolab && brew trust alaska14/monolab`):

* **[ChargeWatts](https://github.com/alaska14/chargewatts)** ([page](https://alaska14.github.io/monolab/chargewatts.html) · [MacBase](https://macbase.app/apps/chargewatts)) — Native battery replacement showing live charging wattage and current draw.
* **[BrightKeys](https://github.com/alaska14/brightkeys)** ([page](https://alaska14.github.io/monolab/brightkeys.html) · [MacBase](https://macbase.app/apps/brightkeys)) — Restore F5/F6 keyboard backlight keys on Apple Silicon.
* **[FoldAwake](https://github.com/alaska14/foldawake)** ([page](https://alaska14.github.io/monolab/foldawake.html) · [MacBase](https://macbase.app/apps/foldawake)) — Keep your MacBook awake with the lid shut.
* **[CleanKeys](https://github.com/alaska14/cleankeys)** ([page](https://alaska14.github.io/monolab/cleankeys.html) · [MacBase](https://macbase.app/apps/cleankeys)) — Adjust volume & brightness without the on-screen HUD popups.

[Gumroad](https://monolabapps.gumroad.com) · [Affiliates (30% / 50%)](https://monolabapps.gumroad.com/affiliates)

---

## License

[MIT License](LICENSE). Crafted with precision for macOS.
