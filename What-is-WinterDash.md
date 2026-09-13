<p align="center">
  <b>A free, open-source gadget that watches your Victron Blue Smart charger — and tells you all is well.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Free%20%26%20open--source-2f855a?style=flat" alt="Free and open-source">
  <img src="https://img.shields.io/badge/DIY%20hobby%20project-0b3d59?style=flat" alt="DIY hobby project">
  <img src="https://img.shields.io/badge/GPL--3.0-0b3d59?style=flat" alt="GPL-3.0">
</p>

---

<details><summary>📖 On this page</summary>

- [What it does](#what-it-does)
- [What it is not](#what-it-is-not)
- [Is it for me?](#is-it-for-me)
- [About](#about)

</details>

It shows you the voltage, and whether it's charging, charged, or idle — without opening an app or standing over
the charger.

It's built for **winter storage**: you leave a car, motorcycle, or boat on a charger for months, and you'd like an
easy way to know all is well.

<p align="center">
  <img src="images/board-ttgo.png" alt="WinterDash on a small TTGO board showing a car and CHARGING" height="240">
  &nbsp;&nbsp;
  <img src="images/demo-web-dashboard.png" alt="WinterDash web dashboard in demo mode" height="240">
</p>
<p align="center"><sub>The little on-device screen, and the web page you open on your phone — both in demo mode.</sub></p>

> 🧪 **Try it without a charger — just flash it and play.** Demo mode runs a realistic, simulated charge cycle, so
> you can [flash a board](Install-and-update#flash-the-board) and see the whole thing working with no charger at all.

| At a glance | |
|---|---|
| **Reads** | Victron Blue Smart IP65 chargers (Bluetooth "Instant Readout") |
| **Shows on** | a little screen · a status light · a web page · Home Assistant |
| **For** | car / motorcycle / boat batteries on winter storage |
| **Cost** | **the software is free &amp; open-source** — you only bring your own ESP32 board (≈ €5–25) |

## What it does

<p align="center"><img src="images/how-it-works.png" alt="How WinterDash works: it reads the charger over Bluetooth and shows it on a little screen, your phone, and Home Assistant" width="520"></p>

- Reads your Victron Blue Smart charger over **Bluetooth** (its own "Instant Readout" broadcast) — no wires to the
  charger.
- Shows the readings on a **little screen**, or a **status light** plus a **web page** on your phone.
- Optionally appears in **[Home Assistant](Home-Assistant)**.
- Looks after itself and shows you if something needs attention — see [Reading your WinterDash](Reading-your-WinterDash).

## What it is not

- **Not a Victron product**, and not affiliated with Victron Energy. It only *reads* the charger's public
  broadcast — it can't control the charger.
- **Not a safety device.** It's a convenience gadget for a quick status check — don't rely on it for anything
  critical.

## Is it for me?

- **Just want to use one someone set up for you?** → [Reading your WinterDash](Reading-your-WinterDash).
- **Want to build or flash your own?** → [Boards](Boards) (and [Chargers](Chargers)).
- **Board or charger not on the list?** → [Request a board or charger](Request-a-board-or-charger).

## About

WinterDash is a **free, open-source hobby project**. Its author built and tested it — as architect, tester and
product owner — **with Claude 4.8** as a coding helper.

It's built on other people's open-source work, above all:

- **Fabian Schmidt's [esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble)** — decodes the
  Victron broadcast.
- **[ESPHome](https://esphome.io)** and **[LVGL](https://lvgl.io)** — the firmware and display framework.

Full credits and licence: **[CREDITS](https://github.com/witekin/winterdash/blob/main/CREDITS.md)** · **[GPL-3.0](https://github.com/witekin/winterdash/blob/main/LICENSE)**.
