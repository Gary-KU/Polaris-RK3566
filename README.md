# Polaris RK3566

A four-layer robotics expansion board for the Taishan Pi RK3566. Polaris routes one USB connection to a LiDAR adapter, puts CAN FD on a dedicated SPI bus, and adds a heater around the six-axis IMU.

**R11 · Prototype** — Schematic and PCB checks passed in JLCEDA Pro 4.1.78. Power, thermal performance and communications still need bench testing.

![R11 top and bottom views with the USB ports at the top and the fan opening in the center](docs/pcb-r11.png)

The bottom view looks at the back of the board. These drawings use the routed PCB and Gerber silkscreen. Large copper pours are hidden to make the traces easier to follow.

## Design files

| File | Use |
| --- | --- |
| [Portable project](hardware/Taishan_LiDAR_RK3566_R11.epro2) | Import the schematic and PCB into JLCEDA Pro. |
| [Local project](hardware/Taishan_LiDAR_RK3566_R11.eprj2) | Open a working copy directly in the desktop editor. |
| [Bill of materials](hardware/RK3566_R11_BOM.xlsx) | Full BOM, individual reference designators and an assembly option without audio. |
| [Gerber and drill files](hardware/RK3566_R11_Gerber.zip) | Four copper layers, mask, paste, silkscreen, board outline and drills. |
| [R11 design review](hardware/R11-review.md) | Component choices, source documents, verification results and first power-up checklist. |

The original CAD files retain their Chinese annotations. The documentation and BOM are in English.

## Connections

| Port | Function |
| --- | --- |
| CN5 · XT30 | 4S battery, 16.8 V maximum. **The board powers up as soon as the battery is connected.** |
| H1 · 2 × 20 | Taishan Pi header. An LM73100 protects the host supply against reverse current. |
| USB1 IN | Connect to the host. D+ and D− pass through to USB2. VBUS is disconnected. |
| USB2 OUT | Connect to the LiDAR USB adapter. A DIO7002A supplies 5 V locally. The two connectors share a single USB data channel. |
| U2 · CAN FD | Pin 1 is CANL and pin 2 is CANH. The TCAN4550 uses SPI3 and a 40 MHz crystal. Fit R4 only at a bus end that requires termination. |
| U3 · IMU | The LSM6DSV16X uses I²C2. INT1 goes to H1 pin 25. PWM9 on H1 pin 36 controls the heater. |

## Layout details

![Close-ups of U11, U7 and the underside IMU heater](docs/pcb-details.png)

From left to right, U11 feeds the host header, U7 converts battery voltage to 5.1 V, and R21–R28 heat U3 on the underside. The 40 °C target requires a host control loop and temperature calibration.

## Building R11

Use the **Full BOM** for 54 part numbers and 88 placements. The **No Audio** assembly uses the same PCB with 49 part numbers and 81 placements. Both totals include the optional CAN termination resistor.

Start with a current-limited bench supply. Check the 5.1 V rail and header voltage before connecting the host. The USB switch has a typical current limit of 1.45 A. Verify peripheral startup voltage and continuous load under actual operating conditions.
