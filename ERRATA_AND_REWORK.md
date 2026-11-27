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
| E-01 | IC2 pressure sensor pin-out does not match the XGZP6858A | **Critical** | IC2 interposer, or a pin-compatible sensor | Open - part decision pending |
| E-02 | Thermistor channel clips at ~104 C (R14 = 1.8k) | **High** | R14 -> 820 ohm 1 % 1206 | **Decided** |
| E-03 | Pressure output (V_OUT) has no pull-down; an open sensor floats into the valid range | **High** | Add 1 Mohm V_OUT to GND | Recommended |
| E-04 | K4 relay contacts have no net; SSR K5 carries the heater alone | Medium | 2 insulated jumpers K4 contacts -> TP6 / TP7, if the bypass is wanted | Open - confirm intent |
| E-05 | Thermistor divider fed from 5 V against a 3.3 V ADC reference (not ratiometric) | Medium | Optional: feed X5 pin 2 from +3V3 | Open |
| E-06 | U1 part number: BOM says ATmega328**PB**-AU, firmware 2.1.3 targets the 328**P** | Medium | None - read the signature on a built board | Open |
| E-07 | Pump channels land on swapped connectors vs Rev Q | Low | None - harness or firmware pin swap | Check |
| E-08 | No base pull-downs on Q1, Q2, Q4, Q5 | Low | None (next revision) | Note |
| E-09 | Unused MCU pins float (TP3, TP11, JP3, RXD) | Low | None - parked in firmware | Note |
| E-10 | 12 MHz at 3.3 V vs available BOD levels | Low | Fuse setting | Note |
| E-11 | Sensor accuracy / media compatibility | Low | Per-unit trim; validation | Open |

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
1. **IC2 interposer** - `Adapter_Boards/PN203_IC2_interposer` (castellated, carries the
   XGZP6858A / HBP1311A / GZP6858A rotated onto the MPXH land pattern, no main-board cuts).
   Follow the "Check before ordering" list in its README (land pattern, pin-1 direction,
   castellation fab rules, added height).
2. **Pin-compatible sensor** on the existing land pattern (MPXH6115AC6U or equivalent).  Note the
   MPXH6115A is a 5 V, 15-115 kPa part: it needs a supply change and its own firmware model
   (`PressureSensorModel`), and it is no longer ratiometric to the 3.3 V ADC reference.
3. Rotate a desoldered sensor 90 / 180 deg on an interposer if a different pin-out part is chosen.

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

**Severity**: Medium - behaviour differs from Rev Q; confirm whether intended
**Affected**: K4 (HF32F/005-HS3), K5 (AQG22205), nets LINE1 / HTR1

**Problem**:
On Rev Q, K4's contacts (P$3 = HTR1, P$4 = LINE1) parallel the K5 SSR: the SSR makes and breaks,
the relay carries the current in between.  On PN203 K4 pads 3 and 4 have no net (schematic and
PCB).  LINE1 -> HTR1 goes through K5 only; K4's coil is still driven (CH4/PD3) and the relay only
clicks.  The board ReadMe says the output chain is unchanged from Rev Q, so this looks like a
schematic error rather than a design change.

**Consequence if left**: the AQG22205 (2 A rated) conducts the heater (~1 A) for the whole on-time
and dissipates accordingly.  Delivered heat is unchanged: in both topologies the element is live
whenever the SSR is on.

**Rework (if the bypass is wanted)**: two insulated wires rated for line voltage from K4 contacts to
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
- K4 contacts restored in parallel with K5, or K4 deleted (E-04).
- Base pull-downs on the drivers (E-08).
- Settle U1 part number in schematic and BOM; if the PB is kept, do not tie PE0/PE1 to power (E-06).
