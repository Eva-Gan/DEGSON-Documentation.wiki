Select a fuse terminal block by matching three terminal-side dimensions (indicator option, fuse size, wiring capacity) with four fuse-side checks (voltage, derated current, breaking characteristic, breaking capacity). Confirm the terminal against [[IEC 60947-7-3](https://webstore.iec.ch/publication/4132)](https://webstore.iec.ch/publication/4132) or UL 1059, and the inserted cartridge fuse against [[IEC 60127-2](https://webstore.iec.ch/publication/809)](https://webstore.iec.ch/publication/809) or UL 248-14. A current number printed on the body alone does not establish suitability for a given branch circuit.

This guide covers DIN-rail mounted fuse terminal blocks for 5×20 mm and 6.3×32 mm cartridge fuses, and briefly the Type C (medium blade) automotive variant. It does not cover high-voltage HRC fuse disconnectors, service-disconnect switches or DC breakers; those are selected under IEC 60269 / IEC 60947-3 and are outside this article's scope.

## 1. Fuse Terminal Blocks: Function, Benefits and Typical Applications

A fuse terminal block integrates the fuse holder into the DIN-rail terminal's conductive path. Current flows in through one clamping unit, passes through the inserted cartridge fuse, and leaves through the opposite clamping unit. When the branch current exceeds the fuse's rated melting threshold, the fuse opens and the downstream load is isolated at that node—rather than at a remote fuse holder several terminals away.

Three practical reasons drive its use in control cabinets:

- **Cabinet space and wiring economy.** Removing a separate fuse-holder footprint and its two connecting jumpers saves DIN-rail length and reduces the number of crimped terminations per branch.
- **Faster maintenance.** A blown fuse is located at the labelled terminal; models with an LED indicator (see §2) show the fault without opening the live cabinet door or removing conductors.
- **Localised protection.** The fault envelope is limited to the single branch downstream of the terminal, rather than tripping a larger upstream device.

Typical application scenes:

- Branch protection inside industrial control cabinets—one load per fuse terminal, downstream of the main incoming device.
- PLC I/O, instrumentation and transmitter supply circuits, where short-circuit energy must be interrupted before it reaches the control module.
- Rail and vehicle power distribution, where the integrated clamping structure handles sustained vibration better than a plug-in external fuse holder (verify per the applicable vibration class, e.g. IEC 61373 for rolling stock).
- Service scenarios requiring rapid return-to-service—fuse replacement without disturbing conductor terminations.

Not suited to: main-incoming protection above the terminal's rated short-circuit withstand; isolation duty under load (a fuse terminal is not a disconnector; use a dedicated switch-disconnector per IEC 60947-3).

## 2. Model Lineup: Indicator, Fuse Size, Wiring Capacity and Structure

Selection crosses four dimensions. Each is an independent constraint and must be resolved before a part number can be fixed.

**Indicator option.** Non-indicating variants carry only the fuse clamp and the current path. LED variants parallel an indicator branch across the fuse: while the fuse is intact, the LED is short-circuited by the low fuse impedance and stays off; after the fuse opens, the LED sees nearly the full circuit voltage and illuminates. The LED's voltage class must be **matched to the circuit's maximum continuous operating voltage**, not to the fuse's voltage rating. A 250 V LED on a 24 V DC branch may fail to illuminate after a clearing event; a low-voltage LED on a mains branch may be damaged. DEGSON LED variants (e.g. DS4-HE-LD, DC4-HE-LD, STB4-HE-LD) are offered in 24 V, 60 V and 250 V classes; confirm the class against the datasheet for the exact part number.

**Fuse installation size.** The clamping cavity is dimensioned to a specific cartridge format. Inserting an undersized cartridge gives unreliable retention; an oversized one will not seat.


| **Fuse size** | **Standard (cartridge)** | **Typical branch current @25 °C** | **Typical use** |
| --- | --- | --- | --- |
| 5×20 mm | [[IEC 60127-2](https://webstore.iec.ch/publication/809)](https://webstore.iec.ch/publication/809) / UL 248-14 | ≤ 6.3 A (gL) or ≤ 10 A (per model) | Control, signal, PLC I/O, instrument supply |
| 6.3×32 mm | IEC 60127-2 / UL 248-14 | Up to 16 A per selected cartridge | Medium-power branches, higher prospective Isc |

**Wiring capacity.** This is the conductor cross-section range that the terminal body can clamp. It is independent of the fuse size: a 5×20 mm-compatible terminal may ship with a 0.2–4 mm² or 0.5–16 mm² clamping cage (per IEC 60947-7-1 conductor classes). Installing a 6.3 A fuse does not raise a terminal rated 10 A @ 25 °C (per IEC 60947-7-3) to a higher current carrying capacity.

**Structural type.** Lever, screw-cap and plug-in formats differ in operator access and cabinet density:

- Lever (swing-arm): the hinged carrier flips out; fuse status is visible from the front without removing the cover.
- Screw-cap: the cap unscrews to release the fuse; compact and robust for vibration-exposed installations.
- Plug-in: the fuse carrier plugs frontally into a fixed base; preferred where adjacent wiring is dense.

## 3. Fuse Specifications and the Five-Step Selection Method

Fuse terminal blocks are the carrier; the protection characteristic comes from the cartridge inserted. Breaking characteristic (fast-acting F, time-lag T per IEC 60127-2) is chosen from the load, not from the terminal: resistive and semiconductor loads take fast-acting; motors, transformers and large capacitive inputs take time-lag.

Verify the cartridge against five checks in order:

1. **Voltage rating.** The fuse's rated voltage ≥ the circuit's maximum continuous operating voltage. The rated voltage determines whether the arc can be extinguished at the moment of interruption; it is not a steady-state figure. A low-voltage cartridge in a high-voltage branch risks sustained arcing after melting.
2. **Rated current with thermal derating.** The nameplate current of a 5×20 mm or 6.3×32 mm cartridge is defined at 25 °C ambient per IEC 60127-2. Inside a closed cabinet at 55 °C, apply the manufacturer's derating curve (typically 10–20 % reduction per 25 °C above the reference). Confirm the terminal body's rated current @25 °C (e.g. DS4-HE: 10 A per IEC 60947-7-3) also bounds the selection.
3. **Breaking characteristic (F / T).** Fast-acting for resistive and semiconductor paths; time-lag for inductive or capacitive inrush. A mismatch either delays protection (time-lag on a sensitive branch) or causes nuisance opening (fast-acting on an inrush-prone load).
4. **Breaking capacity.** The cartridge's rated breaking capacity must exceed the prospective short-circuit current at the installation point. IEC 60127-2 classifies 5×20 mm cartridges as low (L, 35 A), enhanced (E, 150 A) or high (H, up to 1 500 A @ 250 V). If the prospective Isc exceeds the H class, move to 6.3×32 mm or to an upstream HRC fuse per IEC 60269.
5. **Coordination with the terminal and the downstream cable.** The cartridge's clearing I²t at the prospective Isc must stay below the downstream cable's short-circuit withstand I²t = k²·S² (per IEC 60364-4-43). As an illustrative calculation using assumed values, a 1.5 mm² Cu conductor (k = 115) withstands roughly k²·S² ≈ 29 756 A²·s. Read the clearing I²t of the selected cartridge at the prospective Isc (e.g. 1 kA for an H-class 5×20 mm cartridge) from its datasheet; the cable is protected only if that value is below 29 756 A²·s. This calculation is not a project test; verify with the specific cartridge datasheet and installation conditions.

## 4. DEGSON Fuse Terminal Block Series: Ratings and Candidates

The table below pairs each DEGSON fuse terminal series with its connection method, rated current, rated voltage, approvals and fuse format. Values are reference figures taken from the respective product datasheets at [[degson.com](https://www.degson.com/)](https://www.degson.com) and must be confirmed against the current datasheet for the exact part number before BOM release.


| **Series** | **Connection** | **Wiring capacity** | **Rated current @25 °C** | **Rated voltage** | **Fuse format** | **LED options** | **Standards** | **Typical scene** |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| DS4-HE | Push-in | 0.2–4 mm² (per IEC 60947-7-1) | 10 A (IEC); 10 A / 300 V (UL) | 500 V (IEC) | 5×20 mm | — | IEC 60947-7-3; UL 1059 | Control, PLC I/O ≤ 6.3 A |
| DS4-HE-LD24 (order no. 11040000162) | Push-in | 0.2–6 mm² rigid; 0.2–4 mm² flexible (24–10 AWG) | 6.3 A (IEC, III/3); 6.3 A Cu (UL, use groups B, C) | 24 V (IEC, III/3); 24 V (UL) | 5×20 mm | 24 V (60 V / 250 V variants: see their own datasheets) | IEC 60947-7-3; UL File No. E228872; TÜV Rheinland cert. R 50678940 0001 (EN 60947-7-3:2009) | 24 V branches needing visible fault indication |
| DSKK4-HE / -LD | Push-in, double-level | 0.2–4 mm² | 10 A / 6.3 A | 500 V | 5×20 mm | — / 24 V / 60 V / 250 V | IEC 60947-7-3 | Dense wiring, dual-circuit per terminal |
| DS6-HE | Push-in | 0.5–6 mm² | 20 A | 800 V (IEC) | 6.3×32 mm | — | IEC 60947-7-3 | Higher-Isc branches, medium power |
| DS6-FC | Push-in | 0.5–6 mm² | 30 A | 58 V DC | Medium blade (Type C) | — | ISO 8820-3 (fuse); IEC 60947-7-3 (terminal) | Vehicle / rolling-stock DC distribution |
| DS2.5-TG / DS4-TG / DS6-TG + DS-FU5 / DS-FU-LD24 | Push-in, plug-in carrier | 0.2–6 mm² | 6.3 A | 250 V | 5×20 mm | — / 24 V | IEC 60947-7-3 | Hot-swap of fuse carrier without disturbing wiring |
| DC4-HE / -HE-LD | Screw (torque 0.5–0.6 Nm per datasheet) | 0.2–4 mm² | 10 A / 6.3 A | 500 V | 5×20 mm | — / 24 V / 60 V / 250 V | IEC 60947-7-3; UL 1059 | Screw-preferred cabinets |
| DC4-TG + DS-FU5 / DS-FU-LD24 | Screw, plug-in carrier | 0.2–4 mm² | 6.3 A | 250 V | 5×20 mm | — / 24 V | IEC 60947-7-3 | Screw cabinet with hot-swap carrier |
| PC4-HE | Screw | 0.2–4 mm² | 10 A | 500 V | 5×20 mm | — | IEC 60947-7-3 | General-purpose screw variant |
| PC10-DR | Screw fasten | up to 10 mm² | 30 A | 500 V | 5×20 mm | — | IEC 60947-7-3 | Larger conductor, screw-fasten retention |
| STB4-HE / -LD | Spring cage / push-in | 0.2–4 mm² | 10 A / 6.3 A | 500 V | 5×20 mm | — / 24 V / 60 V / 250 V | IEC 60947-7-3 | Vibration-exposed installations |

Rated current and rated voltage are IEC 60947-7-3 values unless marked (UL). The DS4-HE-LD24 row is taken from its [[product page](https://www.degson.com.cn/content/details_552_4313894.html)](https://www.degson.com.cn/content/details_552_4313894.html) and customer drawing DS4-HE-LD24-01P-1Y-00A(H); the other rows are series-level reference values to be confirmed against the datasheet for the exact order code. For LED variants, the LED class sets the terminal's rated voltage: DS4-HE-LD24 is rated 24 V, not the 500 V of the non-indicating DS4-HE body. DS4-HE-LD24 is listed in [[UL Product iQ](https://productiq.ulprospector.com/)](https://productiq.ulprospector.com/) under File No. E228872 (report date 2023-10-23, revised 2024-04-19): 24 V, 6.3 A, use groups B and C, copper conductors 24–10 AWG solid or stranded. The UL model designation covers the DS4-HE-LD24 order-code family, including DS4-HE-LD24-01P-1Y-00A(H). The DEGSON customer drawing leaves its UL fields blank, so cite the Product iQ record rather than the drawing for UL values. TÜV Rheinland certificate R 50678940 0001 (report CN25QV0E 001, issued 2025-06-09, tested to EN 60947-7-3:2009) covers the single-pole DS4-HE-LD24, DS4-HE-LD60 and DS4-HE-LD250. It lists a rated insulation voltage Ui of 24 V, 60 V and 250 V respectively, a rated impulse withstand voltage Uimp of 4.0 kV, a conventional free-air thermal current Ith of 6.3 A and pollution degree 3. The rated cross-section is 4.0 mm² stranded or solid and 6.0 mm² solid, and the rated connecting capacity is 0.2–4.0 mm² stranded or 0.2–6.0 mm² solid.

**Scenario worked example:** a PLC input branch at 24 V DC with 2 A nominal current, prospective Isc around 1 kA, inside a 45 °C cabinet with LED fault indication required → **DS4-HE-LD24, order no. 11040000162** (push-in, 6.2 mm wide, NS 35 rail; 6.3 A / 24 V per IEC 60947-7-3 at overvoltage category III, pollution degree 3; 6.3 A / 24 V UL, use groups B and C, UL File No. E228872; Uimp 4.0 kV per TÜV Rheinland certificate R 50678940 0001; 0.2–6 mm² rigid or 0.2–4 mm² flexible; 11–13 mm strip length; −40 °C to +105 °C operating per derating curve; temperature rise ≤ 45 K in DEGSON's test). Push-in clamping has no tightening torque to specify. Because the terminal is rated 24 V, the supply's maximum continuous voltage, including its upper tolerance, must not exceed 24 V; a branch that can run above 24 V needs the 60 V variant. Pair it with a 5×20 mm fast-acting cartridge, e.g. F 3.15 A / 250 V, **H breaking class** (1 500 A ≥ 1 kA prospective Isc; an L-class cartridge at 35 A would not be sufficient). With 20 % thermal derating at 45 °C, the cartridge carries about 3.15 A × 0.8 ≈ 2.5 A, which covers the 2 A load; the 6.3 A terminal rating bounds the cartridge from above. The DS4-HE-LD24 datasheet does not publish derating-curve values; request the curve from DEGSON if the cabinet runs above the tested ambient.

## 5. CTA

Download the DS, DC, STB and PC fuse terminal block datasheets at [[degson.com](https://www.degson.com/)](https://www.degson.com) to confirm rated current, rated voltage, LED classes, torque values and the applicable UL File No. / TÜV Rheinland certificate number for the exact part number before releasing your BOM. Where a controlled sample is needed for an incoming inspection, request it from the DEGSON technical support channel on the product page.

## FAQ

**Q1. How is the LED voltage class selected for an indicating fuse terminal block?** Match the LED class to the circuit's maximum continuous operating voltage, not to the fuse rating or the terminal body rating. The LED sits in parallel with the fuse and sees the full circuit voltage only after the fuse opens. A 250 V LED on a 24 V DC branch may not illuminate reliably; a low-voltage LED on a mains branch may be damaged. DEGSON LED variants are offered in 24 V, 60 V and 250 V classes.

**Q2. The prospective short-circuit current at my branch could reach 3 kA. Is a 5×20 mm fuse terminal still acceptable?** Only if the 5×20 mm cartridge is H breaking class (≤ 1 500 A @ 250 V per IEC 60127-2) **and** the prospective Isc at the installation point has been reduced below that figure by an upstream current-limiting device. If 3 kA is the uncoordinated value, move to a 6.3×32 mm terminal (e.g. DS6-HE, 20 A / 800 V per IEC 60947-7-3) with a cartridge of matching breaking capacity, or add an upstream HRC fuse per IEC 60269 to limit let-through.

## References

1. [[IEC 60947-7-3, Terminal blocks for fuses](https://webstore.iec.ch/publication/4132)](https://webstore.iec.ch/publication/4132) — rated current and voltage, type tests for DIN-rail fuse terminal blocks.
2. [[IEC 60127-2, Miniature fuses – cartridge fuse-links for 5×20 mm and 6.3×32 mm](https://webstore.iec.ch/publication/809)](https://webstore.iec.ch/publication/809) — breaking classes L / E / H, test conditions.
3. [[IEC 60364-4-43, Low-voltage electrical installations – Protection against overcurrent](https://webstore.iec.ch/publication/26181)](https://webstore.iec.ch/publication/26181) — cable short-circuit withstand I²t = k²·S².
4. UL 1059, Standard for Terminal Blocks and UL 248-14, Supplemental Fuses — via [[UL Product iQ](https://productiq.ulprospector.com/)](https://productiq.ulprospector.com/).
5. [[ISO 8820-3, Road vehicles – Fuse-links – Blade-type fuse-links](https://www.iso.org/standard/70353.html)](https://www.iso.org/standard/70353.html) — Type C (medium blade) format.