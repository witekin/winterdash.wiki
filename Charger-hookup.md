<p align="center"><b>Wire the charger to your car once — the right terminals, a quick-connect, and a fuse — then just plug in.</b></p>

> 🛠️ A one-time setup step. After this, connecting the charger is a single plug.

<details><summary>📖 On this page</summary>

- [What you need](#what-you-need)
- [Where to connect](#where-to-connect)
- [Sizing the fuse](#sizing-the-fuse)

</details>

## What you need

A **Victron Eyelet connector (with fuse)** — a lead you bolt on **once**: a red **+** and black **−** ring terminal,
an inline blade fuse, ending in a weatherproof **charge port** the Blue Smart plugs into. No more clamping onto
terminals every time. Pick the **M6 or M8** eyelet to match your terminal / ground-stud bolt.

→ [Victron Eyelet connector (with fuse)](https://www.victronenergy.com/accessories/m6-eyelet-connector-with-fuse)

## Where to connect

<p align="center"><img src="images/charger-hookup-diagram.png" alt="How the charger connects: + to the battery post, − to a chassis ground stud (not the battery − terminal, which has the IBS on its cable)" width="680"></p>
<p align="center"><sub>At a glance: <b>+</b> to the battery, <b>−</b> to a chassis ground stud — never the battery <b>−</b> terminal (the IBS rides the negative cable).</sub></p>

- **Positive (red)** → the battery's **+ terminal** (under the red cover).
- **Negative (black)** → the vehicle's **ground point** — a chassis / harness ground stud — **not** the battery's
  **−** terminal (see the ⚠️ below).

<p align="center">
  <img src="images/charger-hookup-positive.png" alt="Red ring terminal on the battery positive terminal" width="300">
  <img src="images/charger-hookup-ground.png" alt="Black ring terminal on a ground stud with an inline fuse" width="300">
</p>
<p align="center"><sub>Left: the <b>+</b> lead on the battery's positive terminal. Right: the <b>−</b> lead on a ground stud, with the inline fuse.</sub></p>

> ⚠️ **Cars with an intelligent battery sensor (IBS / BMS) — don't clamp the negative to the battery terminal.**
> Many modern vehicles have a small sensor on the **negative** battery cable that reports current to the car's
> smart-charging / alternator logic. Clamping the charger's negative straight to the battery **−** terminal can distort
> what that sensor reads. **Use the vehicle's designated ground point instead** (a chassis/strut-tower/near-fuse-box
> stud the manufacturer provides for jump-starting and external charging) — **check your owner's manual for the exact
> location on your model.**

<p align="center">
  <img src="images/charger-hookup-overview.png" alt="The full quick-connect: positive to the battery, negative to a ground stud, ending in the Victron charge port" width="420">
</p>
<p align="center"><sub>The full lead: <b>+</b> to the battery, <b>−</b> to a ground stud, ending in the charge port the Blue Smart plugs into. The IBS rides the negative cable — the reason the <b>−</b> goes to the stud, not the terminal.</sub></p>

<details><summary>Why not the negative terminal? (a bit more detail)</summary>

The IBS measures the current flowing through the **negative** cable. Charger current fed straight to the **−** terminal
may not pass through the sensor the same way the alternator's does, so the car can mis-read the battery's state of
charge. Bolting the negative to a **ground point** downstream keeps the readings honest. It also spares the terminal
clamp the mechanical wear of frequent connect/disconnect. *(This is general guidance — **your model's correct point is
in the owner's manual.** On our test car, a Ford Mustang S550, the point we used sits on the negative harness behind the
fuse box; yours may differ.)*

</details>

## Sizing the fuse

The connector ships with a **30 A** fuse. You can leave it, or size it **closer to your charger** so the thin lead is
protected nearer the actual load — the fuse just has to sit **above** your charger's max current. *(Example: our Blue
Smart IP65 **12/5** draws up to 5 A, so we swapped the 30 A for a **7.5 A** blade fuse.)* Match your own charger; if
unsure, the supplied fuse is fine.

---

Next: **[Pair the charger](Connecting-your-charger)** (enter its Bluetooth key) · **[Compare boards](Boards)**
