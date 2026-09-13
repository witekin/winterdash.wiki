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
