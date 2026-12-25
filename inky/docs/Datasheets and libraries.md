# SENSOR-GUARD AI 2.0   /   Source register and library review

The board and schematic include the symbol and land data. The SG library contains editable project symbols and footprints. The two CSV tables provide the 64 MCU connections and all purchasing lines. Components use the exact ordering codes in Parts. Temperature entries below refer to individual devices. They do not define a system rating or an accuracy guarantee.

| Ref | Ordering code and source | Package, nominal body and pitch in mm | Voltage and grade |
|---|---|---|---|
| U1 | [STM32G474RET6](https://www.st.com/resource/en/datasheet/stm32g474re.pdf) | LQFP64, 10 × 10, 0.50 | VDD 1.71–3.6 V, USB 3.0–3.6 V, grade 6, −40 to 85 °C ambient |
| U2 | [ADS1220IPWR](https://www.ti.com/lit/ds/symlink/ads1220.pdf) | PW TSSOP16, 4.4 × 5, 0.65 | Both supplies 2.3–5.5 V, −40 to 125 °C |
| U3 | [REF5025IDR](https://www.ti.com/lit/ds/symlink/ref50.pdf) | D SOIC8, 3.9 × 4.9, 1.27 | 2.7–18 V, high grade, specified −40 to 125 °C |
| U4 | [ADG704BRMZ-REEL7](https://www.analog.com/media/en/technical-documentation/data-sheets/adg704.pdf) | RM-10 MSOP, 3 × 3, 0.50 | 1.8–5.5 V, grade B, −40 to 85 °C |
| U5 | [MCP4728-E/UN](https://ww1.microchip.com/downloads/en/DeviceDoc/22187E.pdf) | UN MSOP10, 3 × 3, 0.50 | 2.7–5.5 V, grade E, −40 to 125 °C |
| U6 | [INA226AIDGSR](https://www.ti.com/lit/ds/symlink/ina226.pdf) | DGS VSSOP10, 3 × 3, 0.50 | VS 2.7–5.5 V, bus 0–36 V, −40 to 125 °C |
| U7 | [SHT31-DIS-B2.5kS](https://sensirion.com/media/documents/213E6A3B/63A5A569/Datasheet_SHT3x_DIS.pdf) | DFN8, 2.5 × 2.5, 0.50 plus exposed pad | 2.15–5.5 V, −40 to 125 °C operating range. Follow humidity and exposure restrictions. |
| U8 | [MB85RC256VPNF-G-AMERE2](https://www.ramxeed.com/assets/images/products/datasheet/FeRAM/i3/MB85RC256V-DS11v3-E.pdf) | PNF 150 mil SOP8, 3.9 × 4.9, 1.27 | 2.7–5.5 V, −40 to 85 °C |
| U9 | [OPA333AIDBVR](https://www.ti.com/lit/ds/symlink/opa333.pdf) | DBV SOT-23-5, 0.95 | 1.8–5.5 V, −40 to 125 °C |
| U10 | [AP2112K-3.3TRG1](https://www.diodes.com/assets/Datasheets/AP2112.pdf) | SOT25, 0.95 | VIN 2.5–6 V, fixed 3.3 V, −40 to 85 °C ambient |
| D8 | [USBLC6-2SC6](https://www.st.com/resource/en/datasheet/usblc6-2.pdf) | SOT-23-6 | Two USB data lines and VBUS |
| J9 | [TYPE-C-31-M-12 drawing A](https://datasheet.lcsc.com/datasheet/pdf/9e56b777c022540fcce7c7f67825f55e.pdf) | Horizontal USB-C, 16 contacts, shell slots and two pegs | 5 V device application. Connector drawing gives −30 to 80 °C. |

Additional primary material includes [ST AN2606, section 53 and pattern 14](https://www.st.com/resource/en/application_note/an2606-stm32-microcontroller-system-memory-boot-mode-stmicroelectronics.pdf), the [ADG704 data sheet copy with page 4 drawing](https://jlcpcb.com/api/file/downloadByFileSystemAccessId/8586191802198069248), the [SHT3x-DIS data sheet copy with table 7 and figure 15](https://jlcpcb.com/api/file/downloadByFileSystemAccessId/8588881633809850368), and the [2011 series header drawing](https://jlcpcb.com/api/file/downloadByFileSystemAccessId/8756406733944709120). The parts table includes catalogue document links for passives and protection parts where available. Stock and prices are snapshots. Confirm the current production drawings and MLCC bias curves before purchasing.

## Pad and pin review

- U1 uses the LQFP64 top view and alternate function table 13. Do not import pin numbering from the larger package variants. SWD is AF0, SPI1 is AF5 and PC8/PC9 are I²C3 AF8. USB is a dedicated pin function. Exposed PG10 serves as NRST by default.
- U2 pins 1–8 are SCLK, CS, CLK, DGND, AVSS, AIN3, AIN2 and REFN0. Pins 9–16 are REFP0, AIN1, AIN0, AVDD, DVDD, DRDY, DOUT and DIN. The TSSOP sequence differs from the QFN. U3 uses the I grade pinout with pins 1 and 8 left open, VIN 2, ground 4, TRIM/NR 5 and OUT 6. The temperature output and pin 7 are unused.
- U4 and U8 needed explicit project symbols. The ADG704 top-view pin sequence is A0, S1, GND, S3, EN, VDD, S4, D, S2, A1. The PNF FRAM uses A0, A1, A2, VSS, SDA, SCL, WP and VDD. All address and WP inputs are strapped low.
- U5 pins 1–5 are VDD, SCL, SDA, LDAC and RDY. Pins 6–10 are A, B, C, D outputs and VSS. U6 uses the 0.5 mm ten-lead land with A1, A0, ALERT, SDA, SCL, VS, GND, VBUS, IN− and IN+ in order.
- U7 has SDA, ADDR, ALERT, SCL, VDD, nRESET, R, VSS and the grounded die pad. The actual center copper is 1.0 × 1.7 mm with a chamfer, the paste aperture is 0.9 × 1.6 mm with a chamfer. The project enables solid ground fill there. Standard perimeter paste openings are centered. Review the optional outward stencil offset of 0.1 mm with the assembler and check pin 1 orientation.
- U9 uses DBV outputs and supplies on pins 1, 2 and 5, noninverting 3 and inverting 4. U10 uses VIN, GND, EN, NC and VOUT. D8 connects paired pins 1/6 and 3/4 to the data lines, ground 2, VBUS 5. The unidirectional TVS footprints connect cathode 1 to the signal and anode 2 to ground.
- J9 uses the manufacturer's 5.78 mm peg spacing and 5.79 mm peg-line setback. Shell centers are 8.65 mm apart with 4.18 mm between front and rear slots. The project uses 0.60 × 1.40 and 0.60 × 1.70 mm plated slots with additional annular copper. A6/B6 are positive, A7/B7 negative. A5 and B5 each have their own Rd. A8 and B8 are unused. The silkscreen stops on the board side of the opening. Check plug access relative to the enclosure in a future integration review.

## Library credits and limitations

Land patterns are adapted from the [KiCad footprint libraries](https://gitlab.com/kicad/libraries/kicad-footprints) with project edits for the connector, sensor and local model references. Standard component bodies are from [KiCad 3D Packages](https://gitlab.com/kicad/libraries/kicad-packages3D). Credits and licence notices are preserved in the model headers. See the [library licence and design exception](https://www.kicad.org/libraries/license/) and [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

The USB receptacle model is credited to HeyPCB, drawn from published HRO dimensions, under [model terms](https://heypcb.ai/terms#models). It may be used in this PCB and generated board files. Do not redistribute the model on its own or as part of a model library. The SHT31 uses the package body associated with C80862, a generic 2.5 × 2.5 × 1.0 mm DFN visualization. The sensor drawing gives 0.9 mm nominal height. Bodies show package envelopes and orientation for layout review. They do not certify pin forming, tolerances or mating fit. The ten copper test pads have no separate bodies.
