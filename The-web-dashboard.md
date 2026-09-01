<p align="center">
  <b>Your charger's whole live view — in a web browser, no app.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/No%20app%20needed-2f855a?style=flat" alt="No app needed">
  <img src="https://img.shields.io/badge/Any%20phone%20or%20laptop-0b3d59?style=flat" alt="Any phone or laptop">
  <img src="https://img.shields.io/badge/Demo%20mode-0b3d59?style=flat" alt="Demo mode">
</p>

---

Every WinterDash serves its own web page. Open a browser on the **same WiFi**, type in the device's name, and
there's the full dashboard — no app to install, and no Home Assistant needed.

The address looks like `http://winterdash-a1b2c3.local/` (your device has its own letters and numbers — use the
name shown on its screen or setup page). On a device with no screen, this page **is** the main way to see your
charger; with a screen, it's the same information plus all the settings, on a bigger display.

The page opens on the main view; the sections below are tap-to-open. *(All screenshots are demo mode.)*

## The main view
The big at-a-glance readout: a banner image of your choice, the current **voltage** in large digits, a coloured
**status word** (Charging / Charged / Idle / Fault…), a bar showing where the voltage sits in its expected range,
and small **current** and **temperature** readouts. A **DEMO** badge shows here when you're in demo mode.

<p align="center"><img src="images/demo-web-dashboard.png" alt="WinterDash web dashboard, demo mode" width="300"></p>
<p align="center"><sub>The main view — voltage, status, the range bar, current and temperature.</sub></p>

## Charger detail
Temperature, DC voltage, current and power, and a short **history** of the charger's recent state changes
(Bulk → Absorption → Float, faults, "No signal").

<p align="center"><img src="images/demo-charger-detail.png" alt="Charger detail" width="300"></p>

## Network / Bluetooth
How the device is connected: Bluetooth signal to the charger and when it was last heard, WiFi quality, network
name, IP address, device name, and whether Home Assistant is connected.

<p align="center"><img src="images/demo-network-ble.png" alt="Network and Bluetooth status" width="300"></p>

## WinterDash Settings
Everything you can change. These are **WinterDash's own** settings — separate from your *charger's* settings,
which you change in VictronConnect.
- **Device mode** — Auto / Demo / Live.
- **Charger pairing** — scan for nearby Bluetooth devices and enter your charger's address and Instant
  Readout key (full walkthrough: [Connecting your charger](Connecting-your-charger)).
- **Charger settings** — the charge profile you picked in VictronConnect, and °C / °F. *(The profile only tunes
  the dashboard's expected-range bar — it doesn't change the charger.)*
- **WinterDash** — the banner image gallery (and a **+** to make your own, see below), the timezone, and — on
  devices with a screen — brightness and screen-timeout sliders.

<p align="center"><img src="images/demo-settings.png" alt="WinterDash settings and banner gallery" width="300"></p>

### Make your own banner image

