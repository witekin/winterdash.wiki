<p align="center">
  <b>A free, open-source gadget that watches your Victron Blue Smart charger — and tells you all is well.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Free%20%26%20open--source-2f855a?style=flat" alt="Free and open-source">
  <img src="https://img.shields.io/badge/DIY%20hobby%20project-0b3d59?style=flat" alt="DIY hobby project">
  <img src="https://img.shields.io/badge/GPL--3.0-0b3d59?style=flat" alt="GPL-3.0">
</p>

---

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

## What it does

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
- **Want to build or flash your own?** → [Supported chargers & boards](Supported-chargers-and-boards).

## Want another board or charger supported?

WinterDash is tested only on the hardware the author owns. Want a different ESP32 board or Victron charger added?

- 🔧 **Lend or send the hardware** — the one thing that lets a port be built *and* tested on the real device.
  (Free hobby project — donated hardware directly funds the work.)
- 💬 **Say hi first on [GitHub](https://github.com/witekin/winterdash/discussions)** — a discussion or issue, *before* sending anything.
  Via GitHub, not email.

## About

WinterDash is a **free, open-source hobby project**. Its author built and tested it — as architect, tester and
product owner — **with Claude 4.8** as a coding helper.

It's built on other people's open-source work, above all:

- **Fabian Schmidt's [esphome-victron_ble](https://github.com/Fabian-Schmidt/esphome-victron_ble)** — decodes the
  Victron broadcast.
- **[ESPHome](https://esphome.io)** and **[LVGL](https://lvgl.io)** — the firmware and display framework.

Full credits and licence: **[CREDITS](https://github.com/witekin/winterdash/blob/main/CREDITS.md)** · **[GPL-3.0](https://github.com/witekin/winterdash/blob/main/LICENSE)**.
