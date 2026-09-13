<p align="center"><b>Get WinterDash onto a board and onto your WiFi — one USB cable, then your phone.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/One%20USB%20cable-2f855a?style=flat" alt="One USB cable">
  <img src="https://img.shields.io/badge/Browser%20flasher-0b3d59?style=flat" alt="Browser flasher">
  <img src="https://img.shields.io/badge/No%20tools%20to%20install-0b3d59?style=flat" alt="No tools to install">
</p>

---

<details><summary>📖 On this page</summary>

- [Setting up a WinterDash](#setting-up-a-winterdash)
- [First-time setup](#first-time-setup)
- [Flash the board](#flash-the-board)
- [Updating later](#updating-later)
- [Resetting it](#resetting-it)
- [Using it with Home Assistant](#using-it-with-home-assistant-optional)

</details>

## Setting up a WinterDash

This page covers getting WinterDash **onto a board** and **connected to your WiFi**.

- **Handed a device that's already flashed?** (it shows a setup screen, or a `WinterDashAP` WiFi network) → just do
  **[First-time setup](#first-time-setup)** right below.
- **Starting from a blank board?** → **[flash it first](#flash-the-board)** (further down), then come back to First-time setup.

> Ready-made builds live on the **[Releases page](https://github.com/witekin/winterdash/releases)**; the one-click
> browser installer is under **[Flash the board](#flash-the-board)** below.

## First-time setup

Once WinterDash is on the board, it needs your WiFi. **Everyone does this part** — including if you were handed a
device that's asking to be set up. *(Starting from a blank board? **[Flash it first](#flash-the-board)**, then come back here.)*

1. **Power it up.** It creates a temporary WiFi network called **WinterDashAP** (a board with a screen also shows a
   QR code you can scan).

   <p align="center">
     <img src="images/setup-screen.png" alt="WinterDash device showing its WinterDashAP setup network and a QR code" width="330">
   </p>
   <p align="center"><sub>A board with a screen shows the <b>WinterDashAP</b> network and a QR code to scan.</sub></p>

2. **Join that network** from your phone, and tell it your home WiFi. *(Your phone may warn that WinterDashAP has no
   internet or looks insecure — that's expected for a setup network; stay connected to it.)*

   <p align="center">
     <img src="images/setup-wifi.png" alt="WinterDash WiFi setup form open on a phone" width="240">
   </p>
   <p align="center"><sub>Once you join <b>WinterDashAP</b>, this form opens on your phone (or scan the QR): pick your home WiFi and enter its password.</sub></p>

3. **It reboots onto your WiFi.** Open its web page at the address it shows — something like
   `http://winterdash-a1b2c3.local/`.
4. **Pair it with your charger** — see [Connecting your charger](Connecting-your-charger).

## Flash the board

> 🛠️ **A maker section — flashing a fresh board.** Handed a working device? You don't need this — **[First-time
> setup](#first-time-setup)** above is all you do.

The easy way is our **one-click browser installer** below. Prefer to do it yourself? A manual Espressif route is in
the collapsible after it. Both run in **Chrome** or **Edge** (desktop only).

> **First, the USB driver (both methods need it).** Plug the board in with a **data** cable (not charge-only). If no
> serial port shows up, install your board's driver, then replug:
> [**CP210x**](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers) (Silicon&nbsp;Labs — most TTGO /
> CP2102 boards) or [**CH340 / CH341**](https://www.wch-ic.com/downloads/CH341SER_EXE.html) (many generic ESP32 boards).

### One-click installer (recommended)

Our own installer picks the firmware and flashes it for you — nothing to install on your computer.

<p align="center">
  <a href="https://witekin.github.io/winterdash/flash/"><img src="images/flasher-install.gif" alt="Installing WinterDash from the browser — connect, flash, then set up WiFi" width="300"></a>
</p>

<p align="center">
  <a href="https://witekin.github.io/winterdash/flash/"><img src="https://img.shields.io/badge/%E2%96%B6%20Open%20the%20WinterDash%20installer-38bdf8?style=for-the-badge&labelColor=0e0f13" alt="Open the WinterDash installer"></a>
</p>

1. **Open the installer** (button above) and choose your board.
2. Click **Connect** and pick the board's port in the browser prompt.
3. Click **Install** and keep the cable plugged in (about a minute).
4. When it finishes, carry on with **[First-time setup](#first-time-setup)** above.

<p align="center">
  <img src="images/flash-done-wifi.png" alt="Installer finished — scan the QR or open http://192.168.4.1 to set up WiFi" width="300">
</p>
<p align="center"><sub>What it looks like when done — the installer tells you what's next (unplug &amp; replug to power, then set up WiFi). The <a href="#first-time-setup">First-time setup</a> steps above cover that part.</sub></p>

<details><summary>🧰 Prefer to flash it yourself? — the official Espressif flasher</summary>

Use Espressif's own web flasher with our firmware:

1. **Download your board's firmware** — grab the matching `…​.factory.bin` from the
   **[latest release](https://github.com/witekin/winterdash/releases/latest)**.
2. **Open** [Espressif's esptool-js flasher](https://espressif.github.io/esptool-js/) in **Chrome** or **Edge**.
3. Click **Connect** and pick the board's port. Once it connects (it names the chip), the flash table appears: set
   **Flash Address** to **`0x0`**, click **Add File** and choose the `.factory.bin` you downloaded. *(Optional: tick
   the **Erase** box first for a clean slate.)*
4. Click **Program** and wait for it to finish. Then unplug/replug to power and carry on with
   **[First-time setup](#first-time-setup)** above.

</details>

## Updating later

New versions appear on the **[Releases page](https://github.com/witekin/winterdash/releases)**. Over-the-air
updates use the small **`…​.ota.bin`** for your board — **not** the big `.factory.bin` (that one is only for a
fresh USB flash).

> 🔌 **CYD:** the CYD updates over **USB only** — use the first method below (re-flash with the browser installer). The two over-the-air methods don't apply to it. See **[Board-CYD](Board-CYD)**.

There are **three ways** — pick by how much you want to keep. **The simplest is the browser installer;** the other
two keep more of your setup (tap to open).

**Re-flash with the browser installer.** *(Starts fresh — you'll redo WiFi and charger pairing; no file to
download, nothing to type.)* Open the **[installer](#flash-the-board)**, flash your board, then run through
[First-time setup](#first-time-setup) again. Use this if you're not sure which to pick.

<details><summary><strong>Keep your charger pairing</strong> — upload on the device's setup page</summary>

You re-enter your home WiFi, but the charger stays paired. No computer tools needed. Download your board's
**`…​.ota.bin`** from the release, then put the device into setup mode so **WinterDashAP** comes back:

- boards **with a screen**: **System → Reset WiFi**
- **screenless** boards: hold **BOOT** for about 5 seconds

Join **WinterDashAP**, open **`http://192.168.4.1`**, expand **Advanced → "Update firmware from a .bin file"**,
pick the `.ota.bin`, and **Update firmware** — no password. Then re-enter your home WiFi.

</details>

<details><summary><strong>Keep everything</strong> — push it from a terminal</summary>

No reset, the device stays on your WiFi — but you need a terminal. Upload the same **`…​.ota.bin`** straight to the
running device (use its own name):

```
curl -F "file=@<board>.ota.bin" http://winterdash-xxxxxx.local/update
```

Built from source instead? **`esphome run …`** does the same over the network and asks for the **OTA password**
(**`winterdash-ota`** on official builds, or your `secrets.yaml` `ota:` password).

</details>

## Resetting it

- Boards **with a screen**: use the on-screen **System** menu.
- **Screenless** boards: hold the **BOOT** button for about 5 seconds — the status light guides you.

Unplugging is always safe — it keeps your WiFi and settings.

## Using it with Home Assistant (optional)

Already run Home Assistant? Once WinterDash is on your WiFi it shows up there automatically — see
**[Home Assistant](Home-Assistant)** for what it exposes. If you don't use Home Assistant, ignore this — nothing
needs it.

---

Next: **[Connecting your charger](Connecting-your-charger)** — pair it · **[Reading your WinterDash](Reading-your-WinterDash)** — what the readings mean.
