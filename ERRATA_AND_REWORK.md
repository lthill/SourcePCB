# PN203-A1 Errata and Rework

**Board**: Source Turbo control PCB, PN 203, Rev A1 (`SRC_PCB_PN203-A1`, commit `e02e46c`)
**Build**: 100 boards assembled with IC2 populated
**Status**: in rework - no respin planned; fixes are cuts, jumpers, part swaps and the IC2 interposer
**Sources**: netlist extracted from `SRC_PCB_PN203-A1.kicad_pcb`, Rev Q netlist for comparison,
`Datasheets/XGZP6858A-Pressure-Sensor-V2.8.pdf`, firmware review of `SRC_FW_PN203`
(`docs/03_HARDWARE_PN203.md` H-00 to H-10).  Not yet confirmed on a powered board unless stated.

---

## Rework summary

| ID | Item | Severity | Rework | Status |
|---|---|---|---|---|
| E-01 | IC2 pressure sensor pin-out does not match the XGZP6858A | **Critical** | IC2 interposer **PN205 Rev A1**; bring-up: MP3H6115AC6T1 direct on IC2 | **Decided** - PN205 designed; land pattern measurement pending |
| E-02 | Thermistor channel clips at ~104 C (R14 = 1.8k) | **High** | R14 -> 820 ohm 1 % 1206, **or** keep 1.8k with a Semitec 100k NTC (bring-up sensor) | **Under review** - bring-up uses 100k on 1.8k |
| E-03 | Pressure output (V_OUT) has no pull-down; an open sensor floats into the valid range | **High** | Add 1 Mohm V_OUT to GND | Recommended |
| E-04 | K4 relay contacts have no net; SSR K5 carries the heater alone | Low | None - K4 is intentionally a "ticker" (running indicator) | **Closed - intentional**; verify K5 temperature |
| E-05 | Thermistor divider fed from 5 V against a 3.3 V ADC reference (not ratiometric) | Medium | Optional: feed X5 pin 2 from +3V3 | Open |
| E-06 | U1 part number: BOM says ATmega328**PB**-AU, firmware 2.1.3 targets the 328**P** | Medium | None - read the signature on a built board | Open |
| E-07 | Pump channels land on swapped connectors vs Rev Q | Low | None - harness or firmware pin swap | Check |
| E-08 | No base pull-downs on Q1, Q2, Q4, Q5 | Low | None (next revision) | Note |
| E-09 | Unused MCU pins float (TP3, TP11, JP3, RXD) | Low | None - parked in firmware | Note |
| E-10 | 12 MHz at 3.3 V vs available BOD levels | Low | Fuse setting | Note |
| E-11 | Sensor accuracy / media compatibility | Low | Per-unit trim; validation | Open |

### Configuration control: PCBA 203-A1 Mod 1

The bare PCB (PN203 Rev A1) does not change.  The **reworked assembly** is a new configuration,
**203-A1 Mod 1**, because it is not interchangeable with an un-reworked board: its firmware
requirement differs, and the wrong firmware is unsafe (E-02).  All rework is defined here, in the
PN203 project.  PN205 is a component that this rework installs: its project holds only the
interposer, not the main-board resistor changes.

| Mod 1 content | Ref | Change | Item |
|---|---|---|---|
| E-01 | IC2 | Remove the sensor; fit the interposer with the sensor on it | **PN205 Rev A1** (sensor assembled on it) |
| E-02 | R14 / X5 sensor | 1.8k -> **820 ohm 1 % 1206** with the legacy 10k sensor, **or** R14 stays 1.8k with a Semitec 104NT-4 / 104GT-2 100k sensor - **pending bring-up** (see E-02, "Bring-up thermistor") | resistor or sensor |
| E-03 | V_OUT | Add **1 Mohm 0603** V_OUT to GND (stacked on C15) | resistor |
| E-04 | K4 | **None** - K4 stays a "ticker", contacts unconnected by design | - |
| E-05 | X5 | 3V3 feed: **not in Mod 1** unless decided (it changes firmware constants) | - |

* **Firmware:** must match the thermistor configuration.  R14 = 820 with the legacy 10k sensor needs `SRC_FW_PN203` **2.1.1 or later**.  R14 = 1.8k with the 100k sensor needs a build for that sensor (E-02, "Bring-up thermistor").  Un-reworked boards must not ship.
* **Marking:** "MOD 1" on the board label, plus a paint dot on R14.
* **Records:** list the unit serial numbers reworked to Mod 1.  Release Mod 1 through an ECO that references this file.
* Do not call the reworked board "A2".  A2 is reserved for the respin (see Next revision).

