# Project: Arduino Sunrise Alarm Clock

Source of truth for design decisions, component selections, and implementation checklists.

Goal for this project is to implement a programmable light alarm, which gradually brightens an LED strip over a user-defined time. Gradual brightening is accomplished using a PWM signal with a slowly increasing duty cycle. The user should be able to set the clock time, alarm time, and alarm duration.

## Status

### Oct 2026
- **Functional Prototype:** Light alarm is functioning and has been running reliably for over 2 years. The RTC successfully maintains current time when power is disconnected/reconnected (using its coin cell battery). The alarm triggers at the correct time and gradual brightening works.
- **Current Hardware:**
  - Soldered onto two protoboards which are connected vertically with screws and standoffs.
  - Barrel jacks are hot-glued in addition to soldering because they became wiggly over time.
  - Housed inside 3D printed case (incomplete- not fully enclosed).
- **Firmware:** Recently did a major overhaul of `firmware.ino`, moving to a `menu -> options` UI design that is more intuitive and makes it easier to add new features/options.
- **Documentation:** Added this documentation file to track design decisions and progress. Also added `docs/reference.md` for keeping general notes as I learn more about Arduino, various components, etc.

## Next steps
Move the project from a two-layer soldered protoboard (bulky, fragile) to a PCB (slimmer and sturdier) housed in a more refined 3D-printed case. Also move to Altium Designer (previously tried using EasyEDA desktop in projects offline mode).

- [x] Set up local Altium Designer project (`sunrise_alarm.PrjPcb`) and custom library files (`.SchLib` and `.PcbLib`).
- [x] Gather or create schematic symbols, PCB footprints, and 3D `.STEP` models for all components.
- [ ] Create the circuit wiring schematic (`.SchDoc`).
- Design the PCB layout (`.PcbDoc`). Goal is a compact board with an intuitive button layout and solid mechanical mounting for the barrel jacks, as well as mounting holes or mechanism for the 3D-printed case.
- Export the PCB 3D `.STEP` model and design the 3D-printed enclosure around it.
- Order PCB, solder components, test, etc.

## Things I still need to look into / decide on:
- *(Decided — Single Power Supply)* Powering the Arduino Nano from the 12–24V LED strip supply via an industrial 3-SIP 9V switching regulator (`XP Power RBT05W24S09`) feeding the Nano's `VIN` pin, with `Panasonic EEA-GA1H100H` `10 µF / 50V` input/output capacitors.


## Ideas for future improvements

### Firmware:
- **Exponential/Logarithmic Dimming Curve:** Change the brightening curve from linear to exponential or logarithmic. The current linear curve feels too abrupt at the very beginning and too slow near the end.
- **OLED Screen Timeout:** Add an automatic screen timeout to prevent OLED burn-in and extend display lifespan.
- **Refined Button Long-Press Acceleration:** Adjust button handling so it waits slightly longer before entering "continuous" increment/decrement mode on a long press, and increments faster once engaged. Disable continuous mode on binary toggles (e.g., turning the screen on/off).

### Hardware:
- **Input Surge Protection (Optional):** Add a through-hole unidirectional TVS diode (e.g., `P6KE30A`) across `24V` and `GND` near the input barrel jack if board space permits.


---

## Components

All components will be hand-soldered, so they must be through-hole or larger footprints/breakout modules.

