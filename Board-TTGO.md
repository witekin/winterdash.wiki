<p align="center">
  <img src="https://img.shields.io/badge/Shipping-2f855a?style=flat" alt="Shipping">
  <img src="https://img.shields.io/badge/Recommended-2f855a?style=flat" alt="Recommended">
  <img src="https://img.shields.io/badge/Colour%20screen-0b3d59?style=flat" alt="Colour screen">
  <img src="https://img.shields.io/badge/2%20buttons-0b3d59?style=flat" alt="2 buttons">
  <img src="https://img.shields.io/badge/16%20MB-6b7280?style=flat" alt="16 MB flash">
</p>

<p align="center"><b>The main WinterDash board — a crisp 1.14" screen and two buttons, fully tested through a real charge cycle.</b></p>

<details><summary>📖 On this page</summary>

- [At a glance](#at-a-glance)
- [How it looks](#how-it-looks)
- [Good to know](#good-to-know)
- [Flash it and update](#flash-it-and-update)
- [Tested on](#tested-on)

</details>

> 👋 Given a ready-made device? You don't need this page → **[Reading your WinterDash](Reading-your-WinterDash)**.

## At a glance

| | TTGO T-Display |
|---|---|
| **Screen** | 1.14" colour, 240×135 |
| **Navigate** | 2 buttons |
| **Status light** | — (the screen is the indicator) |
| **Auto-brightness** | ❌ → manual idle-dim (OFF / LOW / MED / HIGH) |
| **Web + Home Assistant** | ✅ |
| **One-click OTA update** | ✅ |
| **Saved banners** | 10 *(16 MB)* · 1 *(4 MB)* |
| **Buy** | from ≈ €10 *(≈ €10–20)* · *"LilyGO TTGO T-Display"* |

<p align="center"><img src="images/board-ttgo.png" alt="The TTGO T-Display running WinterDash" width="300"></p>
<p align="center"><sub>The TTGO T-Display — screen, two buttons, and 16 MB of room for saved banners.</sub></p>

*Comparing boards? The full side-by-side is on **[Boards](Boards)**.*

## How it looks

<p align="center"><img src="images/ttgo-screen-cycle.gif" alt="The TTGO T-Display running the demo — a charge cycle on the little screen" width="300"></p>

- **Charger status** reads big on the screen — a voltage and a plain word (Charging / Charged / Idle).
- **Two buttons** page between the dashboard, charger detail, network, and system screens · the screen **dims on idle** (set the level in Settings) · a network problem shows a plain **"NETWORK FAULT"** screen and recovers on its own.
- First-time setup, resets, and banners work like every board → **[Reading your WinterDash](Reading-your-WinterDash)**.

<!-- optional: ▶ a short YouTube walkthrough link goes here once recorded -->

## Good to know

*Every board behaves a little differently — here's how this one does. None of these stop it working.*

<details><summary>🔆 Brightness is manual, not automatic</summary>

**Why** — the TTGO has no light sensor, so it can't auto-dim to the room like the CYD does.
**What to do** — nothing needed; pick a fixed idle-dim level (OFF / LOW / MED / HIGH) in **Settings → WinterDash**.

</details>

<details><summary>💡 No status light — the screen is the indicator</summary>

**Why** — the TTGO board has no spare user LED; the screen shows everything instead.
**What to do** — read the status word on screen. (The screenless board uses a light because it has no screen.)

</details>

<details><summary>💾 The 4 MB variant saves one banner, not ten</summary>

**Why** — the same board also comes with **4 MB** of flash instead of 16 MB, so there's room for **1** custom banner rather than 10. Everything else — screen, features, web, Home Assistant — is identical.
**What to do** — nothing; if you want lots of saved banners, choose the **16 MB**. Flash the 4 MB with its own link below.

</details>

**Live issues for this board:**

[![Open TTGO issues](https://img.shields.io/github/issues/witekin/winterdash/board-ttgo?label=open%20issues&color=0b3d59)](https://github.com/witekin/winterdash/issues?q=is%3Aissue+is%3Aopen+label%3Aboard-ttgo)

## Flash it and update

> 🛠️ A maker section — skip it if your device is already set up.

1. Plug in over USB (the TTGO uses a **CP2102** chip → CP210x driver).
2. Open the flasher — **[Flash it (16 MB pre-selected)](https://witekin.github.io/winterdash/flash/?board=esp32-tdisplay-16mb)** — and follow the one-click steps. *(Got the 4 MB variant? **[Flash the 4 MB](https://witekin.github.io/winterdash/flash/?board=esp32-tdisplay-4mb)** instead.)*
3. Pair your charger → **[Connecting your charger](Connecting-your-charger)**.

**Updates:** one-click **over-the-air** — the dashboard tells you when a new version is out, and you flash it from the same browser installer or the device's own update page. Reach the device at `winterdash-a1b2c3.local` (each unit names itself; read it off the Network screen).

<details><summary>🔧 Specs &amp; build (for makers)</summary>

| Spec | 16 MB | 4 MB |
|---|---|---|
| SoC / PSRAM | ESP32 (classic) / none | ESP32 (classic) / none |
| Flash · app · storage | 16 MB · 3 MB ×2 dual-OTA · ~9.9 MB | 4 MB · 1.81 MB ×2 dual-OTA · 320 KB |
| Screen · buttons | 1.14" ST7789 240×135 (`mipi_spi` T-DISPLAY) · 2 | same · 2 |
| Baked banner set | full | Battery only (fits the 4 MB slot) |

**Build:** master `esphome/esp32-tdisplay-16mb.yaml` · packages `core + board_esp32_tdisplay_16mb + display_tdisplay + input_tdisplay_2btn` + producers · `partitions_esp32_tdisplay_16mb.csv`.
**4 MB variant:** master `esp32-tdisplay-4mb.yaml` · `board_esp32_tdisplay_4mb` · `partitions_esp32_tdisplay_4mb.csv` (same display/input packages). → [Build from source](Build-from-source).

</details>

## Tested on

**Charger:** Victron **Blue Smart IP65s 12/5** (fw 3.65), through a full charge cycle (Bulk → Absorption → Float).
**Verified on hardware (16 MB):** full UI, splash, screensaver, two-button nav, Wi-Fi onboarding, idle-dim, custom banners, web + Home Assistant, over-the-air updates.
**Maturity: Shipping** — the main, recommended board. The **4 MB** variant is **Build-validated** (compiles and fits; not yet flash-tested on a 4 MB unit).

---

Next: **[Flash one](https://witekin.github.io/winterdash/flash/?board=esp32-tdisplay-16mb)** · or **[compare the boards](Boards)**.