**Firmware compatibility**: the thermistor divider value is compiled into the firmware
(`BoardConfig.h`, `THERM_LOWER_OHMS`).  A board with R14 = 820 ohm must only run firmware built
for 820 ohm (`SRC_FW_PN203` 2.1.1 and later).  See E-02 for why this is a safety issue.

---

## E-01: IC2 pressure sensor pin-out

**Severity**: Critical - the pressure channel does not work as built
**Affected**: IC2, nets +3V3 / GND / V_OUT

**Problem**:
IC2 uses the NXP MPXH6115AC6U footprint and pin assignment (the sensor maker had no footprint):

| IC2 pad | Net on PN203 | MPXH6115A | XGZP6858A (V2.8, p.3) |
|---|---|---|---|
| 1 | no connect | N/C | **OUT** |
| 2 | +3V3 | VS | N/C |
| 3 | GND | GND | **VDD** |
| 4 | V_OUT | VOUT | N/C |
| 5, 6, 8 | no connect | N/C | N/C |
| 7 | no connect | N/C | **GND** |

With the XGZP6858A fitted, its VDD pin is on GND, its GND pin is open and its output pin is open.
The sensor is unpowered and ADC1 (V_OUT) floats - see E-03 for why the firmware cannot reliably
detect that.

**Rework options**:
1. **IC2 interposer PN205 Rev A1** (selected) - `SRC_PCB/SRC_PCB_PN205-A1` (castellated, carries the
   XGZP6858A / HBP1311A / GZP6858A onto the MPXH land pattern, no main-board cuts).  It is drawn
   in PN203 board coordinates and `scripts/verify_against_PN203.py` checks it against this board.
   Follow the "Check before ordering" list in its ReadMe (land pattern, pin-1 direction,
   JLCPCB castellation rules and panelisation, added height).
2. **Pin-compatible sensor** on the existing land pattern (MPXH6115AC6U or equivalent).  Note the
   MPXH6115A is a 5 V, 15-115 kPa part: it needs a supply change and its own firmware model
   (`PressureSensorModel`), and it is no longer ratiometric to the 3.3 V ADC reference.
   Its 3 V sibling, the **MP3H6115AC6T1**, has neither problem - see "Bring-up sensor" below.
3. Rotate a desoldered sensor 90 / 180 deg on an interposer if a different pin-out part is chosen.

### Bring-up sensor: NXP MP3H6115AC6T1 (use this for bring-up)

**Use the NXP MP3H6115AC6T1 for board bring-up.**  It is the 3 V member of the MPXH6115A family,
and it fits the IC2 pads as drawn: no interposer, no cuts.  Remove the XGZP6858A and solder the MP3H
straight onto IC2.

| | MP3H6115AC6T1 (NXP datasheet MP3H6115A Rev 6.1) | PN203 IC2 | |
|---|---|---|---|
| Pin 1 | DNC (chamfered corner) | no net | OK |
| Pin 2 | VS | +3V3 | OK |
| Pin 3 | GND | GND | OK |
| Pin 4 | VOUT | /V_OUT | OK |
| Pins 5-8 | DNC (internal - not to circuitry or ground) | no net | OK |
| Package | SSOP-8, axial (top) port, case 98ARH99089A (old 1317A) - same case as MPXH6115AC6U | `User:MPXH6115AC6U` land: 0.69 mm pads, 1.27 mm pitch | OK - land pattern drawn for this package |
| Supply | 3.0 V +/- 0.3 V | +3V3 (AP2120N-3.3) | OK, near the top of the range (see below) |
| Range | 15-115 kPa absolute | | covers sea-level ambient (cures E-11 saturation) |

**Transfer function** (ratiometric to VS, which is also the ADC reference):
`Vout / VS = 0.009 x P[kPa] - 0.095`, so Vout/VS = 0.040 at 15 kPa and 0.940 at 115 kPa.
Firmware model `{15, 115, 0.040, 0.940}` (`PressureSensorModel`, `Machine.cpp`).  This model does
**not** match the XGZP6858A00100KPAL033 `{0, 100, 0.2/3.3, 2.7/3.3}`, so the firmware has to be built for the sensor that is
fitted.  A wrong model reads the wrong pressure but stays inside the valid count window, so the firmware
will not flag it as a fault.

