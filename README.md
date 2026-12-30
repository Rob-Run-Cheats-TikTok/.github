<p align="center"><a href="#features">Features</a> · <a href="#overview">Overview</a> · <a href="#choose">Why Choose</a> · <a href="#use">Why Use It</a> · <a href="#install">Install</a> · <a href="#fix">Fixes</a> · <a href="#faq">FAQ</a> · <a href="#keywords">Keywords</a></p>

<h1 align="center">🎯 Rob Run Cheats TikTok</h1>

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Rob_Run_Cheats_TikTok-blue?style=for-the-badge" alt="Download Rob Run Cheats TikTok" height="52"></a></p>

<p align="center"><b>Streamproof by default — built for clips, not for showing the panel.</b></p>
<p align="center"><sub>Rob Run · 2026 edition · Windows 10 / 11 · 64-bit</sub></p>

A Rob Run cheat build tuned for recording: streamproof rendering on by default, a compact layout that survives vertical crops, and clip-friendly settings that keep the overlay out of the capture while markers stay active.

> **What this is:** Rob Run Cheats TikTok — an external build for **Rob Run** on Windows, configured through plain text beside the executable, with every module as an independent toggle and nothing written outside its own folder.

| | |
|---|---|
| Product | Rob Run Cheats TikTok |
| Type | External tool for Roblox |
| Game | Rob Run |
| Platform | Windows 10 / 11, 64-bit |
| Edition | 2026 |
| Status | Concept build |

---

<a id="features"></a>
## ✨ Key Features

Four tab groups, eight options each.

<details>
<summary><b>🎥 Recording</b> — 8 options</summary>

- Frame-time readout so a clip does not stutter
- Capture-friendly contrast presets
- Clip start and stop hotkeys
- Compact marker layout for vertical crops
- 9:16 safe-area guide overlay
- Overlay auto-hide when a recorder is detected
- Streamproof rendering enabled by default
- Per-recorder profile slots

</details>

<details>
<summary><b>🎯 Combat</b> — 8 options</summary>

- Silent aim option that lands hits without a visible snap
- Humanized micro-movement instead of a hard snap
- Hitbox priority — head, chest, nearest visible part
- Close-range deadzone to stop overshoot on adjacent targets
- Visibility check so the assist never engages through geometry
- Target switching behaviour — nearest, lowest health, first seen
- Aimbot with an adjustable FOV radius in pixels
- Smoothing curve expressed in milliseconds of travel time

</details>

<details>
<summary><b>👁️ Awareness</b> — 8 options</summary>

- Last-known-position ghosts that fade after a few seconds
- Streamproof rendering so the overlay stays out of captures
- Skeleton rendering with joint points
- Glow outline as an alternative to filled boxes
- Visibility state — visible, occluded, last known
- Player boxes with health bars
- Minimal mode — two colours, boxes only, one hotkey
- Draw distance slider instead of one fixed range

</details>

<details>
<summary><b>🎛️ Panel</b> — 8 options</summary>

- Hotkey editor with conflict detection
- Config export and import as a single file
- Portable folder layout — move it, back it up, delete it
- Panel opened with one key, no injection dialog
- No account, no key, no subscription screen
- Log viewer with severity filtering
- Panel scale, opacity and theme controls
- Profiles storing the whole layout, not one tab

</details>

---

<a id="overview"></a>
## 📖 Overview

Recording changes the requirements. A layout tuned for a 16:9 monitor usually crops badly into a 9:16 frame, and an overlay left visible in the capture is the fastest way to get a clip reported. This build flips the defaults: streamproof on, compact markers, and a safe-area guide so the important part of the screen survives the crop.

The overlay is a separate process. It reads what it needs, draws over the game window, and writes only to `config/` and `logs/` inside its own folder. Nothing is written into the Roblox client and no game file is replaced — which is why removal is a directory delete.

