<p align="center">
  <img src="https://img.shields.io/badge/Shipping-2f855a?style=flat" alt="Shipping">
  <img src="https://img.shields.io/badge/Touch%20screen-0b3d59?style=flat" alt="Touch screen">
  <img src="https://img.shields.io/badge/RGB%20light-0b3d59?style=flat" alt="RGB light">
  <img src="https://img.shields.io/badge/4%20MB-6b7280?style=flat" alt="4 MB flash">
</p>

<p align="center"><b>The CYD — "Cheap Yellow Display" — the roomiest WinterDash screen: a cheap 2.8" touch display, all in one board.</b></p>

<details><summary>📖 On this page</summary>

- [At a glance](#at-a-glance)
- [How it looks](#how-it-looks)
- [Good to know](#good-to-know)
- [Flash it and update](#flash-it-and-update)
- [Tested on](#tested-on)

</details>

> 👋 Given a ready-made device? You don't need this page → **[Reading your WinterDash](Reading-your-WinterDash)**.

## At a glance

| | CYD |
|---|---|
| **Screen** | 2.8" touch, 240×320 |
| **Navigate** | tap (no buttons) |
| **Status light** | RGB, 4 levels |
| **Auto-brightness** | ✅ (light sensor) |
| **Web + Home Assistant** | ✅ |
| **One-click OTA update** | ❌ → [USB](#flash-it-and-update) |
| **Saved banners** | 1 |
| **Buy** | ≈ €20–25 · *"ESP32-2432S028R"* |

<p align="center"><img src="images/cyd-photo.png" alt="The CYD running WinterDash" width="300"></p>
<p align="center"><sub>The CYD — screen, touch, and light in one board.</sub></p>

*Comparing boards? The full side-by-side is on **[Boards](Boards)**.*

## How it looks

<p align="center"><img src="images/cyd-screen-cycle.gif" alt="The CYD running the demo — dashboard, screensaver and the RGB status light" width="300"></p>

- **Charger status** reads big on screen — and the **RGB light** echoes it across the garage: 🟢 charged · 🟠 charging · 🔵 idle · 🔴 fault.
- **Tap** to move between pages · **auto-dims** in the dark · a network problem shows a plain **"NETWORK FAULT"** screen and recovers on its own.
- First-time setup, resets, and banners work like every board → **[Reading your WinterDash](Reading-your-WinterDash)**.

<!-- optional: ▶ a short YouTube walkthrough link goes here once recorded -->

## Good to know

*Every board behaves a little differently — here's how this one does. None of these stop it working.*

<details><summary>💤 The web page can feel a touch less smooth on a cold open</summary>

**Why** — less spare memory (no PSRAM), so a big first web-load is tighter than the TTGO.
**What to do** — nothing; it never freezes or bricks and recovers on its own — and **the on-device screen always stays smooth**.

</details>

<details><summary>🔌 Updates come over USB, not one-click over-the-air</summary>

**Why** — over-the-air upload is switched off here to stay rock-solid on tight memory.
**What to do** — the device still *tells* you when an update is out; re-flash with the same [browser flasher](#flash-it-and-update).

</details>

<details><summary>🔵 The RGB light comes on only once the screen has dimmed</summary>

**Why** — a lit screen is already the cue, so the light stays dark while the screen is bright (a **fault** always shows, screen lit or not).
**What to do** — nothing; in the dark it **breathes gently** in the status colour and fades right down between breaths. A dark light next to a bright screen is normal, not a fault.

</details>

**Live issues for this board:**

[![Open CYD issues](https://img.shields.io/github/issues/witekin/winterdash/board-cyd?label=open%20issues&color=0b3d59)](https://github.com/witekin/winterdash/issues?q=is%3Aissue+is%3Aopen+label%3Aboard-cyd)

## Flash it and update

> 🛠️ A maker section — skip it if your device is already set up.

1. Plug in over USB (the CYD uses a **CP2102** chip → CP210x driver).
2. Open the flasher — **[Flash it (CYD pre-selected)](https://witekin.github.io/winterdash/flash/?board=esp32-cyd)** — and follow the one-click steps.
3. Pair your charger → **[Connecting your charger](Connecting-your-charger)**.

**Updates:** over USB (same flasher) — the dashboard notifies you when a new version exists. Reach the device at `winterdash-a1b2c3.local` (each unit names itself; read it off the Network screen).

<details><summary>🖨️ Enclosure / 3D-print</summary>

<!-- OPTIONAL per board — only when a case design exists. Maintainer has a CYD enclosure design planned. -->
A printable case for the CYD is in the works — print files + a photo will land here. *(Placeholder.)*

</details>

<details><summary>🔧 Specs &amp; build (for makers)</summary>

| Spec | CYD |
|---|---|
| SoC / PSRAM | ESP32 (classic) / none |
| Flash · app · storage | 4 MB · 1.81 MB ×2 dual-OTA · 320 KB |
| Screen · touch | 2.8" ILI9341 240×320 · resistive XPT2046 |
| Buttons · light | — (touch) · RGB (4-level) + ambient sensor |

**Build:** master `esphome/esp32-cyd.yaml` · packages `core + board_esp32_cyd + display_cyd + input_cyd_touch + led_cyd_rgb` + producers · `partitions_esp32_cyd.csv`. → [Build from source](Build-from-source).

</details>

## Tested on

**Charger:** Victron **Blue Smart IP65s 12/5** (fw 3.65), through a real charge cycle.
**Verified on hardware:** full UI, splash, screensaver, touch nav, Wi-Fi onboarding, RGB light, auto-brightness, custom banner, web + Home Assistant — plus a live car-charge field test.
**Maturity: Shipping** — a supported board with the two documented behaviours above; it degrades the *web*, never the screen, and self-heals.

---

Next: **[Flash one](https://witekin.github.io/winterdash/flash/?board=esp32-cyd)** · or **[compare the boards](Boards)**.