| Point | XGZP6858A 0-100 kPa | MP3H6115A |
|---|---|---|
| Resolution | 0.129 kPa/count | 0.109 kPa/count |
| 185 Torr (24.7 kPa) | 254 counts | 130 counts |
| 631 Torr (84.1 kPa) | 715 counts | 678 counts |
| TP8 vented at ~5 000 ft (84 kPa), VS 3.3 V | 2.30 V | 2.18 V |

**Bring-up checks for the MP3H:**
* Supply: AP2120N-3.3 tolerance puts VS up to ~3.37 V, a little above the 3.3 V where NXP's
  accuracy is specified.  It is far from damage, but measure the rail and expect the trim to absorb the small error.
* Output loading: PN203 puts C15 (470 pF) directly on VOUT, then R19 6.8k / C14 100 nF.  NXP's
  application circuit uses a 51k / 47 pF output filter.  Scope V_OUT at bring-up for ringing or
  oscillation into the 470 pF.  If it misbehaves, remove C15.
* Decoupling: NXP recommends a capacitor on VS.  C3 (1 uF, +3V3-GND) is about 5 mm away.
* E-03 (1 Mohm V_OUT pull-down) still applies: it detects a dead or missing sensor for any part.
* Accuracy: confirm the MP3H error band from the datasheet before relying on it for the 174-195
  Torr window.  The per-unit trim (`cal g o`) applies as for the XGZP.

PN205 (interposer) is still the plan for the XGZP6858A in production.  The MP3H removes it from the
bring-up path only.

**Verify after rework**: sensor VDD = 3.3 V, GND = 0 V; TP8 about 2.3 V vented at ~5 000 ft
(0.2 V + 2.5 V x P/100 kPa).  Firmware run-start line `# AMBIENT:` should read within ~20 Torr
of the local barometer before trim.

---

## E-02: Thermistor channel clips at ~104 C

**Severity**: High - limits the process and moves the over-temperature latch
**Affected**: R14 (1206), thermistor input X5 -> ADC6

**Circuit (PN203)**:
```
+5V --- NTC (X5) ---+--- R14 --- GND
                    +--- R13 1k ---+--- ADC6
                                   C11 100n
```
Rev Q had R13 in series with the NTC above the tap; on PN203 R13 is only the RC series resistor.

**Problem**:
With R14 = 1.8k the tap reaches the 3.3 V ADC reference when the NTC falls below ~930 ohm, i.e.
about **104 C** at the post (installed-system Steinhart-Hart fit).  Legacy runs reach 107-117 C and
the legacy latch is 118 C, so the firmware has to pull its latch down to ~104 C and the post runs
cooler late in the run.  Above ~104 C the tap also exceeds VCC; R13 limits the clamp current to
< 1.2 mA even with a shorted sensor.

**Rework (decided)**: R14 1.8k -> **820 ohm 1 %, 1206**.

| R14 | 25 C | 104 C | 118 C | Top of range (1009 counts) |
|---|---|---|---|---|
| 1.8k (as built) | 226 counts | 1008 | clipped | 104 C |
| 820 (rework) | 112 counts | 711 | 870 | 131 C |

**Firmware must match the fitted resistor.**  The two mismatches are not symmetric:

| Board R14 | Firmware built for | Effect |
|---|---|---|
| 1.8k | 820 | reads ~25 C hot -> heater held off early (safe, poor process) |
| **820** | **1.8k** | **reads cold: true 118 C shows 91 C, true 130 C shows 103 C -> latch trips ~131 C (UNSAFE)** |

`SRC_FW_PN203` 2.0.0 and 2.1.0 are built for 1.8k and must not be loaded on a reworked board
(2.1.1 and later, now on `main`, are built for 820 ohm).
Mark reworked boards (e.g. dot on R14 / "R14=820" on the label) so the two are never confused.

**Verify after rework**: X5 pin 1 (R13/R14 junction) about 0.36 V at 25 C; firmware `postRawC`
within 2 C of room; ice and boiling-water check per `SRC_FW_PN203/docs/08`.

