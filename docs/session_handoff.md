# Sunrise Alarm PCB — Session Handoff & Resume Guide

> **Purpose:** Self-contained checkpoint for picking this project back up in a brand-new conversation or after a break. Upload this file alongside `docs/implementation_notes.md` and `docs/reference.md` to restore full context immediately.

---

## 1. Exact Current Progress (Where We Paused)

### Repository, Altium Project & Parts Order — **DONE**
- Local Altium Designer project created and committed to GitHub at `hardware/altium/sunrise_alarm/sunrise_alarm.PrjPcb`.
- `.gitignore` is configured and verified (ignoring Altium's `History/`, `__Previews/`, logs, and lock files).
- Core project files created and linked:
  - `sunrise_alarm.SchDoc` & `sunrise_alarm.PcbDoc`
  - `Libraries/sunrise_alarm.SchLib` & `Libraries/sunrise_alarm.PcbLib`
- **DigiKey Order Complete (`DK_PACKLIST_139047270`):** All 11 line items ordered/shipped (Panasonic `EVQ-P0D07K` switches, Adafruit `4440` OLED, Adafruit `3013` RTC, Sullins `PPTC081/061/151LFBN-RC` headers, Essentra `15TSP055` standoffs & `010256B025` screws, XP Power `RBT05W24S09` 9V converter, Panasonic `EEA-GA1H100H` 10 µF caps, Same Sky `PJ-102AH` barrel jacks).

### Component Library (`sunrise_alarm.PcbLib` & `sunrise_alarm.SchLib`) — **ALL DONE**

- **Adafruit 3013 DS3231 RTC (`ADAFRUIT_3013_DS3231`) — DONE**
  - [x] Footprint complete in `sunrise_alarm.PcbLib`:
    - 8 plated header pads (`1`–`8`, `1.05 mm` hole, `1.7 mm` copper pad, `2.54 mm` pitch).
    - 2 unplated mechanical mounting holes (`Designator = 0`, `2.5 mm` hole, `2.5 mm` copper X/Y) at `(0mm, 12.7mm)` and `(17.78mm, 12.7mm)`.
    - **Mounted IC-side down (flipped)** at `Standoff Height = 11.0 mm` so the CR1220 battery holder faces outward (prevents collision with the female header/standoffs and allows easy battery swaps). Pads renumbered `8`–`1` with Pin 1 dot under Pad 1 (`VIN`).
    - Bundled 3D bodies: extruded `8.5 mm` Sullins female header (`20.8 mm × 2.6 mm`) + two `7/16"` (`11.11 mm`) standoffs.
    - `Top Overlay` silkscreen outline (`23.0 mm × 17.6 mm`), Pin 1 dot, and `6.0 mm` diameter standoff keepout circles.
  - [x] Schematic symbol complete in `sunrise_alarm.SchLib`:
    - `ADAFRUIT_3013_DS3231` (`U?`, `DS3231 RTC`), Pins `1`–`8` (`VIN, GND, SCL, SDA, BAT, 32K, SQW, RST`) pointing outward, linked 1-to-1 to footprint.

- **Panasonic `EVQ-P0D07K` Pushbuttons (`PANASONIC_EVQP0D07K`) — DONE**
  - [x] Imported from Panasonic/SamacSys zip via Altium's Eagle Import Wizard (`EVQP0D07K.lbr`), copied into `sunrise_alarm.PcbLib` and `sunrise_alarm.SchLib`, official `EVQP0D07K.stp` 3D model embedded and aligned, and footprint re-linked.

- **XP Power `RBT05W24S09` 9V 3-SIP Switching Regulator (`XPPOWER_RBT05W24S09`) — DONE**
  - [x] Footprint complete in `sunrise_alarm.PcbLib`:
    - 3 through-hole pads on `100 Mil` (`2.54 mm`) pitch (`1.1 mm` **round** drill holes, `1.8 mm` copper pads, rectangular copper shape on Pad 1).
    - Official XP Power `.STEP` embedded and aligned (`10.2 mm` height, clears `11.13 mm` standoffs).
    - `Top Overlay` silkscreen outline (`11.6 mm × 7.6 mm`) and Pin 1 dot.
  - [x] Schematic symbol complete in `sunrise_alarm.SchLib`:
    - `XPPower_RBT05W24S09` (`U?`, `RBT05W24S09`), Pins `1` (`+Vin`), `2` (`GND`), `3` (`+Vout`) arranged for clean left-to-right wiring, linked to footprint, and populated with Octopart/MPS supplier link, parameters, and datasheet URL.

- **Adafruit 4440 0.91" OLED (`ADAFRUIT_4440_OLED`) — DONE**
  - [x] Footprint complete in `sunrise_alarm.PcbLib`:
    - 6 plated header pads (`100 Mil` / `2.54 mm` grid, `1.05 mm` hole, `1.7 mm` pad, Pad 1 rectangular) aligned with official Adafruit `.STEP` at **`Standoff Height = 11.0 mm`**.
    - Unplated `2.5 mm` mounting holes (`Designator = 0`, `1.10" × 0.65"` / `27.94 mm × 16.51 mm` spacing verified from Adafruit 4440 STEMMA QT fabrication print).
    - Bundled 3D bodies: `8.50 mm` Sullins 6-pin female header (`15.74 mm × 2.54 mm`) + Essentra `15TSP055` cylinder standoffs (`Radius = 2.39 mm`, `Height = 11.13 mm`).
    - `Top Overlay` silkscreen (`1.30" × 0.86"` / `33.02 mm × 21.84 mm`), Pin 1 marker, and `6.0 mm` standoff keepout circles.
  - [x] Schematic symbol complete in `sunrise_alarm.SchLib`:
    - `ADAFRUIT_4440_OLED` (`U?`, `0.91" 128x32 OLED`), verified pin order **`1`–`6`: `VIN, 3Vo, GND, Reset, SCL, SDA`** (corrected from earlier draft), linked to footprint.

- **Panasonic `EEA-GA1H100H` 10 µF 50V Radial Electrolytic Capacitors (`C1`, `C2`) — DONE**
  - [x] Imported from `.lbr` via Eagle Import Wizard, copied into `sunrise_alarm.PcbLib` and `sunrise_alarm.SchLib`, 3D `.STEP` embedded and aligned (`7.0 mm` tall, `2.50 mm` lead spacing), `+`/`-` polarity verified, and footprint re-linked.

- **Same Sky (CUI) `PJ-102AH` Barrel Jacks (×2) — DONE**
  - [x] Added to `sunrise_alarm.PcbLib` and `sunrise_alarm.SchLib` (Bottom-side, `2.0/2.1 mm` ID / `5.5 mm` OD, slotted holes for flat blade pins) with 3D model aligned.

- **Arduino Nano (`ARDUINO_NANO`) — DONE**
  - [x] Footprint complete in `sunrise_alarm.PcbLib`:
    - 30 plated pads (`2×15` rows on `100 Mil` pitch, `600 Mil` / `15.24 mm` center-to-center row span).
    - Bundled two `1×15` Sullins `PPTC151LFBN-RC` (`8.50 mm`) female header 3D bodies + GrabCAD USB-C Nano `.STEP` aligned at `11.0 mm`.
    - `Top Overlay` full Nano outline (`~45 mm × 18 mm`), Pin 1 dot, and `USB` orientation label.
  - [x] Schematic symbol complete in `sunrise_alarm.SchLib`:
    - Functional grouping (Power `3V3/5V/VIN` on top, both `GND`s on bottom, Analog/Control/UART on left, Digital `D13–D2` on right) with DIP-30 counter-clockwise numbering (`1 = D13` to `15 = VIN`, `16 = TX1` to `30 = D12`) and pin-function hints (`A4/SDA`, `A5/SCL`, `D9~/D10~ (T1)`, `D13/LED`, `A6/A7 (ADC)`, etc.), linked to footprint.

- **RFP30N06LE MOSFET (`RFP30N06LE`) — DONE**
  - [x] Extracted from DigiKey `.IntLib` into `sunrise_alarm.PcbLib` & `sunrise_alarm.SchLib`, Mouser `.STEP` embedded and aligned (vertical `TO-220AB`, `1 = Gate`, `2 = Drain / Tab`, `3 = Source`).
  - [x] Verified against datasheet: true 5V logic-level (`rDS(ON) = 0.047 Ω @ VGS = 5V`, `~0.11 W` dissipation at `1.5 A`, no heatsink needed). Standard `TO-220-3` (`G-D-S`) footprint also supports active drop-in replacements (e.g., `IRLZ44NPBF`) if ever needed.

- **Through-Hole 1/4 W Axial Resistors (`RES_TH_0.25W`) — DONE**
  - [x] Downloaded Yageo 1/4 W axial resistor from Altium Manufacturer Part Search (`.SchLib`/`.PcbLib` + 3D model), stripped part-specific `1 kΩ` metadata/supplier links, and generalized into a reusable 1/4 W axial template (`Comment = =Value`) for the `10k` MOSFET gate pulldown and `220R`/`330R` gate series resistors.

### Next Up — **Schematic Capture (`sunrise_alarm.SchDoc`) & PCB Layout (`sunrise_alarm.PcbDoc`)**
- [ ] Pull exact pin assignments from `firmware/config.h` (confirming PWM pin is `D9`/`D10` Timer 1 and buttons use `INPUT_PULLUP` on valid pins).
- [ ] Wire **`sunrise_alarm.SchDoc`** (power, 9V regulator + `C1`/`C2`, Arduino Nano, RTC, OLED, buttons, MOSFET + gate resistors, barrel jacks) and run ERC.
- [ ] Push schematic to **`sunrise_alarm.PcbDoc`**, place UI on Top and guts on Bottom (press **`L`** to flip), route traces (with Star Grounding for LED PWM return), run DRC, and export 3D `.STEP` for Onshape enclosure design.

---

## 2. Key Decisions Made So Far

1. **Dual-Sided Architecture (UI on Top, Guts on Bottom):**
   - **Top of PCB:** Only the **Adafruit 4440 OLED** and **Panasonic `EVQ-P0D07K` pushbuttons**.
   - **Bottom of PCB:** Arduino Nano, Adafruit 3013 RTC, XP Power `RBT05W24S09` 9V regulator + `EEA-GA1H100H` caps, RFP30N06LE MOSFET, `PJ-102AH` barrel jacks, and resistors.
   - **Altium Rule:** Always build **all** footprints normally on the **Top Layer** in `.PcbLib`. When placing bottom-side components in `.PcbDoc`, drag the component and press **`L`** so Altium automatically flips and mirrors pads/silkscreen/3D model to the Bottom Layer.
2. **Single Power Supply (Decided & Ordered):**
   - Power the Arduino Nano from the 12–24V LED strip supply via an industrial 3-SIP 9V switching regulator (**XP Power `RBT05W24S09`**) feeding the Nano's `VIN` pin (safe to plug in USB-C anytime), with **Panasonic `EEA-GA1H100H`** (`10 µF / 50V`) input/output capacitors (`C1`, `C2`).
3. **Buttons & Enclosure UI Alignment (Decided):**
   - Selected **Panasonic `EVQ-P0D07K`** (`7.45 mm` tall, 130 gf, 1M cycles, over-travel) paired with **captured 3D-printed plungers** (flanged cap, `≥1.0 mm` centered contact nub, `3–4 mm` guide sleeve) → puts the top of the 3D-printed lid at **`~13.5–14.0 mm`** above the PCB.
4. **OLED Switched from Direct-Solder to Socketed (Decided):**
   - Because the `7.45 mm` buttons + captured plungers already put the lid at `~13.5–14.0 mm`, socketing the OLED on an **`8.50 mm` Sullins `PPTC061LFBN-RC` female header** + **`0.438"` (`11.13 mm`) `#2-56` nylon standoffs** brings the OLED glass to **`~14.1 mm`** (nearly flush with the lid).
   - Also cleanly clears the `2.95 mm` STEMMA QT connectors on the back of the OLED, eliminates board flex, and makes the OLED swappable.
5. **RTC Orientation (Decided):**
   - Mounted **IC-side facing the PCB** (CR1220 battery holder facing outward) at `11.0 mm` standoff height to avoid battery holder collision with the female header/standoffs and allow easy battery replacement.
6. **MOSFET Orientation (`RFP30N06LE`) — Vertical TO-220 (Decided):**
   - Mounted **vertically** (`~17.5–19 mm` tall) on the bottom side. Because the socketed Nano and RTC already establish a `~16 mm` bottom-side stackup, vertical mounting adds only `~2–3 mm` of depth while saving PCB area and avoiding Drain-tab trace clearance hazards.
7. **Standoffs, Screws & Female Headers (Finalized & Ordered on DigiKey):**
   - **Standoffs:** **Essentra `15TSP055`** (`0.438"` / `11.13 mm` long, `0.188"` OD, molded round nylon `#2-56` female-female).
   - **Screws:** **Essentra `010256B025`** (`1/4"` below-head, `#2-56` nylon binding head, slotted drive).
   - **Female Headers:** Sullins `8.50 mm` straight tin-plated (`PPTC061LFBN-RC` 6-pin OLED, `PPTC081LFBN-RC` 8-pin RTC, `PPTC151LFBN-RC` 15-pin ×2 Arduino Nano).
   - **PCB Footprint Practice:** Bundle female header and standoff 3D bodies directly inside module footprints in `.PcbLib` so Onshape enclosure exports stay mechanically accurate.

---

## 3. Open Decisions Still To Be Made

1. **Exact Pin Mapping (`config.h`):** Before drawing `sunrise_alarm.SchDoc`, pull the exact pin assignments from `firmware/config.h` (confirming PWM pin is `D9`/`D10` Timer 1 and buttons use `INPUT_PULLUP` on valid pins).