**Status:** concept build. Roblox updates its client frequently, so behaviour follows the current build rather than a fixed version, and a value a patch changes has to be re-checked in the config.

---

<a id="choose"></a>
## 🏆 Why Choose Rob Run Cheats TikTok?

- ✅ **Every module is a toggle** — nothing is bundled into an opaque preset.
- ✅ **Plain-text config** — read it, diff it, back it up in an editor.
- ✅ **Saved profiles** — the layout is restored, not rebuilt.
- ✅ **Panic key** — one press resets every module.
- ✅ **No account, no key** — nothing to log into.
- ✅ **Clean removal** — one folder, no registry, no service.

| | Rob Run Cheats TikTok | Generic script dump |
|---|---|---|
| Configurable values | Yes, in plain text | Hardcoded |
| Profiles | Yes | No |
| Panic key | Yes | Rarely |
| Removal | Delete the folder | Manual |

---

<a id="use"></a>
## 🎯 Why Use It?

- **You set it up once.** Save the profile and every later session restores the same layout.
- **You change playstyle.** A hotkey swaps profiles without a menu walk.
- **You tune by feel.** Every value is a real unit — pixels, milliseconds, studs — not an abstract slider.
- **You share a PC.** Profiles are per user, so two setups coexist in one folder.
- **Something breaks.** The panic key resets everything, and the config is one text edit from a known-good state.

---

<a id="install"></a>
## 📥 How to Install

```text
1. Use the Download button at the top of this page
2. Extract outside Program Files
3. Right-click Loader.exe -> Run as Administrator
4. Launch Roblox and join Rob Run
5. Press the menu key, enable one module, save the profile
```

- Not into Program Files — the loader writes to its own `config/`.
- Antivirus exclusions if the loader is flagged.
- Keep a default profile as an untouched baseline.

---

<a id="fix"></a>
## 🛠️ Troubleshooting

| Problem | Fix |
|---|---|
| Loader does not open | Run as Administrator; add the folder to antivirus exclusions |
| Overlay not visible | Start the loader before Roblox |
| Menu key does nothing | The bind was changed — reset `keys.ini` |
| Settings not saved | The folder is read-only; move it out of Program Files |
| Nothing works after an update | A patch shifted values; check for a refreshed build |
| Game stutters with the panel open | Lower the overlay refresh rate |

---

<a id="faq"></a>
## ❓ FAQ

**What does streamproof mean?**
The overlay is not captured by recording software, while the modules stay active. It is a rendering setting, not a separate mode.

**Will the overlay show in my clip?**
Not with streamproof enabled. Turn it off only if you intend the panel to appear.

**Why a 9:16 safe area?**
Because TikTok crops to vertical. The guide shows what survives the crop before you record.

**Does it hurt performance?**
Streamproof rendering is a different capture path, not an extra render pass — the cost is close to the normal overlay.

**Can I keep a profile per recorder?**
Yes, and switching is a hotkey.

**How do I remove it?**
Delete the folder. Nothing is registered system-wide.

---

<a id="keywords"></a>
## 🔍 SEO Keywords

rob-run-cheats-tiktok, rob-run-tiktok, rob-run-streamproof, rob-run-clips, rob-run-streamproof-cheats, rob-run-tiktok-hack, rob-run-cheats-2026, rob-run-recording-cheats

rob-run-vertical-overlay, rob-run-safe-area, rob-run-clip-settings, rob-run-streamproof-overlay, rob-run-cheats-tiktok-download, rob-run-tiktok-clips, rob-run-cheats-guide, rob-run-overlay-recording

---

<p align="center"><a href="https://h1.nu/1K0jQ"><img src="https://img.shields.io/badge/Download-Rob_Run_Cheats_TikTok-blue?style=for-the-badge" alt="Download Rob Run Cheats TikTok" height="52"></a></p>

<p align="center"><sub>Rob Run Cheats TikTok · 2026 edition</sub></p>