**Self-heating with R14 = 820 (finding, 2026-11-28)**: from 5 V into 820 ohm, an NTC near 800 ohm
(the legacy 10k at ~110 C) dissipates about **7.6 mW**.  Rev Q's network (NTC + 1k + 1.8k) put only
~1.5 mW into it.  The legacy Steinhart-Hart fit was made at the lower power, so a reworked board reads
**hot** by (7.6 - 1.5) mW / dissipation factor.  That is several C for a bead in air, ~1 C if the
sensor is well potted in the post.  The error is in the safe direction (heater runs cooler), but it
varies with airflow and vapour.  It is one reason to prefer the bring-up thermistor below, which does
not need the R14 change at all.

### Bring-up thermistor: Semitec 100 kOhm NTC on the as-built R14 = 1.8k

**Use a Semitec 104NT-4-R025H42G (100 kOhm +/-3 %, B25/85 = 4267 K +/-2 %, glass bead, -50 to 300 C)
or the 104GT-2 (same curve, 1.35 x 2.0 mm head, fibreglass leads) for bring-up**, on the board as
built: **R14 stays 1.8k, 5 V feed, no rework of the thermistor channel.**

| Divider (5 V feed) | Top of range, 5.00 / 5.25 V | Counts/C at 110 / 118 / 125 C | 0 C / 25 C | Power in NTC at 110 C |
|---|---|---|---|---|
| **100k B4267, R14 1.8k (as built)** | **168 / 162 C** | **9.5 / 9.9 / 10.0** | 7.5 / 27 counts | 2.9 mW |
| Legacy 10k, R14 820 (E-02 rework) | 131 / 126 C | 11.4 / 11.3 / 10.9 | 52 / 112 counts | 7.6 mW |

Reads past 125 C with margin at about the same process-window resolution, and at under half the power.
Values are from the B-value model; fit the firmware from Semitec's R-T table.

**Mounting** - the post's thermistor hole is **2.35 mm**; stock 3D-printer cartridges are 3.0 x 15 mm
and do not fit.  Two ways:

1. **Bare bead, pasted into the hole (bring-up).**  104NT-4 (1.25 mm bead) or 104GT-2 (1.35 x 2.0 mm
   head; sold for 3D printers with 1 m fibreglass leads).  Fill the hole with high-temperature
   thermal paste or ceramic cement, insert the bead to the bottom, sleeve the leads (fibreglass or
   PTFE) and strain-relieve them so the bead cannot be pulled out.  Solder and bend no closer than
   5 mm to the bead (Semitec).  Coupling to the post keeps self-heating well below the free-air
   figure (datasheet 0.8 mW/C in still air: 2.9 mW -> 3.6 C free, well under 1 C pasted).
2. **Own 2.1 mm stainless cartridge (production candidate).**  14 gauge stainless hypodermic tube
   (~2.11 mm OD, ~1.6 mm ID, ~15 mm long, one end closed), bead potted inside with high-temperature
   ceramic cement (as E3D cartridges are built), fibreglass / PTFE-sleeved leads.  Leaves ~0.24 mm
   diametral clearance in the 2.35 mm hole for paste; slides out for replacement.  Build in-house
   for bring-up, or order from a probe maker to a drawing for production.

**Firmware for the 100k sensor** (new build; values change, code does not):
* `THERM_LOWER_OHMS` = 1800, `THERM_SUPPLY_V` = 5.0, new Steinhart-Hart constants fitted from the
  Semitec 104NT-4 R-T table, then checked on the machine (room, boiling water, a hot point).
* **Cold end:** 0 C is only ~7.5 counts, below the current open-sensor threshold
  (`THERM_ADC_OPEN` = 8).  Lower it to ~3 counts (an open sensor reads 0 - R14 pulls the tap to
  GND).  Do not use an ice bath as a calibration anchor with this sensor (resolution ~0.8 C/count
  at room temperature, coarser at 0 C).
* `THERM_ADC_OVER_RANGE` stays 1010 (now ~168 C at 5.0 V).
* Re-derive the latch / release / ramp-ceiling limits for the new sensor and its mounting.  The
  legacy 118 / 116 / 107 C were tied to the old sensor's reading of the post.

**Sensor and firmware must match.**  Legacy-fit firmware (10k) on a 100k sensor reads ~68 C at a
true 110 C - **cold, unsafe**.  A 100k build on a 10k sensor reads hot (heater held off).  Mark the
sensor (part number on the lead label) and pair the firmware build with it.

**Effect on Mod 1:** if the 100k sensor is adopted for the fielded machines, the R14 -> 820 rework
(E-02) and its firmware (2.1.1-2.1.x, built for 820) are not needed.  Mod 1 then defines the sensor
and the matching firmware instead of R14.  **Decision pending bring-up results.**

