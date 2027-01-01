# Notes on various options and resources for future use

## 3D Models, footprints, symbols

> **STEP vs. STL:** I should use `.STEP` files (not `.STL` files) for 3D PCB components. STL files convert geometry into a triangle mesh meant for 3D printing slicing, stripping away exact curves and faces. STEP files preserve exact parametric CAD geometry so things can be snapped and aligned properly in Altium and Onshape.

### Suppliers & Mechanical Sources (Best for Ground Truth)

| Source | What It Has | Good For | Notes |
|:---|:---|:---|:---|
| [DigiKey](https://www.digikey.com/) | Discrete components, datasheets, CAD links | Finding exact part numbers and specs | Product pages often link to [SnapMagic](https://www.snapeda.com/) or [Ultra Librarian](https://www.ultralibrarian.com/) |
| [Mouser](https://www.mouser.com/) | Discrete components, datasheets, CAD links | Finding exact part numbers and specs | Product pages often link directly to [SamacSys](https://supplyframe.com/samacsys) |
| [Adafruit CAD Parts GitHub](https://github.com/adafruit/Adafruit_CAD_Parts) | Official 3D `.STEP` & `.f3d` models | Adafruit breakout boards & sensors | |
| [McMaster-Carr](https://www.mcmaster.com/) | Dimensionally exact 3D `.STEP` models | Screws, standoffs, nuts, washers, heat-set inserts | `.STEP` downloads under Product Detail -> CAD |
| **Manufacturer Sites** (Same Sky/CUI, Molex, TE, Würth) | Official `.STEP` models & mechanical drawings | Electromechanical parts (barrel jacks, switches, connectors) | Best place to find exact PCB hole/slot cutout drawings alongside official 3D STEP files. |

### Aggregators & ECAD Libraries

| Source | What It Has | Good For | Notes |
|:---|:---|:---|:---|
| [Octopart](https://octopart.com/) (owned by Altium) | Datasheets, pricing, stock, some CAD links | Standard discrete parts (resistors, buttons, barrel jacks, MOSFETs) | Search engine that aggregates across suppliers (DigiKey, Mouser, Newark). Powers Altium's built-in "Manufacturer Part Search". |
| **"Manufacturer Part Search"** (inside Altium Designer) | Symbols, footprints, 3D models | Exact manufacturer discrete parts | Uses Octopart under the hood. A **green chip icon** indicates a symbol and footprint (and usually 3D model) are available. Use **Download** (to add to local library), not "Acquire" (cloud). |
| [SnapMagic](https://www.snapeda.com/) (formerly SnapEDA) | Symbols, footprints, some 3D models | Breakout modules, ICs, and parts missing from Altium MPS | Largest vendor- and community-supported ECAD library. Mixes manufacturer-verified models with community/automated ones—look for the **"Verified"** badge and check dimensions. |
| [Ultra Librarian](https://www.ultralibrarian.com/) | Symbols, footprints, 3D models | TI/Analog Devices ICs, DigiKey-linked parts | Integrated into DigiKey. Tends to provide clean, IPC-compliant footprints with direct Altium exports. |
| [SamacSys](https://supplyframe.com/samacsys) | Symbols, footprints, 3D models | Mouser-linked parts | Pushes its "Library Loader" background utility. Would need to skip the utility and download the raw files directly. |
| [GrabCAD](https://grabcad.com/) | 3D `.STEP` / CAD files only | Complete assemblies (Arduino Nano, OLED modules, power supplies) | Community-uploaded mechanical models. Anyone can upload, so verify dimensions. |


## Altium Designer workflow

### Project architecture
- **`.PrjPcb` (Project File):** Plain-text index file that stores project settings and relative paths to design files and libraries.
- **`.SchDoc` & `.PcbDoc`:** Binary schematic and PCB layout files.
- **`.SchLib` & `.PcbLib`:** Custom local schematic symbol and PCB footprint libraries.
- **`.OutJob`:** Output Job configuration file for repeatable exports (Gerbers, NC Drill, BOM, 3D STEP).

### Managing downloaded parts
Downloading a part from SnapMagic or Ultra Librarian gives a standalone `.SchLib`/`.PcbLib` file (or a script that generates one) for that single component. 

I should open the downloaded library file in Altium, copy the component/footprint from its library panel, and paste it into my centralized project `.SchLib` and `.PcbLib` files. Then delete the temporary downloaded files so the repo stays clean.

- **Importing SamacSys Zips Without "Library Loader":** SamacSys packages (often linked from Panasonic/Mouser) only put a `.epw` stub in the `Altium` folder, but include a raw EAGLE `.lbr` file inside `CircuitStudio` / `SOLIDWORKS PCB` and the 3D `.stp` inside `3D`. Use **File → Import Wizard → Eagle Projects and Libraries** to import the `.lbr` into temporary `.SchLib`/`.PcbLib` files, copy-paste into the centralized project libraries, and manually embed the `.stp` from `3D`.
- **Preserving Octopart Specs on Custom Parts:** Even if a part in Altium's **Manufacturer Part Search** has a crossed-out chip icon ("No models added yet"), you can build your own `.SchLib`/`.PcbLib` component, then right-click the part in MPS → **Add Supplier Link and Parameters to `<Component>`** to attach its live Octopart specs, datasheet URL, and supplier/BOM links.
- **Extracting `.IntLib` Files (DigiKey / Altium MPS):** Open the `.IntLib` in Altium and click **Extract Sources** (do *not* click *Install Library*) to unpack editable `.SchLib`/`.PcbLib` files. Copy the symbol and footprint into your centralized project libraries, re-link the footprint, and delete the temporary `.LibPkg`/`.IntLib`/extracted files.
- **Creating Reusable Generic Templates (e.g., 1/4 W Resistors):** Copy a downloaded standard part into your project libraries, rename generically (`RES_TH_0.25W` / `RES_AXIAL_10.16MM`), set `Comment = =Value`, and strip part-specific MPNs and DigiKey/Mouser supplier links so your BOM doesn't call out the wrong value.

### Footprint & symbol creation
- **Grid Shortcut (`G`):** Press `G` to change the snap grid. Use `2.54mm` (`100mil`) when placing standard header pads, and `0.1mm` for board outlines or metric features.
- **2D / 3D View Toggle (`2` / `3`):** Press `3` in the footprint or PCB editor to inspect in 3D (`Shift + Right-Click` to orbit). Use `Tools -> 3D Body Placement -> Align Face with Board` to snap a `.STEP` model flush with the PCB surface. Press `2` to return to 2D.
- **Schematic Pin Orientation:** When placing pins in `.SchLib`, the small **white X** (electrical hot spot) at the end of the pin must point **outward** away from the component body.
- **Pad vs. Pin Matching:** The pin **Designator** in `.SchLib` (`1`, `2`, `3`...) must match the pad **Designator** in `.PcbLib`. Always cross-check against the PDF datasheet before fabrication.
- **Pin 1 Rectangular Pads (Round Holes):** To make Pin 1 a square/rectangular copper pad, change **Size and Shape → Shape** to `Rectangular`—do *not* change **Hole Information → Hole Type** from `Round` to `Square` (standard PCB drills are round; only use `Slot` for flat blade pins like barrel jacks).
- **Units (`Q`) & `100 Mil` Grid:** Press `Q` to toggle between `mm` and `mil`. In the `G` grid menu, select **`100 Mil`** for exact `2.54 mm` header pitch (do *not* use `2.500 mm`).
- **Unplated Mounting Holes:** Use `Designator = 0`, uncheck `Plated`, set copper X/Y equal to the hole diameter, and add a silkscreen/mechanical keepout circle sized for the standoff/screw head (e.g., `6.0 mm` diameter for `#2-56` standoffs).
- **Bundling 3D Hardware in Footprints:** Multiple 3D bodies (`.STEP` files and `Place -> Extruded 3D Body`) can be placed inside one footprint for accurate mechanical clearance checks and Onshape enclosure exports. Note that McMaster-Carr `.STEP` files often have their origin at the geometric center (requiring `Standoff Height = half length` or `Align Face with Board`).
- **Cylinder 3D Bodies for Round Standoffs:** Use `Place → 3D Body` with **3D Model Type = `Cylinder`** (enter radius, height, `Standoff Height = 0 mm`) and snap directly to mounting hole centers—faster and cleaner than drawing circular extruded polygons.
- **Plated vs. Unplated Holes & Solder/Paste Masks:** Keep electrical through-hole pads **Plated** (connects top/bottom copper and wicks solder) and mechanical mounting holes **unplated** (`Designator = 0`). Leave **Solder** (`Solder Mask Expansion`) and **Paste** (`Paste Mask Expansion`, automatically omitted on through-hole pads) at **Rule** (default).
- **Never Shift Copper Pads to Match a Third-Party `.STEP`:** Community GrabCAD models (e.g., Arduino Nano) sometimes approximate row spacing. Always keep copper pads on exact physical dimensions (`600 mil` / `15.24 mm`) and center the `.STEP` symmetrically.


## Arduino Nano pinout / reference

| Pin(s) | Functions & Capabilities | Hardware Notes & Gotchas |
|:---|:---|:---|
| `5V` | Regulated 5V power output (or input) | Can power low-current peripherals like the DS3231 RTC and OLED display. |
| `VIN` | Unregulated power input (`7–12V` recommended) | Feeds the onboard linear regulator. Avoid high current draw at 12V+ due to thermal dissipation. |
| `GND` | Ground | Must be tied common across all power supplies, sensors, and low-side switches. |
| `TX1`, `RX0` | Hardware UART Serial (`D0`, `D1`) | Avoid using for general I/O. Reserved for USB-to-Serial programming and debugging. |
| `D2 – D12` | • Digital I/O (with internal `INPUT_PULLUP`) <br> • Pin Change Interrupts (`PCINT`) | Internal pull-up resistors are $20\text{--}50\text{ k}\Omega$. |
| `D2`, `D3` | External Hardware Interrupts (`INT0`, `INT1`) | Best pins for wake-up interrupts (such as the RTC `SQW` alarm interrupt pin). |
| `D9`, `D10` | PWM output at `490.20 Hz`, Timer 1, 16-bit | **Best choice for LED dimming.** 16-bit timer allows custom high-frequency, high-resolution, flicker-free PWM. |
| `D3`, `D11` | PWM output at `490.20 Hz`, Timer 2, 8-bit | Good secondary hardware PWM pins. |
| `D5`, `D6` | PWM output at `976.56 Hz`, Timer 0, 8-bit | Shared with `millis()` and `delay()`. *Note:* `analogWrite(pin, 0)` has a known hardware quirk where it may still output narrow spikes rather than a true 0% duty cycle. |
| `D13` | Digital I/O (Built-in LED) | Tied to onboard LED + series resistor to `GND`. **Do not use for `INPUT_PULLUP` buttons** (the LED pulls the pin down); fine for status output. |
| `A0 – A5` | • Analog Input <br> • Digital I/O (`INPUT_PULLUP`) <br> • Pin Change Interrupts (`PCINT`) | Identical to `D2–D12` for digital I/O and `PCINT` when not needed for ADC reads. |
| `A4`, `A5` | Hardware I2C Bus (`A4` = `SDA`, `A5` = `SCL`) | Dedicated Two-Wire (I2C) communication pins for RTC and OLED modules. |
| `A6`, `A7` | Analog Input ONLY | Have no digital input buffers and can't be used for `digitalRead()`, `INPUT_PULLUP` buttons, or `digitalWrite()`. |

## PCB push buttons & 3D-printed enclosures

### Switch types & trade-offs

| Switch Type | Typical Cost | Feel & Sound | Travel | Cycle Life | Notes / Best Use |
|:---|:---|:---|:---|:---|:---|
| **Standard Tactile ("Tact")** (6×6 mm, metal dome) | $0.02–$0.30 | Crisp, sharp click, loud | ~0.25 mm | 50k–1M | General UI, reset. Very tight Z-tolerance in 3D-printed cases. |
| **Silicone / Soft-Touch Tact** ("Silent Tact") | $0.10–$0.50 | Muted, damped, soft bump | 0.4–1.0 mm | 100k–1M+ | Quiet devices, holding down, forgiving of 3D-print tolerances. |
| **Vertical Snap-Action / Mouse Microswitch** (e.g., Panasonic `EVQ-P0`, Omron `D2FC`) | $0.20–$0.60 | Ultra-crisp, light/snappy | 0.5–0.7 mm (w/ over-travel) | 1M–20M+ | Best for rapid pressing, holding down, and longevity. |
| **Bare Metal Snap Domes** (taped onto PCB pads) | $0.01–$0.05 | Very crisp, zero wobble | 0.2–0.3 mm | 1M–5M | Ultra-thin devices; requires ENIG (gold) PCB finish. |
| **Low-Profile Mechanical** (e.g., Kailh Choc) | $0.30–$0.60 | Linear, tactile, or clicky | ~3.0 mm | 50M+ | Premium feel, frequent tapping, larger footprint. |

### Key specs & reliability considerations
- **Actuation Force:** `60–100 gf` is very light (effortless rapid clicks, watch for accidental triggers from heavy caps); `120–160 gf` is the sweet spot for handheld/desktop UI; `250+ gf` is heavy (good for power/reset, fatiguing to hold down).
- **Travel & Over-Travel:** Standard 0.25 mm travel is roughly 1–2 3D-printed layer heights, making Z-axis tolerance stack-up tricky. Switches with ≥0.5 mm travel or **over-travel** (extra give past the click point) feel nicer and absorb 3D-print tolerances much better.
- **Why buttons get flaky ("mash at an angle" failure):** Usually caused by **solder flux wicking inside** unsealed switches during assembly or **contact oxidation** on silver-plated domes over time. For harsh environments or wash-cleaning, look for **IP67 process-sealed** switches (e.g., E-Switch `TL6100`, C&K `KSC`) or **gold-plated contacts**.
- **Short vs. Long Stem:** Prefer **short stems** under 3D-printed plungers—tall stems act as lever arms that torque and bind if pressed off-center, and leave less room for a plunger guide sleeve. Only use long stems to clear tall neighboring components or large PCB-to-case gaps.

### DigiKey search tips
- **Category:** Start in `Product Index > Switches > Tactile Switches` (not `Pushbutton Switches`, which is mostly panel-mount/industrial).
- **Useful Filters:** `In Stock`, exclude `Marketplace Products`, `Active`, `SPST-NO`, `Top Actuated`, `Through Hole` (stronger mechanically) or `Surface Mount`, `Operating Force` (`100gf–200gf`), and `Packaging` (`Bulk`, `Tube`, `Cut Tape`, `Bag`).
- **Actuator Material / Travel Gotcha:** DigiKey doesn't have top-level filters for silicone actuators or travel distance—use "Search Within Results" (`soft`, `silicone`, `silent`) or filter by `Ingress Protection = IP67` as a proxy, then verify on the product detail page.

### 3D-printed enclosure button architectures
- **Captured 3D-Printed Plunger (Best all-rounder):** A separate printed cap with a bottom flange dropped into the case from the inside. No flex fatigue, works in PLA, zero added spring force. Leave **0.2–0.3 mm radial clearance** and make the guide sleeve **≥3–4 mm tall** so it moves strictly vertically without tilting/binding.
- **Commercial Snap-On Caps:** Many 6×6 mm switches (e.g., Omron `B3F`) accept cheap injection-molded caps. Smooth feel, no wobble, but limited to standard shapes/heights.
- **3D-Printed Cantilever (Living Hinge):** Single-piece, no rattle, but **avoid PLA** (PLA creeps/sags permanently under stress—use PETG/ABS/Nylon). Also adds plastic spring stiffness to the switch force and requires tight Z-tolerances.
- **TPU Membrane Overlay:** Great soft-touch feel and dust/splash protection, zero rattle, but requires TPU tuning so it doesn't over-dampen the click.
- **PCB Support:** Always put a 3D-printed support rib or standoff directly underneath the button area so the PCB doesn't flex when pressed (prevents mushy feel and cracked solder joints).

## PCB mounting hardware (standoffs, screws & sourcing)

### Sourcing & cost trade-offs (DigiKey vs. McMaster-Carr)
- **Bundling on DigiKey:** DigiKey is an authorized distributor for **Adafruit** (Perma-Proto boards, breakout boards) and stocks PCB hardware from **RAF Electronic Hardware**, **Essentra Components**, **Keystone Electronics**, **Würth Elektronik**, and **Harwin**. Bundling small hardware quantities with a DigiKey order avoids paying shipping twice.
- **McMaster-Carr shipping:** No flat-rate or free-shipping tier—charges actual negotiated carrier rates (typically **$10–$15** UPS Ground for small hardware boxes, usually next-day). Watch out for **split-warehouse shipments** (two separate shipping charges if cart items aren't at the same regional warehouse) and long stock (>36"–44").
- **Why some nylon standoffs cost ~$1.50–$1.90 each:** Low-volume imperial combos (e.g., `#2-56` × `7/16"` nylon hex from RAF/McMaster) are **screw-machined** from solid bar stock and individually tapped. Cheaper alternatives:
  - **Injection-molded nylon** (e.g., Essentra `14HTSP` hex / `15TSP` round series): ~$0.40–$0.70 each.
  - **Unthreaded nylon spacer + long screw/nut:** ~$0.15–$0.30 each.
  - **Metal standoffs** (aluminum/brass): ~$0.40–$0.65 each (durable threads, but electrically conductive—verify trace clearance around mounting holes).
  - **Metric M2.5/M3 nylon kits:** High-volume injection-molded kits run ~$10–$15 for 150–400+ pieces (~$0.03–$0.05 each).

### Hole clearance, screw length & head selection
- **2.5 mm PCB mounting holes:** **`M2`** (2.0 mm OD) and **`#2-56`** (2.18 mm OD) clear a 2.5 mm hole cleanly. **`M2.5`** (~2.45–2.50 mm OD) is a tight/risky fit in an exact 2.5 mm plated-through hole and may bind unless the hole is ~2.6–2.7 mm.
- **Length math (don't bottom out):** Filter by **`Length - Below Head`**, *not* `Length - Overall` (which includes head height). For screws entering both ends of a female-female standoff, keep `top penetration + bottom penetration < standoff length` (e.g., two `1/4"` screws through `1.6 mm` / `0.062"` PCBs penetrate `0.188"` each = `0.376"`, safely clearing a `0.438"` standoff).
- **Head & drive types:** Use **`Pan`** or **`Binding`** heads (flat underside seats cleanly on a PCB; avoid `Flat`/countersunk). Prefer **`Phillips`** over **`Slotted`** to avoid screwdriver slip on PCBs, though slotted nylon screws are manageable at low PCB torque.
- **Torque caution:** Metal screws will easily strip soft nylon standoff threads—stop as soon as the head seats snugly.

### DigiKey search tips
- **Always apply:** `In Stock`, exclude `Marketplace Products` (avoids separate third-party shipping), and `Active`. Enter your target quantity and sort by **Unit Price (Low → High)**.
- **Check total cost at MOQ:** A 100-pack at $0.0575/ea ($5.75 total) is cheaper than buying 8 individual screws at $0.74/ea.
- **Standoffs:** `Hardware, Fasteners, Accessories > Board Spacers, Standoffs` — filter `Hex Standoff` (wrench flats) or `Round Standoff` (cheaper), `Threaded`, `Female, Female`, `Screw, Thread Size`, and `Between Board Height` (include standard metric heights like `10–12 mm` if flexible).
- **Screws:** `Hardware, Fasteners, Accessories > Screws, Bolts` — filter `Machine Screw`, `Thread Size`, `Screw Head Type`, `Drive Type`, and `Length - Below Head`.

## Board-mount DC-DC switching regulators (3-SIP) & decoupling capacitors

### Linear vs. 3-SIP Switching Regulators ("7805 Replacements")
- **SIP (Single In-line Package):** All pins sit in a single straight row on standard `2.54 mm` (`0.1"`) pitch for easy through-hole soldering. Standard 3-SIP pinout matches the classic 7805 (`Pin 1: +Vin`, `Pin 2: GND`, `Pin 3: +Vout`)—always verify on the datasheet, especially for right-angle variants.
- **Why switching over linear:** Linear regulators (like a 7805 or the Arduino Nano's onboard regulator at 24V) burn excess voltage as heat (`~21%` efficiency for `24V -> 5V`, wasting `~1.9 W` at `100 mA`). A 3-SIP switching (buck) regulator encapsulates the controller IC, MOSFET, inductor, and fixed feedback network in one potted block, achieving `~90–96.5%` efficiency (`<0.1 W` heat at `100 mA`).
- **Why cheap adjustable buck modules fail on 24V:** Generic hobbyist modules often have `25V`-rated capacitors or `28V`-max ICs that degrade from hot-plug inductive voltage spikes (`35–40V+` when plugging in a 24V barrel jack), plus trimmer potentiometers that drift/oxidize over time. Industrial fixed-output 3-SIP modules (XP Power, RECOM, Murata, Traco Power, Bel Power) rated to `≥36V` avoid these failure modes.

### Arduino Nano Powering Trade-Off (`5V` Pin vs. `VIN` Pin)
- **5V Regulator → Nano `5V` pin:** Highest overall efficiency (bypasses onboard linear regulator), but do *not* plug in USB-C while external power is live without an isolation jumper/diode.
- **9V Regulator → Nano `VIN` pin:** Foolproof for plugging in USB-C anytime (the Nano's onboard power-switching circuit handles USB + `VIN` safely), and dropping `9V -> 5V` at `~50–100 mA` only dissipates `~0.2–0.4 W` on the Nano.

### Input Protection & Star Grounding
- **Input/Output Capacitors:** Always check the regulator datasheet's *Typical Application* circuit. Placing a `50V`-rated aluminum electrolytic capacitor (`10–47 µF`) across `VIN` and `GND` right next to the regulator uses the capacitor's natural ESR to damp 24V hot-plug ringing.
- **Electrolytic Lifetime Rule of Thumb:** Rated life (e.g., `1000 hrs @ 105°C`) roughly doubles for every `10°C` drop in operating temperature—so a `105°C`-rated cap running at room temperature (`~25–30°C`) lasts `15+` years. Always observe polarity (`+` to supply rail, `-` striped side to `GND`).
- **Optional TVS Diode:** A unidirectional through-hole TVS diode (e.g., `P6KE30A`) across `24V` and `GND` at the input barrel jack provides extra surge clamping below `36V`.
- **Star Grounding (PCB Layout):** High-current PWM loads (like LED strips via a MOSFET) and low-current logic (regulator, MCU, I2C peripherals) share the same `GND` net in the schematic, but should be routed as separate return paths meeting at the input power jack `GND` pad so PWM switching current doesn't cause ground bounce on I2C lines.

### DigiKey Search Tips
- **3-SIP Switching Regulators:** Start in `Power Supplies - Board Mount > DC DC Converters` (not `PMIC - Voltage Regulators`). Filter `In Stock`, `Active`, exclude `Marketplace Products`, `Type` = `Non-Isolated PoL Module` + `Linear Regulator Replacement` + `High Voltage - Non-Isolated Module` (exclude `Isolated Module`), `Number of Outputs` = `1`, `Mounting Type` = `Through Hole` (and `Right Angle` if needed), `Package / Case` = `3-SIP` / `3-SIP Module`, `Voltage - Input (Max)` ≥ `36V`, `Voltage - Input (Min)` ≤ `11V` (for 12V compatibility), and target `Voltage - Output 1` (`5V` or `9V`).
- **Electrolytic Capacitors:** `Capacitors > Aluminum Electrolytic Capacitors` — filter `In Stock`, `Active`, exclude `Marketplace Products`, `Through Hole`, `Radial, Can`, `Voltage - Rated` = `50 V`, `Operating Temperature` = `105°C` max, and `Height - Seated (Max)` to clear enclosure standoffs.
