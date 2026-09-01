<p align="center">
  <b>Buy a cheap board, flash free software, pair your charger once.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Free%20software-2f855a?style=flat" alt="Free software">
  <img src="https://img.shields.io/badge/No%20soldering-0b3d59?style=flat" alt="No soldering">
  <img src="https://img.shields.io/badge/One%20USB%20cable-0b3d59?style=flat" alt="One USB cable">
</p>

---

> 🛠️ **This page is for building or flashing your own.** If someone gave you a device and you just want to use
> it, you don't need any of this — head to **[Reading your WinterDash](Reading-your-WinterDash)** instead.

## What it takes

Getting your own WinterDash going is three steps:

1. **Buy a board** — roughly **€15–20** for the TTGO (with a screen) or **€7–10** for a screenless ESP32.
   *(Ballpark, on the higher side with typical shipping/customs — often cheaper if you shop around.)*
2. **Flash it** — one USB cable. A one-click browser installer is coming; a manual flow works today. See
   [Install & update](Install-and-update#flash-the-board).
3. **Pair your charger** once — enter its Instant Readout key. See
   [Connecting your charger](Connecting-your-charger).

Then it runs on its own — glance at the screen, the web page, or Home Assistant whenever you like.

## Chargers

WinterDash reads **[Victron Blue Smart IP65](https://www.victronenergy.com/chargers/blue-smart-ip65-charger)**
chargers over their built-in Bluetooth "Instant Readout" broadcast. *(Product page linked for reference.)*

| Charger | Status |
|---|---|
| Blue Smart IP65s 12/5 (and similar IP65 models) | **Verified** — tested through a full charge cycle (Bulk → Absorption → Float). |
| Other Blue Smart IP65 variants (6 / 12 / 24 V, various amps) | **Expected to work** — same broadcast format; not every one individually tested. |

*Rule of thumb: if your charger offers "Instant Readout" in VictronConnect (firmware 3.61 or newer), it will very
likely work. The broadcast carries voltage, current, and the charge stage — but many IP65 models (including the
tested 12/5) send no temperature, so that reading may stay blank. That's normal (see
[Reading your WinterDash](Reading-your-WinterDash)).*

## Boards

WinterDash runs on a few inexpensive ESP32 boards. Pick based on whether you want a screen on the device itself.

| Board | What you get | Status |
|---|---|---|
| **LilyGO TTGO T-Display** — ESP32, 1.14" colour screen, 2 buttons, **16 MB** flash | An on-device **screen**: read the charger without reaching for a phone. | **Shipping** — the main, fully-tested board. |
| **LilyGO TTGO T-Display (4 MB)** — the same board with less flash | Same screen and features as the 16 MB — just less room for saved banner images (**1 custom banner** instead of 10). | **Build-validated** — compiles and fits; not yet flash-tested on a 4 MB unit. |
| **A screenless ESP32 dev board** — ESP32-WROOM-32, **4 MB** flash | A **status light** + the web page (and Home Assistant). The cheapest option. | **Proven** — fully working, no screen. |
| **CYD (ESP32-2432S028R)** — 2.8" touch screen, **4 MB** flash | A richer **touch** screen. | **Coming soon** — not ready yet. |

**Where to buy** (search these on Amazon / AliExpress):

- **TTGO T-Display** *(≈ €15–20)* → search *"LilyGO TTGO T-Display ESP32 1.14 inch"*. Comes in **4 MB** and **16 MB** — the **16 MB** is the fully-tested one (and holds more saved banners).
- **Screenless ESP32** *(≈ €7–10)* → search *"ESP32 WROOM-32 DevKitC 38-pin"* (also *"ESP32-DevKitC"* / *"NodeMCU-32S"*).
- **CYD** *(≈ €20–25)* → search *"ESP32-2432S028R"* or *"Cheap Yellow Display 2.8"* — not ready yet, listed for reference.

> 💡 **Clones may work — test them yourself.** Cheaper TTGO clones (e.g. TENSTAR, ~€10) use the same reference
> design and will likely run WinterDash, but we haven't verified one — so treat a clone as buy-and-try. Want a
> specific board confirmed? [Lend or send it](What-is-WinterDash#want-another-board-or-charger-supported).

**USB chip → driver:** the TTGO uses a **CP2102** (CP210x driver); generic ESP32 boards use a **CP2102 or CH340**.
Driver links are in [Install & update](Install-and-update#flash-the-board).

<p align="center">
  <img src="images/board-ttgo.png" alt="LilyGO TTGO T-Display running WinterDash" height="240">
  &nbsp;&nbsp;
  <img src="images/board-headless.png" alt="A screenless ESP32-WROOM-32 dev board" height="240">
</p>
<p align="center"><sub>Left: the TTGO T-Display (on-device screen). Right: a screenless ESP32-WROOM-32.</sub></p>
<!-- optional: a short YouTube walkthrough link goes here once recorded -->

## Want another board or charger supported?

Lending or sending the hardware is the way to get it built *and* tested for real — details and how to reach out
are on the **[About page](What-is-WinterDash)**.

---

Next: **[Install & update](Install-and-update)** to flash one.

*WinterDash is a hobby project and is not affiliated with Victron Energy.*
