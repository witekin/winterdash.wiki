<p align="center">
  <b>Buy a cheap board, flash free software, pair your charger once.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Free%20software-2f855a?style=flat" alt="Free software">
  <img src="https://img.shields.io/badge/No%20soldering-0b3d59?style=flat" alt="No soldering">
  <img src="https://img.shields.io/badge/One%20USB%20cable-0b3d59?style=flat" alt="One USB cable">
</p>

---

<details><summary>📖 On this page</summary>

- [What it takes](#what-it-takes)
- [Pick a board](#pick-a-board)
- [Want another board or charger supported?](#want-another-board-or-charger-supported)

</details>

> 🛠️ **This page is for building or flashing your own.** If someone gave you a device and you just want to use
> it, you don't need any of this — head to **[Reading your WinterDash](Reading-your-WinterDash)** instead.

## What it takes

Getting your own WinterDash going is three steps:

1. **Buy a board** — from about **€10** for a TTGO (with a screen), or about **€5** for a screenless ESP32.
   *(Ballpark — often cheaper if you shop around, a little more with shipping/customs.)*
2. **Flash it** — one USB cable, in your browser: a one-click installer or a manual flow. See
   [Install & update](Install-and-update#flash-the-board).
3. **Pair your charger** once — enter its Instant Readout key. See
   [Connecting your charger](Connecting-your-charger).

Then it runs on its own — glance at the screen, the web page, or Home Assistant whenever you like.

## Pick a board

WinterDash runs on a few inexpensive ESP32 boards. Pick by whether you want a screen — then **open its page** for
the full details, photos, and flash link.

| Board | Best for |
|---|---|
| **[TTGO T-Display](Board-TTGO)** — 1.14" screen, 2 buttons | Reading on the device itself. The main, recommended board. |
| **[Screenless ESP32](Board-headless)** — status light + web page | The cheapest build; web + Home Assistant only. |
| **[CYD](Board-CYD)** — 2.8" touch screen | A roomier touch screen, all in one board. |

**Side by side:**

| | [TTGO T-Display](Board-TTGO) | [Screenless](Board-headless) | [CYD](Board-CYD) |
|---|---|---|---|
| **Screen** | 1.14" · 2 buttons | — | 2.8" touch |
| **Status light** | — | mono LED | RGB |
| **Update** | over-the-air | over-the-air | USB only |
| **Saved banners** | 10 *(16 MB)* | 2 | 1 |
| **Price** | ≈ €10–20 | ≈ €5–10 | ≈ €20–25 |

<details><summary>🛒 Where to buy &amp; which USB driver</summary>

Search these on Amazon / AliExpress:

- **TTGO T-Display** *(≈ €10–20)* → search *"LilyGO TTGO T-Display ESP32 1.14 inch"*. Comes in **4 MB** and **16 MB** — the **16 MB** is the fully-tested one (and holds more saved banners).
- **Screenless ESP32** *(≈ €5–10)* → search *"ESP32 WROOM-32 DevKitC 38-pin"* (also *"ESP32-DevKitC"* / *"NodeMCU-32S"*).
- **CYD** *(≈ €20–25)* → search *"ESP32-2432S028R"* or *"Cheap Yellow Display 2.8"*.

**USB chip → driver:** the TTGO uses a **CP2102** (CP210x driver); generic ESP32 boards use a **CP2102 or CH340**.
Driver links are in [Install &amp; update](Install-and-update#flash-the-board).

</details>

> 💡 **Clones may work — test them yourself.** Cheaper TTGO clones (e.g. TENSTAR, ~€10) use the same reference
> design and will likely run WinterDash, but we haven't verified one — so treat a clone as buy-and-try. Want a
> specific board confirmed? [Lend or send it](Request-a-board-or-charger).

<p align="center">
  <img src="images/board-ttgo.png" alt="LilyGO TTGO T-Display running WinterDash" height="200">
  &nbsp;&nbsp;
  <img src="images/board-headless.png" alt="A screenless ESP32-WROOM-32 dev board" height="200">
  &nbsp;&nbsp;
  <img src="images/cyd-photo.png" alt="CYD 2.8-inch touch board (ESP32-2432S028R) running WinterDash" height="200">
</p>
<p align="center"><sub>Left: the TTGO T-Display. Middle: a screenless ESP32-WROOM-32. Right: the CYD 2.8" touch board.</sub></p>
<!-- optional: a short YouTube walkthrough link goes here once recorded -->

## Want another board or charger supported?

Lending or sending the hardware is the way to get it built *and* tested for real — see
**[Request a board or charger](Request-a-board-or-charger)**. Charger compatibility lives on **[Chargers](Chargers)**.

---

Next: pick a board above, then **[Install & update](Install-and-update)** to flash it.