The banner across the top can be a picture you make yourself — your own car, motorcycle, or boat. WinterDash
includes a small built-in **Banner Converter** (open it from the gallery's **+**, or go to `/convert`). You drop
in a photo, tap **Remove background**, and it shows a live preview of exactly how it will land on the device —
then trims and sizes it for you, for both the dashboard and the screensaver. **Save to gallery** puts it on the
device and switches to it straight away.

<p align="center"><img src="images/demo-converter.gif" alt="Banner converter turning a car photo into a device banner" width="320"></p>
<p align="center"><sub>Drop a photo → remove the background → it drops straight into a live mock of the dashboard, sized and placed for you → save.</sub></p>

### Make it with AI — no photo needed

No good photo of your vehicle? Have **ChatGPT (or any image AI) draw a pixel-art sprite** of it, on a **magenta**
background — which is exactly what the converter's **magenta** key wipes out for a clean cut-out.

**[▶ Open the prompt in ChatGPT](https://chatgpt.com/?q=Create%20a%20%2A%2Aretro%2016-bit%20pixel-art%20sprite%20designed%20specifically%20for%20a%20small%20embedded-device%20UI%2A%2A%2C%20where%20the%20final%20sprite%20will%20be%20displayed%20at%20approximately%20%2A%2A100%E2%80%93150%20pixels%20wide%2A%2A.%0A%0AThe%20goal%20is%20%2A%2Ainstant%20recognition%20at%20tiny%20size%2A%2A%2C%20NOT%20realistic%20product%20detail.%0A%0A%23%23%20CAMERA%20%2F%20ORIENTATION%20%E2%80%94%20CRITICAL%0A%0AShow%20the%20subject%20in%20a%20%2A%2Adynamic%20front%20three-quarter%20%28%C2%BE%29%20view%2C%20facing%20right%2A%2A%2C%20similar%20to%20the%20perspective%20used%20for%20a%20%2A%2Avehicle-selection%20sprite%20in%20a%20retro%20racing%20game%2A%2A.%0A%0ACamera%20is%20%2A%2Alow%20and%20approximately%20level%20with%20the%20middle%20of%20the%20subject%2A%2A%2C%20looking%20only%20very%20slightly%20downward.%0A%0AThe%20subject%20should%20visually%20point%20toward%20the%20%2A%2Alower-right%20%2F%20right%20side%20of%20the%20frame%2A%2A.%0A%0AUse%20a%20%2A%2Ashallow%20%C2%BE%20perspective%2A%2A%3A%0A%0A%2A%20the%20front%20and%20main%20side%20of%20the%20subject%20should%20dominate%2C%0A%2A%20the%20opposite%20side%20should%20create%20a%20clear%20sense%20of%20depth%2C%0A%2A%20only%20a%20limited%20amount%20of%20the%20top%20surface%20should%20be%20visible.%0A%0AThe%20perspective%20should%20feel%20%2A%2Adynamic%20and%20automotive%2A%2A%2C%20rather%20than%20architectural%20or%20isometric.%0A%0A%2A%2ADo%20NOT%20use%20an%20isometric%20perspective.%2A%2A%0A%2A%2ADo%20NOT%20use%20a%20bird%27s-eye%20or%20high%20camera%20angle.%2A%2A%0A%2A%2ADo%20NOT%20show%20excessive%20top%20surface.%2A%2A%0A%2A%2ADo%20NOT%20make%20it%20look%20like%20a%20technical%20product%20illustration.%2A%2A%0A%0AThink%3A%20%2A%2Aclassic%2016-bit%20racing-game%20vehicle-selection%20sprite.%2A%2A%0A%0A%23%23%20SHAPE%20%2F%20SILHOUETTE%20%E2%80%94%20VERY%20IMPORTANT%0A%0APreserve%20the%20%2A%2Areal-world%20proportions%20and%20instantly%20recognizable%20silhouette%20of%20the%20specified%20subject%2A%2A.%0A%0AIdentify%20the%20subject%27s%20%2A%2A2%E2%80%935%20most%20visually%20distinctive%20features%2A%2A%20and%20emphasize%20those%20features%20slightly%20so%20they%20remain%20recognizable%20when%20reduced%20to%20a%20tiny%20sprite.%0A%0AExamples%20might%20include%3A%0A%0A%2A%20characteristic%20body%20proportions%2C%0A%2A%20roof%20shape%20or%20height%2C%0A%2A%20wheel%20size%20and%20placement%2C%0A%2A%20distinctive%20front%20end%2C%0A%2A%20windshield%20shape%2C%0A%2A%20cargo%2Fbody%20configuration%2C%0A%2A%20spare%20wheel%2C%0A%2A%20roof%20equipment%2C%0A%2A%20lights%2C%0A%2A%20bumpers%2C%0A%2A%20wheel%20arches%2C%0A%2A%20other%20major%20identifying%20geometry.%0A%0ASimplify%20minor%20details%20aggressively.%0A%0AThe%20result%20should%20capture%20the%20%2A%2Avisual%20archetype%20of%20the%20subject%2A%2A%2C%20rather%20than%20a%20particular%20brand%20or%20model%20unless%20explicitly%20requested.%0A%0ADo%20not%20distort%20the%20subject%20into%20generic%20sports-car%20proportions.%20An%20SUV%20should%20clearly%20look%20tall%20and%20substantial%3B%20an%20RV%20should%20retain%20its%20large%20cabin%2Fbody%3B%20a%20van%20should%20retain%20its%20boxy%20proportions%3B%20a%20truck%20should%20retain%20its%20cab-and-bed%20structure%2C%20etc.%0A%0A%23%23%20PIXEL-ART%20STYLE%0A%0AAuthentic%20%2A%2A16-bit%20automotive-game%20sprite%2A%2A.%0A%0AUse%3A%0A%0A%2A%20large%20deliberate%20pixel%20clusters%2C%0A%2A%20hard%20staircase%20diagonals%2C%0A%2A%20crisp%20pixel%20edges%2C%0A%2A%20limited%20color%20palette%2C%0A%2A%20approximately%20%2A%2A8%E2%80%9312%20meaningful%20colors%20total%2A%2A%2C%0A%2A%20strong%20light%2Fdark%20separation%2C%0A%2A%20simplified%20geometric%20highlights%2C%0A%2A%20selective%20dark%20outlines.%0A%0A%2A%2ANO%20anti-aliasing.%2A%2A%0A%2A%2ANO%20smooth%20gradients.%2A%2A%0A%2A%2ANO%20soft%20shading.%2A%2A%0A%2A%2ANO%20photorealistic%20textures.%2A%2A%0A%2A%2ANO%20tiny%20decorative%20details.%2A%2A%0A%2A%2ANO%20unnecessary%20surface%20details.%2A%2A%0A%0AEvery%20visible%20feature%20must%20have%20a%20purpose%20when%20the%20image%20is%20reduced%20to%20approximately%20%2A%2A120%20px%20wide%2A%2A.%0A%0AAvoid%20fake%20high-resolution%20%22pixel%20art%22%20containing%20hundreds%20of%20tiny%20details.%20Favor%20%2A%2Alarger%2C%20intentional%20pixel%20clusters%2A%2A%20similar%20to%20an%20actual%20game%20sprite.%0A%0A%23%23%20COLOR%20%2F%20READABILITY%0A%0AThe%20sprite%20is%20intended%20primarily%20for%20a%20%2A%2Avery%20dark%20charcoal%2Fblack%20dashboard%20UI%2A%2A.%0A%0AUse%20%2A%2Avibrant%2C%20saturated%20colors%20with%20strong%20contrast%2A%2A%20against%20a%20dark%20UI.%0A%0AChoose%20a%20natural%2C%20visually%20appealing%20primary%20color%20appropriate%20for%20the%20subject%20unless%20a%20specific%20color%20is%20included%20in%20the%20SUBJECT%20description.%0A%0AUse%3A%0A%0A%2A%20a%20clear%20dominant%20body%20color%2C%0A%2A%20brighter%20highlights%2C%0A%2A%20significantly%20darker%20shadow%20areas%2C%0A%2A%20dark%20selective%20outlines%2C%0A%2A%20small%20high-contrast%20accents%20where%20useful.%0A%0AAvoid%20large%20areas%20of%20muddy%20midtones.%0A%0AThe%20sprite%20should%20have%20approximately%20the%20same%20%2A%2Avisual%20density%2C%20contrast%20and%20readability%20as%20a%2016-bit%20racing-game%20car%20sprite%2A%2A.%0A%0A%23%23%20COMPOSITION%0A%0AWide%20landscape%20canvas%2C%20approximately%20%2A%2A2%3A1%2A%2A.%0A%0AThe%20subject%20should%20occupy%20approximately%20%2A%2A75%E2%80%9380%25%20of%20the%20canvas%20width%2A%2A%2C%20leaving%20comfortable%20empty%20space%20around%20its%20silhouette.%0A%0AVertically%20center%20the%20subject.%0A%0AKeep%20the%20entire%20subject%20visible.%0A%0ANo%20cropping.%0A%0ANo%20parts%20touching%20the%20canvas%20edges.%0A%0A%23%23%20BACKGROUND%0A%0AFlat%2C%20perfectly%20uniform%3A%0A%0A%2A%2A%23FF00FF%2A%2A%0A%0AAbsolutely%3A%0A%0A%2A%20no%20shadow%2C%0A%2A%20no%20floor%2C%0A%2A%20no%20reflection%2C%0A%2A%20no%20environment%2C%0A%2A%20no%20scenery%2C%0A%2A%20no%20glow%2C%0A%2A%20no%20text%2C%0A%2A%20no%20numbers%2C%0A%2A%20no%20branding%2C%0A%2A%20no%20labels%2C%0A%2A%20no%20logos.%0A%0AThe%20subject%20must%20be%20completely%20isolated%20against%20the%20uniform%20magenta%20background.%0A%0A%23%23%20MOST%20IMPORTANT%20TEST%0A%0AImagine%20reducing%20the%20finished%20artwork%20to%20%2A%2A120%20%C3%97%2060%20pixels%2A%2A.%0A%0AAt%20that%20size%2C%20a%20viewer%20should%20be%20able%20to%20%2A%2Aimmediately%20identify%20what%20type%20of%20object%20or%20vehicle%20it%20represents%2A%2A.%0A%0AIf%20a%20detail%20would%20disappear%20or%20become%20visual%20noise%20at%20that%20size%2C%20remove%20or%20simplify%20it.%0A%0APrioritize%2C%20in%20this%20order%3A%0A%0A%2A%2A1.%20Recognizable%20silhouette%2A%2A%0A%2A%2A2.%20Correct%20subject%20proportions%2A%2A%0A%2A%2A3.%20Dynamic%20shallow%20%C2%BE%20perspective%2A%2A%0A%2A%2A4.%20Strong%20contrast%20and%20color%20separation%2A%2A%0A%2A%2A5.%20Important%20identifying%20features%2A%2A%0A%2A%2A6.%20Decorative%20detail%2A%2A%0A%0A---%0A%0A%23%23%20SUBJECT%0A%0ABefore%20drawing%20anything%2C%20%2A%2Aask%20me%20what%20vehicle%20you%20should%20draw%2A%2A%20%E2%80%94%20the%20make%20and%20model%2C%20or%20a%20short%20description%20%28for%20example%20%22a%20red%20classic%20Mustang%22%2C%20%22a%20white%20campervan%22%2C%20%22a%20black%20adventure%20motorcycle%22%2C%20%22a%20blue%20sailboat%22%29.%20Wait%20for%20my%20answer.%20Then%20generate%20exactly%20one%20sprite%2C%20following%20all%20of%20the%20rules%20above.%20If%20I%20also%20give%20a%20colour%2C%20use%20it%20as%20the%20dominant%20body%20colour.%0A)** — it asks which vehicle you want, then draws it.
Just click and answer. *(Prefer to paste it yourself? The full prompt is below.)*

<details>
<summary>📋 Copy the prompt (paste into ChatGPT, or any image AI)</summary>

```text
Create a **retro 16-bit pixel-art sprite designed specifically for a small embedded-device UI**, where the final sprite will be displayed at approximately **100–150 pixels wide**.

The goal is **instant recognition at tiny size**, NOT realistic product detail.

## CAMERA / ORIENTATION — CRITICAL

Show the subject in a **dynamic front three-quarter (¾) view, facing right**, similar to the perspective used for a **vehicle-selection sprite in a retro racing game**.

Camera is **low and approximately level with the middle of the subject**, looking only very slightly downward.

The subject should visually point toward the **lower-right / right side of the frame**.

Use a **shallow ¾ perspective**:

* the front and main side of the subject should dominate,
* the opposite side should create a clear sense of depth,
* only a limited amount of the top surface should be visible.

The perspective should feel **dynamic and automotive**, rather than architectural or isometric.

**Do NOT use an isometric perspective.**
**Do NOT use a bird's-eye or high camera angle.**
**Do NOT show excessive top surface.**
**Do NOT make it look like a technical product illustration.**

Think: **classic 16-bit racing-game vehicle-selection sprite.**

## SHAPE / SILHOUETTE — VERY IMPORTANT

Preserve the **real-world proportions and instantly recognizable silhouette of the specified subject**.

Identify the subject's **2–5 most visually distinctive features** and emphasize those features slightly so they remain recognizable when reduced to a tiny sprite.

Examples might include:

* characteristic body proportions,
* roof shape or height,
* wheel size and placement,
* distinctive front end,
* windshield shape,
* cargo/body configuration,
* spare wheel,
* roof equipment,
* lights,
* bumpers,
* wheel arches,
* other major identifying geometry.

Simplify minor details aggressively.

The result should capture the **visual archetype of the subject**, rather than a particular brand or model unless explicitly requested.

Do not distort the subject into generic sports-car proportions. An SUV should clearly look tall and substantial; an RV should retain its large cabin/body; a van should retain its boxy proportions; a truck should retain its cab-and-bed structure, etc.

## PIXEL-ART STYLE

Authentic **16-bit automotive-game sprite**.

Use:

* large deliberate pixel clusters,
* hard staircase diagonals,
* crisp pixel edges,
* limited color palette,
* approximately **8–12 meaningful colors total**,
* strong light/dark separation,
* simplified geometric highlights,
* selective dark outlines.

**NO anti-aliasing.**
**NO smooth gradients.**
**NO soft shading.**
**NO photorealistic textures.**
**NO tiny decorative details.**
**NO unnecessary surface details.**

Every visible feature must have a purpose when the image is reduced to approximately **120 px wide**.

Avoid fake high-resolution "pixel art" containing hundreds of tiny details. Favor **larger, intentional pixel clusters** similar to an actual game sprite.

## COLOR / READABILITY

The sprite is intended primarily for a **very dark charcoal/black dashboard UI**.

Use **vibrant, saturated colors with strong contrast** against a dark UI.

Choose a natural, visually appealing primary color appropriate for the subject unless a specific color is included in the SUBJECT description.

Use:

* a clear dominant body color,
* brighter highlights,
* significantly darker shadow areas,
* dark selective outlines,
* small high-contrast accents where useful.

Avoid large areas of muddy midtones.

The sprite should have approximately the same **visual density, contrast and readability as a 16-bit racing-game car sprite**.

## COMPOSITION

Wide landscape canvas, approximately **2:1**.

The subject should occupy approximately **75–80% of the canvas width**, leaving comfortable empty space around its silhouette.

Vertically center the subject.

Keep the entire subject visible.

No cropping.

No parts touching the canvas edges.

## BACKGROUND

Flat, perfectly uniform:

**#FF00FF**

Absolutely:

* no shadow,
* no floor,
* no reflection,
* no environment,
* no scenery,
* no glow,
* no text,
* no numbers,
* no branding,
* no labels,
* no logos.

The subject must be completely isolated against the uniform magenta background.

## MOST IMPORTANT TEST

Imagine reducing the finished artwork to **120 × 60 pixels**.

At that size, a viewer should be able to **immediately identify what type of object or vehicle it represents**.

If a detail would disappear or become visual noise at that size, remove or simplify it.

Prioritize, in this order:

**1. Recognizable silhouette**
**2. Correct subject proportions**
**3. Dynamic shallow ¾ perspective**
**4. Strong contrast and color separation**
**5. Important identifying features**
**6. Decorative detail**

---

## SUBJECT

Before drawing anything, **ask me what vehicle you should draw** — the make and model, or a short description (for example "a red classic Mustang", "a white campervan", "a black adventure motorcycle", "a blue sailboat"). Wait for my answer. Then generate exactly one sprite, following all of the rules above. If I also give a colour, use it as the dominant body colour.
```

</details>

Then **save the result as a PNG**, drop it into the converter above, tap **Remove background** (with the
**magenta** option ticked), and save it to your gallery.

## System
Device health and maintenance: free memory, and **Reboot**, **Reset WiFi & setup**, and **Factory reset** — each
a hold-to-confirm button so nothing happens by accident.

<p align="center"><img src="images/demo-system.png" alt="System and maintenance" width="300"></p>

---

*WinterDash is a hobby project and is not affiliated with Victron Energy.*
