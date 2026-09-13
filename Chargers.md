<p align="center">
  <b>Which Victron chargers WinterDash can read — and how to tell.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Victron%20Blue%20Smart-0b3d59?style=flat" alt="Victron Blue Smart">
  <img src="https://img.shields.io/badge/Instant%20Readout-0b3d59?style=flat" alt="Instant Readout">
  <img src="https://img.shields.io/badge/Bluetooth%20%E2%80%94%20no%20wires-0b3d59?style=flat" alt="Bluetooth, no wires">
</p>

---

WinterDash reads **[Victron Blue Smart IP65](https://www.victronenergy.com/chargers/blue-smart-ip65-charger)**
chargers over their built-in Bluetooth "Instant Readout" broadcast. *(Product page linked for reference.)*

<p align="center"><img src="images/charger-sprite.png" alt="A 12V smart charger broadcasting over Bluetooth" width="240"></p>

| Charger | Status |
|---|---|
| Blue Smart IP65s 12/5 (and similar IP65 models) | **Verified** — tested through a full charge cycle (Bulk → Absorption → Float). |
| Other Blue Smart IP65 variants (6 / 12 / 24 V, various amps) | **Expected to work** — same broadcast format; not every one individually tested. |

*Rule of thumb: if your charger offers "Instant Readout" in VictronConnect (firmware 3.61 or newer), it will very
likely work. The broadcast carries voltage, current, and the charge stage — but many IP65 models (including the
tested 12/5) send no temperature, so that reading may stay blank. That's normal (see
[Reading your WinterDash](Reading-your-WinterDash)).*

## Connecting a charger

- **Wire it to the vehicle** — a permanent quick-connect and fuse, plus the battery-sensor safety note →
  **[Charger hookup & wiring](Charger-hookup)**.
- **Pair it with WinterDash** — enter its Instant Readout key once → **[Connecting your charger](Connecting-your-charger)**.

## Want another charger supported?

WinterDash is tested only on the hardware the author owns. Lending or sending a charger is the way to get it
verified for real — details and how to reach out are on the
**[Request a board or charger](Request-a-board-or-charger)**.

---

Next: **[Connecting your charger](Connecting-your-charger)** · or pick your hardware on **[Boards](Boards)**.
