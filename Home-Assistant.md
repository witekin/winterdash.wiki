<p align="center">
  <b>Optional: your charger in Home Assistant, all on your local network.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Optional-2f855a?style=flat" alt="Optional">
  <img src="https://img.shields.io/badge/Local%20%E2%80%94%20no%20cloud-0b3d59?style=flat" alt="Local, no cloud">
  <img src="https://img.shields.io/badge/No%20add--on%20or%20MQTT-0b3d59?style=flat" alt="No add-on or MQTT">
</p>

---

<details><summary>📖 On this page</summary>

- [What you get](#what-you-get)
- [The WinterDash card](#the-winterdash-card)
- [Your charger's Bluetooth key stays private](#your-chargers-bluetooth-key-stays-private)
- [Setting it up](#setting-it-up)

</details>

WinterDash works fully on its own — this page is only for people who already run Home Assistant and want
WinterDash to show up there too. If that's not you, skip it.

## What you get

If you do run Home Assistant, WinterDash appears as a normal device — about **twenty entities** (roughly half hidden
by default), over a direct, **local** connection on your own network, no cloud.

**Shown by default**

| Entity | Type | Access |
|---|---|---|
| Battery **voltage**, **current** | sensors (V / A) | read-only |
| Charger **temperature** | sensor (°C) | read-only |
| **Status** + **status detail** (and the **device state** / **charger error**) | text | read-only |
| **IP address** | text · diagnostic | read-only |
| **Demo mode** | binary | read-only |
| **Device mode** — Auto / Demo / Live | select | you set it |
| **Restart** the device | button | you press it |

Battery voltage, current and temperature show up with the right **units** (volts, amps, °C), so they
chart cleanly.

> **Charger temperature** is often blank — many Blue Smart IP65 chargers don't broadcast one. Normal, not a fault;
> see [Reading your WinterDash](Reading-your-WinterDash).

<details>
<summary><strong>Hidden by default</strong> — 9 more entities you can switch on if you want them</summary>

WinterDash ships these **disabled** to keep the device list tidy; enable any in Home Assistant (the device page →
*"+N entities not shown"* → enable). Most people leave them off and use the [web dashboard](The-web-dashboard).

Victron MAC · WiFi signal · temperature unit (°C / °F) · charge profile · timezone · banner image · the actions
**BLE-scan clear**, **Reset WiFi**, **Factory reset**.

*(Screen brightness and the dim/return timeouts are set on the device or the [web dashboard](The-web-dashboard), not in Home Assistant.)*

</details>

## The WinterDash card

Want the **same dashboard the device screen shows** — the vehicle image and the live charge status — right
on a Home Assistant dashboard? A small companion integration adds exactly that: one **card** that mirrors the
board screen (the vehicle **hero** + status word + voltage + charge phase + a self-drawn range bar), themed to
match your Home Assistant.

<p align="center"><img src="images/ha-card.png" alt="The WinterDash card on a Home Assistant dashboard — the vehicle hero and live charge status" width="300"></p>

It installs through **HACS** as a custom repository:

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=witekin&repository=winterdash-ha&category=integration"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Open your Home Assistant instance and add the WinterDash repository to HACS."></a>
</p>

1. Click the badge above (or in HACS → **Custom repositories**, add `https://github.com/witekin/winterdash-ha`
   with category **Integration**), then **Download** it and **restart** Home Assistant.
2. **Settings → Devices & services → Add integration → "WinterDash"** → pick your board.
3. Add a card to a dashboard → search **WinterDash** → pick the board.

It shows up as its own integration and device, alongside the ESPHome one:

<p align="center"><img src="images/ha-integration.png" alt="The WinterDash integration in Home Assistant" width="300"></p>

The charger readouts are already the native entities above; the card just adds the one thing the native API
can't send — the **vehicle hero image** — fetched from the board **on change only**, so it never hammers a
memory-tight board.

The integration and card are open source too: **[witekin/winterdash-ha](https://github.com/witekin/winterdash-ha)**.

## Your charger's Bluetooth key stays private

The secret Bluetooth code you enter to pair your charger **never leaves the device** — it is not sent to Home
Assistant, and Home Assistant never shows it. You enter it once on the device's own setup page and it stays there.

## Setting it up

WinterDash connects through Home Assistant's built-in **ESPHome integration** — **no add-on, no MQTT, and no
cloud.** A Home Assistant on the same network usually **discovers it on its own**: just follow the normal *"new
device discovered"* prompt and confirm.

WinterDash ships with **no API password or encryption key**, so there's nothing to type — Home Assistant just
discovers it and adds it over your local network. *(If you later build your own firmware with ESPHome API
encryption turned on, Home Assistant would then prompt for that key.)*

---

Next: **[The web dashboard](The-web-dashboard)** · **[Reading your WinterDash](Reading-your-WinterDash)** · **[Troubleshooting](Troubleshooting)**

*Home Assistant is a trademark of the Open Home Foundation; WinterDash is not affiliated with it.*