---

## E-03: Pressure output has no pull-down

**Severity**: High - a dead or disconnected sensor can look like good vacuum
**Affected**: net V_OUT (IC2 OUT -> C15 470p -> R19 6.8k -> ADC1 with C14 100n)

**Problem**:
Nothing defines V_OUT when the sensor output is open or unpowered (as built, per E-01; or a
failed sensor).  The node then drifts on pin leakage and on charge kicked back from the ADC
sample-and-hold, which has just sampled the thermistor channel.  It can settle anywhere inside
the firmware's 31-930 count "valid" window.  A reading below 165 Torr skips the launch pull-down,
so the pumps never run while the heater does.

**Rework (recommended)**: 1 Mohm 0603 from V_OUT to GND, e.g. stacked on C15 (C15 sits between
V_OUT and GND).  The sensor output barely notices a 1 Mohm load; an open output then reads ~0
counts and the firmware faults (code 5).

**Firmware (independent of the rework)**: refuse a start whose pressure is not near the expected
ambient for the elevation setting, and enable the vacuum-fail monitor by default.

---

## E-04: K4 heater relay contacts not connected

**Severity**: Low - **intentional, no rework** (decided 2026-11-28)
**Affected**: K4 (HF32F/005-HS3), K5 (AQG22205), nets LINE1 / HTR1

**Decision**: K4 is kept only as an audible "ticker" that tells the user the machine is running.
Its contacts are deliberately unconnected and K5 alone switches and carries the heater.  No jumpers
in Mod 1.  The firmware keeps driving K4 (CH4 / PD3) for the click.  The text below is the
original finding, kept for the record.

**Problem**:
On Rev Q, K4's contacts (P$3 = HTR1, P$4 = LINE1) parallel the K5 SSR: the SSR makes and breaks,
the relay carries the current in between.  On PN203 K4 pads 3 and 4 have no net (schematic and
PCB).  LINE1 -> HTR1 goes through K5 only; K4's coil is still driven (CH4/PD3) and the relay only
clicks.  The board ReadMe says the output chain is unchanged from Rev Q, so this looks like a
schematic error rather than a design change.

**Consequence if left**: the AQG22205 (2 A rated) conducts the heater (~1 A) for the whole on-time
and dissipates accordingly.  Delivered heat is unchanged: in both topologies the element is live
whenever the SSR is on.

**Verify on the first powered runs**: K5 now carries the heater for the whole on-time.  Measure the
AQG22205 case temperature over a full run at the highest expected ambient, and check the load current against
its derating curve.

**Rework (not used - only if a bypass is ever wanted)**: two insulated wires rated for line voltage from K4 contacts to
the HTR1 and LINE1 nets - **TP6 (HTR1)** and **TP7 (L1 / LINE1)** are the convenient landing points.
Confirm which K4 pad is common vs normally-open from the HF32F datasheet and with an ohmmeter on
an unpowered board before wiring; keep creepage to the low-voltage side.

---

## E-05: Thermistor divider is not ratiometric

**Severity**: Medium - adds rail tolerance to the safety-relevant temperature
**Affected**: X5 pin 2 (+5V), ADC reference (AVCC = +3V3)

**Problem**:
The divider is fed from +5 V (external PSU) and read against 3.3 V.  Rail error goes straight into
temperature.  With R14 = 820, a true 110 C post reads 106.6 C at 4.75 V and 113.4 C at 5.25 V;
a 3.2-3.4 V reference moves it 108-112 C.  The latch (118 C) inherits this error.

**Optional rework**: feed X5 pin 2 from +3V3 instead of +5V (cut + jumper).  The channel becomes
ratiometric and cannot exceed the ADC reference.  With a 3V3 feed R14 = 1.8k is a good value again:

| 3V3-fed R14 | 25 C | 118 C | counts/C at 40 C | counts/C at 110 C |
|---|---|---|---|---|
| 820 | 74 | 574 | 3.1 | 7.5 |
| 1.8k | 149 | 754 | 5.4 | 6.4 |

Any change here needs the matching firmware constants (`THERM_SUPPLY_V`, `THERM_LOWER_OHMS`).

---

## E-06: U1 part number - 328P or 328PB?

**Severity**: Medium until resolved - decides the programming part id and fuse values
**Affected**: U1, ISP programming, fuses

