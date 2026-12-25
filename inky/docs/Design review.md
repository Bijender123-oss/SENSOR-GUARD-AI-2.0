# SENSOR-GUARD AI 2.0  /  Revision A

Four-channel single-ended monitor for settled DC measurements. This is an editable hardware design for engineering review. No hardware has been built or characterized. All eight nominated chips are present. The additional active devices are the OPA333 shared follower, AP2112K regulator and protection diodes.

## Connections and startup

All headers use vertical 2.54 mm pins with a square pad at pin 1. Looking down on the board with the USB receptacle at the right, count downward for J1–J4 and from left to right for the other headers.

| Connector | Pins in order | Use |
|---|---|---|
| J1–J4 | CH1–CH4 respectively, then GND | One 0–5 V channel per connector, ground referenced. Use a paired return wire for each input. |
| J5 | 3V3, SWDIO, GND, SWCLK, NRST | Custom SWD pin order. Connect pin 1 to debugger target-voltage sense. Do not power from the debugger. |
| J6 | 3V3, BOOT0 | Open for normal run, short to request system memory at reset. |
| J7 | NRST, GND | Momentary closure resets the board. |
| J8 | DAC A, B, C, D, GND | Test outputs. Keep loads high impedance, avoid capacitive loads. |
| J9 | USB-C | 5 V sink and full-speed USB device. No PD or host mode. |

Power through USB first. Check TP9 downstream of R26, TP7 for digital 3.3 V, TP10 for analog 3.3 V, TP6 for 2.5 V and TP8 for ground. TP1–TP4 expose the individual divider nodes and TP5 the filtered AIN0 node. The input return is shared with USB ground. Avoid ground loops and do not energize inputs on an unpowered board.

### Programming

Use HSI48 with USB SOF clock recovery. The internal USB device pull-up is used. For ROM DFU use ST AN2606 pattern 14 with BOOT_LOCK clear, nBOOT1 set and nSWBOOT0 set. Fit J6, reset with J7, release reset with the boot strap still present and check enumeration. Remove J6 and reset for the application. Check option bytes over SWD if ROM entry fails. Keep PG10 in NRST mode. PA4 is held high to deselect the ADC through reset while ROM probes SPI1. Confirm a quiet shared bus during DFU. Test both orientations of the Type-C cable.

### Acquisition and self-test

1. Use SPI1 mode 1, MSB first. Start at 500 kHz with slow GPIO slew. Keep CS high between transactions and during reset. Verify configuration readback. Use PC5 falling-edge EXTI5 for DRDY.
2. Set the two address outputs PC1, PC0 to 00, 01, 10 or 11 for CH1, CH2, CH3 or CH4 respectively. Both have 100 kΩ pull-downs. The ADG704 is continuously enabled and selects channel 1 at startup.
3. Select ADS1220 mux 1000 for AIN0 relative to AVSS or 1001 for AIN1 relative to AVSS. Set gain 1, PGA bypass, reference select 01, normal 20 SPS single shots, IDACs and burnout sources off. CLK is grounded for the internal clock. AIN2 and AIN3 are grounded. Hold the channel and quiet DAC and address lines until data are read. Use the timing and calibration procedure in the measurement budget.
4. The MCP4728 has LDAC low. Select the 2.048 V internal reference with gain 1. Codes 512, 2048 and 3584 nominally give 0.256, 1.024 and 1.792 V. Output A reaches AIN1 through R16 and C8 for automatic loopback. This test skips the external divider, ADG704 and OPA333. To exercise those stages disconnect sensors and patch J8 A–D to the four input pins, verifying an input at a time. These DAC levels cover only part of the 0–5 V span. Never connect J8 to a driven source.
5. Use I²C3 at 100 kHz initially, open drain with 4.7 kΩ pull-ups. A first-order 30–70% rise time of 0.8473 × R × C gives about 398 ns at an assumed 100 pF. A 1 µs limit corresponds to about 251 pF. Measure both bus lines. Use 7-bit addresses 0x40 for INA226, 0x44 for SHT31, 0x50 for FRAM and 0x60 for the factory-default DAC. Verify the DAC address and EEPROM state before use. Alerts are unused, so poll both sensors. SHT31 pin 7 and the die pad are grounded. Pin 6 is pulled high through 10 kΩ.
6. FRAM provides 32 KiB with WP low and two address bytes. Allowing 2 KiB for metadata and calibration leaves 1,920 records of 16 bytes each. The MCU has 512 KiB flash and 128 KiB total SRAM including CCM. Size any TinyML model, feature window and tensor arena against memory regions and measured execution time. The PCB supplies the resources. Logging, USB application data, calibration and inference require application software. No executable, trained model, timing benchmark or measurement result is included.

