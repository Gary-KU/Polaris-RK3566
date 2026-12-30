# Polaris RK3566 · R11 design review

[Project](Taishan_LiDAR_RK3566_R11.epro2) · [BOM](RK3566_R11_BOM.xlsx) · [Gerber files](RK3566_R11_Gerber.zip)

**Status** — CAD checks passed. The voltage drops and heating figures below are calculations. No hardware measurements have been recorded.

## Power path

**Battery input.** R11 removes U6. CN5, U10, U7 and U8 now share the VCC15V net, which follows the 4S battery up to 16.8 V. The board has no power switch. The [TVS1800](https://www.ti.com/product/TVS1800) suppresses transients. It does not provide continuous current limiting, battery reverse-polarity protection or sustained regenerative energy absorption.

**Host supply.** U11 replaces D1 with a [TI LM73100RPWR](https://www.ti.com/lit/ds/symlink/lm7310.pdf), LCSC C3210761. Pin 5 takes the 5.1 V rail. Pin 6 feeds H1 pins 1 and 3. Pins 8 and 9 go to ground, and pins 3, 4 and 10 are unconnected. R30, R31 and R32 form a 390 kΩ / 39 kΩ / 110 kΩ divider. Typical turn-on and overvoltage thresholds are about 4.34 V and 5.88 V. C32 sets the output slew rate with 1 nF. C33 is a 100 nF input bypass and C34 provides 10 µF at the output. At 2 A, a typical 28.3 mΩ switch resistance gives about 57 mV drop and 0.11 W dissipation before traces, contacts and temperature effects.

**Buck converter.** U7 remains a SY8205FCC. The exposed pad includes four 0.3048 mm thermal vias. Confirm the via fill, cap and stencil process with the assembler to prevent solder wicking. The design uses four copper layers with 1 oz copper on each outer layer. Check the [fabrication options](https://jlcpcb.com/capabilities/pcb-capabilities) before ordering.

## USB and IMU

- **U5** uses the active-high [DIO7002AST5](https://www.dioo.com/admin/api/upload/img/1704867909787.pdf), C403840. R6 is 4.7 kΩ, giving a typical limit of 1.45 A. Rev. 1.7 does not specify a 2 oz minimum. At 1 A the switch and main 24 mil traces on 1 oz copper contribute about 0.11 V of drop, excluding the upstream rail, vias, return path and connectors. Confirm continuous current and voltage at the load.
- **C18 and C27** are Murata GRM21BR61A476ME15K, C2292827, 47 µF, 10 V, 0805. The [SimSurfing curve](https://ds.murata.co.jp/simsurfing/mlcc.html) gives about 14.8 µF per capacitor at 5.1 V DC, 25 °C and 0.5 V RMS test amplitude. One is on the input and one is on the output.
- **R21–R28** are [UNI-ROYAL C17841](https://datasheet.lcsc.com/datasheet/pdf/0a975aaa49b7c97f38a963127be4a823.pdf?productCode=C17841#page=5), 82 Ω, 1%, 0805, 125 mW. Four parallel branches of two series resistors give 41 Ω. At 5.1 V, full duty draws about 124 mA and dissipates 0.634 W total, or 79 mW per resistor. At 50% duty the average is 0.317 W. Derate above 70 °C according to the manufacturer.
- **Assembly variants.** Omit R5, C6, C7, C8, CN2, U4 and SPK1 for the no-audio build. Keep C26, the buck bootstrap capacitor, even though it shares a part number with C7. R4 remains 120 Ω and is included in both totals. Install it only when this board terminates the CAN bus.

## CAD verification

JLCEDA Pro 4.1.78 synchronized the PCB with the schematic and rebuilt the copper pours on layers 1, 2, 15 and 16. Both the initial run and a separate import of the exported project returned zero ERC and DRC findings.

| Check | Result |
| --- | --- |
| Schematic to PCB mapping | 96 references, 333 physical pads, 306 unique pins, 55 named nets. All pin assignments matched. |
| Routing | 466 trace segments and 155 vias. Both ends of the U11 power lands feed parallel paths on the outer layers. |
| Mechanical comparison to R10 | Board outline, stackup, H1, S1–S4 and K1–K4 unchanged. Outline drawing commands and non-plated drill coordinates matched. |
| Signal traces | Unchanged after normalizing segment direction and rounding coordinates to 0.0001 mil. |
| BOM | All 88 populated references matched the native export. The no-audio option removes seven placements. |

## First power-up checklist

1. Inspect solder joints, polarity and resistance to ground with power disconnected. Leave the host, USB-C and battery disconnected. Ramp a current-limited bench supply through the operating range up to 16.8 V. Record the U7 input, 5.1 V ripple and U11 output rise. Keep U5 input within its recommended 5.5 V ceiling.
2. Test H1 with an electronic load before installing the host. Capture the minimum header voltage during simultaneous CPU, fan and USB load changes. Compare it with the actual host board requirements. Measure U11, U7, L1 and U5 temperatures. Check reverse current, USB hot plugging and overload recovery.
3. Calibrate the IMU against an independent thermometer. [ST table 6](https://www.st.com/resource/en/datasheet/lsm6dsv16x.pdf#page=15) specifies temperature offset up to ±15 °C. Start supervised heating at 25% duty. Check shutdown on lost control and the ability to hold 40 °C at full fan speed. There is no independent hardware overtemperature cutoff.
4. Test 1 ms attitude updates with CAN FD at 1 Mbit/s arbitration and 5 Mbit/s data while USB and the fan operate. Record worst-case latency, dropped frames and temperature rise.

Portable project SHA-256 `587fce3044d34c5002f12c7e81fe14b4bf2cbbe0f492cad1ca52736128c4dffd`