**Conflict**:
- PN203 BOM (`Production/SRC_PCB_PN203-A1_BOM.csv`) and the schematic value: **ATMEGA328PB-AU**.
- Rev Q BOM: ATmega328P.
- `SRC_FW_PN203` 2.1.3 concluded U1 is a **328P** (pins 3 and 6 are tied to GND / +3V3, which are
  power pins on the P) and programs with `-p m328p` (signature 1E 95 0F).

**Resolve on a built board**: `pio run -t isp_check` (reads the signature).
1E 95 0F = 328P: firmware is right; correct the BOM and schematic value.
1E 95 16 = 328PB: avrdude refuses `-p m328p` (fails safe, nothing is written); switch the
firmware back to `-p m328pb` and check the PB fuse values (efuse differs on the PB).

**If it is a 328PB**: pins 3 and 6 are **PE0 / PE1**, tied to GND and +3V3.  They must stay
inputs: firmware must never write DDRE.  Building with the 328P core is fine (no PB-only
peripherals are used).  Only VCC pin 4 and GND pins 5 / 21 are power on the PB.

**Either part**: fresh chips ship with CKDIV8 programmed and the internal RC oscillator selected.
Program the fuses for the 12 MHz CSTNE resonator, CKDIV8 off, no bootloader, BOD 2.7 V
(firmware 2.1.3: `pio run -t isp_fuses`).

## E-07: Pump channels swapped vs Rev Q

**Severity**: Low
CH2 (PD5) -> K2 -> MTR2 lands on **X3**; CH1 (PD6) -> K1 -> MTR1 lands on **X2** (Rev Q: X2 / X3).
If harnesses keep the pumps on the same connectors, the other pump now starts first.  Check the
series pump pair's start order; swap `PIN_PUMP1/2` in firmware if needed.

## E-08: No base pull-downs on the relay / SSR drivers

**Severity**: Low
Q1, Q2, Q4, Q5 (MMBT4401) are driven through 680 ohm only.  During reset and ISP programming the
MCU pins are tri-stated and the bases float.  Leakage is tiny, so false turn-on is unlikely, but
a 10k base-emitter resistor is cheap insurance for the next revision.

## E-09: Floating MCU pins

**Severity**: Low
With U2 (RN4020) not fitted: D2, A2-A4 float; A5 has R7 to GND; RXD (TP10) has no pull-up.
Also floating: PD7 (TP3 - tied to VCC on Rev Q, free now), PB2 (TP11), ADC0 / ADC7 (JP3, not
fitted), and the ISP pins when no programmer is attached.  Firmware should enable pull-ups on
all of them (2.1.3 parks all of these).

## E-10: 12 MHz at 3.3 V

**Severity**: Low
The 328P/PB safe operating area allows ~13.3 MHz at 3.3 V and 10 MHz at 2.7 V, so 12 MHz is in
spec down to ~3.06 V.  The nearest BOD level is 2.7 V, leaving a 2.7-3.06 V window where the part
is overclocked.  Acceptable with a regulated 3V3 rail; note it if the LDO input sags under pump or
relay inrush.

## E-11: Sensor accuracy and media

**Severity**: Low (process), Open (validation)
- XGZP6858A total error +/-2.5 % FS = +/-2.5 kPa = +/-19 Torr; the pump band is 174-195 Torr.
  Per-unit gain/offset trim is required (stored in EEPROM by the firmware, `cal g o`).
- 0-100 kPa absolute saturates near sea-level ambient (101.3 kPa).  Irrelevant to control
  (operating point ~25 kPa), but the vented reading tops out below sea level.
- Datasheet media: non-corrosive gas / air, no condensation.  Use with ethanol vapour is not
  validated (board ReadMe TODO).

---

## Next revision

- Sensor footprint and symbol from the actual part's datasheet (E-01).
- Ratiometric thermistor divider from +3V3, value chosen for the full process range (E-02, E-05).
- Pull-down on the pressure output (E-03).
- K4 as running indicator (E-04): keep the relay as a "ticker", or replace it with a cheaper buzzer or
  sounder (see `Design_Docs/buzzer_selection_and_circuit.md`).  Remove its unused contact pads to free
  line-voltage creepage.
- Base pull-downs on the drivers (E-08).
- Settle U1 part number in schematic and BOM; if the PB is kept, do not tie PE0/PE1 to power (E-06).