## Power, signal integrity and thermal review

VBUS has separate 5.1 kΩ CC terminations to ground, TVS protection on CC and VBUS, and a USBLC6-2SC6 on D+ and D−. Shell and ground pins return to the common plane. F1 is a 500 mA hold resettable fuse at catalogue conditions. It is too slow to enforce USB negotiation limits. Request no more than the permitted bus current, including startup, enumeration and suspend. The two CC resistors alone do not read advertised current. No galvanic isolation, reverse-feed blocking or sustained overvoltage disconnect is provided.

The 100 mΩ shunt is after F1. IN+ is upstream, IN− and VBUS sense are downstream. At 100 mA the shunt drops 10 mV and dissipates 1 mW. The INA226 shunt LSB of 2.5 µV corresponds to 25 µA. For a 25 µA current LSB, CAL = 0.00512 / (0.000025 × 0.1) = 2048. The bus monitor excludes loads before the shunt. Its accuracy is separate from the input-channel goal. At 100 mA the nominal 1% shunt tolerance, 0.1% monitor gain and 10 µV offset already total about 1.2% by direct addition. The two-terminal resistor and shared copper add error. Calibrate against a known load. Do not assume a four-terminal Kelvin connection.

AP2112K generates REG with 1 µF on each side. Separate 600 Ω at 100 MHz beads feed the digital and analog rails, both with local 4.7 µF bulk capacitance. The analog branch feeds the external signal chain and reference. MCU VDDA and VREF+ use the MCU 3.3 V rail with local bypasses. Each MCU VDD pair has a 100 nF capacitor, plus VBAT bypass. The ADC has separate 100 nF AVDD and DVDD bypasses. Verify capacitance after bias, bead resonance, analog rail noise and transient response. Use a short ground spring at the probes.

For initial thermal review assume 80 mA digital plus 10 mA analog, with a 100 mA total design ceiling until measured. These are allocations. At 100 mA and 5.25 V input the regulator dissipation is approximately 195 mW before upstream losses and excluding quiescent current. The SOT25 data sheet value of 184 °C/W gives about 36 °C rise or 86 °C junction at 50 °C ambient. Actual copper and enclosure change thermal resistance. A 200 mA branch bead with 0.65 Ω maximum DC resistance can drop 65 mV at 100 mA. The regulator's nominal 600 mA rating is not a board load rating. Confirm digital VDD stays within the USB 3.0–3.6 V operating interval. Check USB attach current and capacitor charging with an oscilloscope. The SHT31 is on the bottom-right edge away from the regulator, but heat conducted through copper and the sensor heater can bias it.

## Outstanding items before release

- Verify source resistance, bandwidth, powered-input sequencing and protection against actual installation faults. Perform system-level ESD testing. No immunity certification is implied.
- Measure channel errors, settling, noise, temperature dependence and aging. The raw estimate exceeds target. The calibrated estimate depends on allocations that lack guaranteed limits.
- Check USB signal integrity against the chosen stackup and cable, boot option bytes, power loss, brownout response, surge and suspend current. Verify worst-case CPU, sensor heater and DAC loads.
- Inspect the shunt voltage pickoffs, supply and ground drops, and I²C rise times. Probe the ADC reference during switching. Validate humidity exposure and thermal bias.
- Confirm actual header mating heights, USB shell and board edge against the production lot. Review fine-pitch paste, solder-mask registration and connector slots with the assembler. Keep coating, flux residues and wash chemistry away from the SHT31. Follow its handling guide.
- Complete application and model validation independently. Establish a sample-rate requirement before claiming monitoring or inference performance.