| Component | Protoboard (current prototype) | PCB (planned) | Notes |
|:---|:---|:---|:---|
| **LED Strip** | 24V input LED strip | No change | For reference, one past strip I bought (not the current one I have): 150 LEDs total, 30 LEDs/m, 5m long, 150 Lumens, 3000K, 12V power supply (the current strip uses 24V input). |
| **Microcontroller** | Arduino Nano w/ ATmega328P (*not* "old bootloader") | No change | |
| **Real-Time Clock (RTC)** | DS3231 w/ generic HW-084 board (LIR2032 battery) | [DS3231 w/ Adafruit 3013 board](https://www.adafruit.com/product/3013) (CR1220 battery) | Adafruit's board is significantly more compact than generic version. Yay! |
| **Screen** | Generic 0.91" 128x32 OLED | [Adafruit 0.91" 128x32 OLED (4440)](https://www.adafruit.com/product/4440) | Both use SSD1306 driver; official 3D CAD model. Verified pinout (`1–6`): `VIN, 3Vo, GND, Reset, SCL, SDA`. |
| **Buttons** | Standard two-pin push buttons | [Panasonic EVQ-P0D07K](https://www.digikey.com/en/products/detail/panasonic-electronic-components/EVQ-P0D07K/503179) (DigiKey: `P10844S-ND`) | 130 gf, 1M cycles, 7.45mm tall, through-hole vertical snap-action w/ over-travel. Plan to buy pack of 10 (~$3). |
| **MOSFET (PWM control)** | Likely IRLB8748 (by Infineon), 30V 78–92A | RFP30N06LE (by Fairchild/onsemi), 60V 30A | Already own; verified 5V logic-level (`rDS(ON) = 0.047 Ω @ 5V`, `~0.11 W` @ 1.5A, vertical TO-220). Obsolete on DigiKey. |
| **Barrel Jacks** | 2.1mm ID, 5.5mm OD | Same Sky (formerly CUI Devices) `PJ-102AH` (DigiKey: `CP-102AH-ND`) | 2.0/2.1mm ID, 5.5mm OD through-hole solder barrel jack. |
| **LED Power Supply** | 24V 1.5A output | No change | Of course this is always dependent on the LED strip being used. |
| **Arduino Power Supply** | 5V USB-C | Single 12–24V supply via 9V regulator → Nano `VIN` | Eliminates separate USB-C power cable while keeping USB-C safe to plug in anytime for firmware updates. |
| **9V Switching Regulator** | none | [XP Power RBT05W24S09](https://www.digikey.com/en/products/detail/xp-power/RBT05W24S09/26667108) (DigiKey: `1470-RBT05W24S09-ND`) | 11–36V in, 9V 500 mA out, 3-SIP through-hole, 10.2 mm tall, 96.5% eff, 7–14M hrs MTBF, continuous SCP (~$2.39). |
| **Regulator Capacitors (`C1`, `C2`)** | none | [Panasonic EEA-GA1H100H](https://www.digikey.com/en/products/detail/panasonic-industry/EEA-GA1H100H/2513345) (DigiKey: `P15843CT-ND`) | 10 µF, 50V radial through-hole aluminum electrolytic, 7.0 mm tall, 2.50 mm lead spacing, 105°C (~$0.38 ea; ordering 4 for spares). |
| **Standoffs** | none | [Essentra 15TSP055](https://www.digikey.com/en/products/detail/essentra-components/15TSP055/11638031) (DigiKey: `145-15TSP055-ND`) | 0.438" (11.13mm) long, 0.188" OD, round nylon #2-56 female-female (~$0.51 ea / $0.39 @ 10). [Digikey search](https://www.digikey.com/en/products/filter/board-spacers-standoffs/582?s=N4IgjCBcoEwJxVAYygMwIYBsDOBTANCAPZQDaIAzACwBsNFMIAuoQA4AuUIAyuwE4BLAHYBzEAF9CYABwVEIFJAw4CxMpQCsVKjAiEKcaQAYYNEISpGA7EaobmbTpB79hYySCtUI0BWix4hCSQ5DAMYGaEYbr2LCAcXLyCohJSNFbS8orKgWohIN4yRhBxCc5Jbqngsgi%2B2QGqweQUNmBWCPo2FNId4BRypU4uye5ShrXI-ipB6kbMHgC0jHVQ-ACujeqxixN%2BkOub%2BSXiJ0A) |
| **Screws** | none | [Essentra 010256B025](https://www.digikey.com/en/products/detail/essentra-components/010256B025/10242109) (DigiKey: `RPC7501-ND`) | 1/4" (0.250") below-head length, #2-56 nylon binding head, slotted drive (~$0.11 ea, Qty 1). [Digikey search](https://www.digikey.com/en/products/filter/screws-bolts/572?s=N4IgjCBcpgTB0QGMoDMCGAbAzgUwDQgD2UA2uAMwUgC6hADgC5QgDKjATgJYB2A5iAC%2BhMAA5qiFJAw4CxMiAoB2AAyiArADZaDZpDadeA4SCUAWUVFBSZeQiUjkwmlRQh0QTFu278hIgE5RAKtkNCw7eUcQFVoTAFpYUKlOAFc5B3J1OMJ4kMkoNIyFd0EyoA) |
| **Female header sockets** | not sure | 8.5mm length plastic body | Combined with standard 2.54mm plastic body of male spacer pins this makes ~11mm total standoff distance of PCB to breakout boards. [Digikey search](https://www.digikey.com/en/products/filter/headers-receptacles-female-sockets/315?s=N4IgjCBcoEwBxVAYygMwIYBsDOBTANCAPZQDaIAzAKzUAMA7CALqEAOALlCAMrsBOASwB2AcxABfQgDYAnIhApIGHAWJkQAFjBg4MxixAcuvQaImE4CaArRY8hEpHLwwW2iEJ6qYCszadIHn5hMUkQKl15RWV7NSdNWipaWhg-QwCg01DCMHoZd2tou1VHcj0YKTSjQJMQ83AZSMLbFQd1dyYwmFowVOalYrb4sFoKWgQc2ikaD3BxyyqM2rMunqtkFtjShopInJld-X9jYJXCGFy%2BjYHWuPIIA2qQADkAVwBbXEEUMIBaK5skH4rxK6iozHEXXUqFw7ywuAABAALXDoAAmX2wEKAA) / [Digikey 6 pin](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPTC061LFBN-RC/810145) / [Digikey 8 pin](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPTC081LFBN-RC/810147) / [Digikey 15 pin](https://www.digikey.com/en/products/detail/sullins-connector-solutions/PPTC151LFBN-RC/810153) |

### Component Design Notes & Constraints
- **LED Strip:**
  - Generally 12–24V input, so the PCB should safely support that voltage/current range.
  - Currently only supporting non-addressable LED strips with a barrel jack connection that accept simple PWM dimming. Avoiding programmable/remote-controlled RGB strips for now until further research.
- **Barrel Jacks:**
  - **Depth:** If buying new barrel jacks, ensure **11mm inner depth** (matches existing plugs; some jacks are only 9–9.5mm deep).
  - **Diameter Verification:** To verify my barrel jack ID/OD, I used a 5/64" (1.98mm) drill bit, which fits, while a 3/32" (2.38mm) drill bit did not fit (ruling out 2.5mm ID).
  - **Current Rating:** Standard barrel jacks are rated around 2–2.5A. If upgrading to a 12V 3A LED strip later, upgrade to high-current barrel jacks.
- **Screen Upgrade Trade-off:**
  - I considered upgrading to a larger [Adafruit 0.96" 128x64 OLED](https://www.adafruit.com/product/326). Enclosure size isn't an issue, but a 128x64 display requires a 1024-byte memory buffer, which is half of the Arduino Nano's 2048 bytes of SRAM. Sticking with 128x32 for now. If I want to upgrade in the future, probably need to upgrade the microcontroller. Worth looking into probably (or at least interesting/fun to research).
- **Buttons (`Panasonic EVQ-P0D07K` + 3D-Printed Plungers):**
  - **Why this switch:** Vertical snap-action switch (designed for mouse buttons / long-hour use) with 130 gf actuation force, 1M-cycle life, crisp click, and **over-travel** (0.5 mm pre-travel + ≥0.2 mm over-travel). Over-travel feels much nicer for rapid pressing or holding down (e.g., menu scrolling) and absorbs 3D-printed Z-axis tolerance errors far better than standard 0.25 mm tact switches.
  - **Soldering caution:** Unsealed switch---avoid flooding the leads with liquid flux so flux doesn't wick inside and cause flaky contacts.
  - **Alternatives if revisiting later:** E-Switch `TL6100AF160QP` (160 gf) or `TL6100AF130QP` (130 gf) (~$0.99–$1.15 ea).
  - **3D-Printed Plunger / Enclosure Design:**
    - Use **captured 3D-printed plungers** (flanged cap dropped into case from inside).
    - **Centered contact nub:** The black push plate only protrudes **0.75 mm** above the 6.2×6.2 mm housing (7.45 mm total height). Add a **~2.0–2.5 mm diameter, ≥1.0 mm tall nub** on the underside of the plunger so it presses *only* the actuator and clears the housing through the full ~0.7 mm stroke.
    - **Guide sleeve & PCB support:** Keep the plunger guide sleeve **≥3–4 mm tall** with **0.2–0.3 mm radial clearance** to prevent tilting/binding, and add a 3D-printed support rib/standoff underneath the PCB behind the buttons so the board doesn't flex.
- **Single Power Supply (`XP Power RBT05W24S09` + `Panasonic EEA-GA1H100H`):**
  - **Why 9V → Nano `VIN` (vs. 5V → `5V` pin):** Feeding `9V` into `VIN` lets the Nano's onboard power-switching circuit safely handle USB-C being plugged in while 24V is live. At `~50–100 mA` total logic load (Nano + RTC + OLED), the onboard regulator only dissipates `~0.2–0.4 W`.
  - **Why `RBT05W24S09` ($2.39):** Industrial-grade epoxy-potted 3-SIP switching regulator (`11–36V` input covers both 12V and 24V LED strips with transient headroom, `500 mA` output gives 5× current margin, `90–96.5%` efficiency, `7–14M hrs` MTBF, continuous short-circuit protection with auto-recovery, EN62368-1 approved, `10.2 mm` height fits cleanly inside the `11.13 mm` underside standoff envelope).
  - **Why `EEA-GA1H100H` ($0.38) for both `C1` & `C2`:** Matches the datasheet's *Typical Application* (`4.7–10 µF` input cap `C1` to damp 24V barrel-jack hot-plug spikes + `4.7 µF` output cap `C2` for ripple smoothing). Using the same `10 µF, 50V, 105°C` Panasonic electrolytic for both simplifies the BOM, fits easily at `7.0 mm` tall, and has a 15+ year effective lifespan at room temperature.
- **Standoffs & Screws (`Essentra 15TSP055` + `010256B025`):**
  - **Why `#2-56` for 2.5 mm holes:** `#2-56` (2.18 mm OD) clears 2.5 mm PCB mounting holes cleanly, whereas `M2.5` (~2.45–2.50 mm OD) risks binding in exact 2.5 mm plated-through holes.
  - **Why molded round nylon (`15TSP055`):** Matches the ~11 mm (`0.438"`) stack height of the 8.5 mm female headers + 2.54 mm male pin spacer, provides electrical insulation, and costs ~$0.39–$0.51 ea (vs. ~$1.49–$1.87 for machined nylon hex standoffs). Round body is easy to hold by hand/pliers at low PCB torque.
  - **Screw length & head (`010256B025` / `RPC7501-ND`):** `1/4"` (`0.250"`) below-head length through a 1.6 mm (`0.062"`) PCB penetrates `0.188"` into the standoff (~10.5 threads), leaving ~`0.062"` internal clearance when driving screws from both ends (`0.376" < 0.438"`). Binding head is thicker than a standard pan head for better slotted-drive strength in nylon.
  - **Alternatives if revisiting later:** Essentra `14HTSP112` (hex nylon, ~$0.69 ea), RAF `2056-256-AL-7` (hex aluminum, ~$0.56 ea, conductive), or BFirst `PMSSS 256 0025 PH` (stainless Phillips pan head, 100-pack for $5.75).

---

## Schematic & PCB

Buttons and screen should be mounted to top of PCB, while everything else gets mounted to bottom. This is so that the buttons and screen are accessible through the 3D printed enclosure without being crowded by the other components. Admittedly, they will still need to avoid the through-hole solder pads of the other components coming up through the bottom of the PCB.

Pin headers and standoffs: I plan to use `8.5 mm` Sullins female headers (`PPTC061LFBN-RC`, `PPTC081LFBN-RC`, `PPTC151LFBN-RC`) and `0.438"` (`11.13 mm`) Essentra `15TSP055` `#2-56` round nylon standoffs for the **RTC** (bottom), **Arduino Nano** (bottom, headers only), and **OLED** (top). Because the `7.45 mm` Panasonic `EVQ-P0D07K` switches + captured 3D-printed plungers put the top of the enclosure lid at `~13.5–14.0 mm` above the PCB, socketing the OLED (`8.50 mm` header + `2.54 mm` male spacer + `~3.1 mm` OLED = `~14.1 mm`) brings the screen glass nearly flush with the lid, clears the `2.95 mm` STEMMA QT connectors on the back of the OLED, prevents board flex, and makes the OLED swappable.

RTC orientation: Mount the Adafruit 3013 RTC **flipped (IC-side facing the PCB, CR1220 battery holder facing outward)** so the battery holder clears the female header and standoffs and allows easy battery replacement without disassembly.






### Schematic / wiring
- **Common Ground:** Connect `GND` across all subsystems (Arduino, RTC, OLED, 9V regulator, LED power supply ground, MOSFET source/pull-down resistor, and buttons).
- **9V Power Supply (`RBT05W24S09` + `C1`/`C2`):** Wire `Pin 1 (+Vin)` to `24V`, `Pin 2 (GND)` to `GND`, and `Pin 3 (+Vout)` to Arduino Nano `VIN`. Place `C1` (`10 µF, 50V`) across `Pin 1` & `Pin 2` and `C2` (`10 µF, 50V`) across `Pin 3` & `Pin 2` as close to the regulator as possible. **Observe polarity:** `+` lead to `+24V`/`+9V`, `-` (striped) lead to `GND`.
- **MOSFET Gate Pull-Down Resistor ($10\text{ k}\Omega$):** Place a $10\text{ k}\Omega$ resistor between MOSFET Gate and Source/GND to keep the MOSFET firmly off while the Arduino Nano boots and its pins float (prevents the LED strip from flashing at full brightness on power-up).
- **MOSFET Gate Series Resistor ($220\text{--}330\ \Omega$):** Place a $220\text{--}330\ \Omega$ resistor in series between the Arduino PWM output pin and the MOSFET Gate to limit sharp capacitive current spikes on PWM edges.
- **Buttons via `INPUT_PULLUP`:** Wire pushbuttons between digital input pins (`D2–D12` or `A0–A5`, excluding `D13`, `A6`, `A7`) and `GND`. The next firmware/hardware iteration will use the ATmega328P's internal $20\text{--}50\text{ k}\Omega$ pull-up resistors (`INPUT_PULLUP`, pin normally `HIGH`, goes `LOW` when pressed). This eliminates external pull-down resistors on each button!
- **PWM Pin Selection:** Route the MOSFET gate drive to `D9` or `D10` (16-bit Timer 1) if possible for flicker-free high-frequency PWM, or `D3`/`D11` (Timer 2). Avoid `D5`/`D6` (Timer 0 quirk where `analogWrite(pin, 0)` may not produce true 0% duty cycle).
- **I2C Bus (`A4` / `A5`):** Route `A4` (`SDA`) and `A5` (`SCL`) to both the DS3231 RTC and SSD1306 OLED.

### Footprint / PCB layout
- **Verify Pinouts Against Datasheets:** Double-check all downloaded symbols/footprints against datasheets—especially **Gate / Drain / Source** on the `RFP30N06LE` MOSFET and **Pin 1 (`+Vin`) / Pin 2 (`GND`) / Pin 3 (`+Vout`)** on the `RBT05W24S09` regulator.
- **Star Grounding (LED PWM vs. Logic Ground):** Route the high-current LED return path (`RFP30N06LE MOSFET Source → 24V Barrel Jack GND`) with a short, wide trace, and connect the low-current logic ground (`RBT05W24S09` / Arduino / RTC / OLED) to the barrel jack `GND` separately so PWM switching noise doesn't couple into the I2C bus.
- **Slotted Holes for Barrel Jacks:** Ensure the barrel jack footprint uses **slotted holes** (`Slot` hole type in Altium) for its flat blade pins rather than round holes. Verify the slot dimensions against the datasheet or caliper measurements.
- **Barrel Jack Overhang:** Consider placing the barrel jacks along the board edge with **1–2mm of overhang** off the side of the PCB for clean mating through the thickness of the 3D printed enclosure. Consider that this might cause difficulties with inserting the soldered/assembled PCB into the enclosure.

---

## Firmware

Full firmware is implemented in `firmware/firmware.ino` and `firmware/config.h`.