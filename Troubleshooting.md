<p align="center">
  <b>Something not working? Start here.</b>
</p>

---

Most issues are one of a few things. Find the closest match below and follow the link to the full answer.

## Flashing

**The installer doesn't see my board / won't connect.**
Almost always the **USB driver** or a **charge-only cable**. Install your board's driver
([CP210x](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers) for most TTGO boards,
[CH340](https://www.wch-ic.com/downloads/CH341SER_EXE.html) for many generic ESP32s), use a **data** USB cable,
then unplug/replug and try again. Web flashing needs **desktop Chrome or Edge** — not a phone, Safari or Firefox.
Details: [Install & update → Flash the board](Install-and-update#flash-the-board).

**Flashing failed part-way.** Unplug the board, plug it back in, and run it again. A different USB **data** cable
or port often fixes it.

## First-time setup

**It flashed, but I don't see a `WinterDashAP` WiFi network.** Unplug and replug it to power and wait ~20 seconds.
A board with a screen shows the network name and a QR code. Full steps:
[Install & update → First-time setup](Install-and-update#first-time-setup).

**I joined WinterDashAP but the setup form didn't open.** Open **`http://192.168.4.1`** in your phone's browser
(or scan the QR on the screen).

**It's on my WiFi but the web page won't open.** Use the exact name it shows — something like
`http://winterdash-a1b2c3.local/` — from a device on the **same** WiFi. See
[The web dashboard](The-web-dashboard).

## Charger

**It says "No signal" or shows no charger data.** Turn on **Instant Readout** for the charger in the
**VictronConnect** app (charger firmware **3.61+**), and double-check the address and the Instant Readout **key**
you entered. Walkthrough: [Connecting your charger](Connecting-your-charger).

**Temperature stays blank.** Normal — many Blue Smart IP65 models (including the tested 12/5) don't broadcast
temperature. See [Reading your WinterDash](Reading-your-WinterDash).

## Home Assistant

**It's not showing up in Home Assistant.** It needs to be on the **same network**; HA discovers it automatically
over the native API. What it exposes: [Home Assistant](Home-Assistant).

## Starting over / updating

**I want to start fresh.** Reset it — boards with a screen: the on-screen **System** menu; screenless boards:
hold **BOOT** for ~5 seconds. Then redo [First-time setup](Install-and-update#first-time-setup).

**An update won't take.** Re-flash with the [browser installer](Install-and-update#flash-the-board) — it always
works. See [Install & update → Updating later](Install-and-update#updating-later).

---

Still stuck? Open an [issue or discussion](https://github.com/witekin/winterdash/issues) — include your board and
what you saw. **You can't break it** — unplugging is always safe.
