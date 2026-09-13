<p align="center">
  <b>Something not working? Start here.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Start%20here-2f855a?style=flat" alt="Start here">
  <img src="https://img.shields.io/badge/Common%20fixes-0b3d59?style=flat" alt="Common fixes">
</p>

---

<details><summary>📖 On this page</summary>

- [Flashing](#flashing)
- [First-time setup](#first-time-setup)
- [Charger](#charger)
- [Home Assistant](#home-assistant)
- [Starting over / updating](#starting-over--updating)

</details>

Most issues are one of a few things. **Tap the closest question** to open its fix.

## Flashing

<details><summary><strong>The installer doesn't see my board / won't connect</strong></summary>

Almost always the **USB driver** or a **charge-only cable**. Install your board's driver
([CP210x](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers) for most TTGO boards,
[CH340](https://www.wch-ic.com/downloads/CH341SER_EXE.html) for many generic ESP32s), use a **data** USB cable,
then unplug/replug and try again. Web flashing needs **desktop Chrome or Edge** — not a phone, Safari or Firefox.
Details: [Install &amp; update → Flash the board](Install-and-update#flash-the-board).

</details>

<details><summary><strong>Flashing failed part-way</strong></summary>

Unplug the board, plug it back in, and run it again. A different USB **data** cable or port often fixes it.

</details>

## First-time setup

<details><summary><strong>It flashed, but I don't see a <code>WinterDashAP</code> WiFi network</strong></summary>

Unplug and replug it to power and wait ~20 seconds. A board with a screen shows the network name and a QR code.
Full steps: [Install &amp; update → First-time setup](Install-and-update#first-time-setup).

</details>

<details><summary><strong>I joined WinterDashAP but the setup form didn't open</strong></summary>

Open **`http://192.168.4.1`** in your phone's browser (or scan the QR on the screen).

</details>

<details><summary><strong>It's on my WiFi but the web page won't open</strong></summary>

Use the exact name it shows — something like `http://winterdash-a1b2c3.local/` — from a device on the **same** WiFi.
See [The web dashboard](The-web-dashboard).

</details>

## Charger

<details><summary><strong>It says "No signal" or shows no charger data</strong></summary>

Turn on **Instant Readout** for the charger in the **VictronConnect** app (charger firmware **3.61+**), and
double-check the address and the Instant Readout **key** you entered. Walkthrough:
[Connecting your charger](Connecting-your-charger).

</details>

<details><summary><strong>Temperature stays blank</strong></summary>

Normal — many Blue Smart IP65 models (including the tested 12/5) don't broadcast temperature. See
[Reading your WinterDash](Reading-your-WinterDash).

</details>

## Home Assistant

<details><summary><strong>It's not showing up in Home Assistant</strong></summary>

It needs to be on the **same network**; HA discovers it automatically over the native API. What it exposes:
[Home Assistant](Home-Assistant).

</details>

## Starting over / updating

<details><summary><strong>I want to start fresh</strong></summary>

Reset it — boards with a screen: the on-screen **System** menu; screenless boards: hold **BOOT** for ~5 seconds.
Then redo [First-time setup](Install-and-update#first-time-setup).

</details>

<details><summary><strong>An update won't take</strong></summary>

Re-flash with the [browser installer](Install-and-update#flash-the-board) — it always works. See
[Install &amp; update → Updating later](Install-and-update#updating-later).

</details>

---

Still stuck? Open an [issue or discussion](https://github.com/witekin/winterdash/issues) — include your board and
what you saw. **You can't break it** — unplugging is always safe.

[![Open issues](https://img.shields.io/github/issues/witekin/winterdash?label=open%20issues&color=0b3d59)](https://github.com/witekin/winterdash/issues)
