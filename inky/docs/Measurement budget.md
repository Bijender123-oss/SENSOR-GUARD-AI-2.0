# SENSOR-GUARD AI 2.0   /   DC accuracy review

**The ±5 mV input-referred target remains unverified.** Divider tolerances alone can exceed it. The room-temperature estimates below use a mixture of data sheet limits, typical data and proposed engineering allocations. Their sums are screening calculations without a statistical confidence level. A guaranteed worst-case sum cannot be derived from the available component specifications.

## Transfer and limits

With a low impedance source, each input drives its node through 12 kΩ. The other arms are 10 kΩ to ground and 100 kΩ to REF2V5. With the mux enabled, the common OPA333 follows that node. An unselected channel remains biased and filtered.

- Vnode = (Vin + 0.12 × Vref) / 2.32. For Vref = 2.500 V, Vin = 0, 2.5 and 5 V produce 0.129310, 1.206897 and 2.284483 V. Full-scale margin to the reference is 215.5 mV. Input span uses 86.2% of positive ADC codes.
- Nominal conversion is Vin = 2.500 × (2.32 × signed_code / 8388608 − 0.12) V. Sign-extend the ADC output. One count corresponds to 0.6914 µV at the connector. Code width does not predict measurement resolution.
- Divider Thevenin resistance is 5.1724 kΩ. With 100 nF the time constant is 517 µs and the pole is 307.7 Hz. Source sees about 21.09 kΩ incremental. At 5 V it supplies 226.3 µA. At 0 V it must sink 10.78 µA. An open input is pulled to about 0.227 V at the divider. It is not a valid zero reading. Buffer loading after the ADG704 avoids placing switch resistance in the divider ratio.
- The smallest buffer output of 129 mV clears the 100 mV linearity test margin of the OPA333. Verify distortion at 3.3 V under the switched ADC load. The additional 100 Ω and 10 nF at AIN0 give 1 µs and about 159 kHz. Verify stability with actual probes and ADC sampling. Use a high impedance probe on TP1–TP4. Even a 10 MΩ probe can shift a full-scale reading by about 2.74 mV.
- Select ADS1220 single ended AIN0 versus AVSS, gain 1, PGA explicitly bypassed, REFP0 versus REFN0. With 3.3 V AVDD the allowed absolute input and common-mode interval is −0.1 to 3.4 V. Actual common-mode is 0.0647 to 1.1423 V. AINN and REFN0 are at ground. Differential input is inside ±2.5 V. Absolute stress limits for signal and reference pins are −0.3 to AVDD + 0.3 V. The ADG704 operating interval is 0 to AVDD. Do not enable the PGA on this ground-referenced path.
- Source specification assumed here is DC or settled steps, 0–5 V relative to local ground, source resistance ≤1 Ω. A 10 Ω source can give 2.26 mV of error. The 5 V TVS devices address transients. The 12 kΩ arms limit residual current. This circuit is not isolated, surge rated or qualified for powered inputs with USB disconnected. Power up first and remove signals before disconnecting USB. Do not apply negative, sustained overrange or mains signals.
- At 20 conversions/s, allow 8 ms for settling after a full input or selection step before starting a single conversion. The nominal first-order residual at 8 ms is about 1 µV referred to a 5 V step, about 4 µV at +10% C. Verify dielectric absorption, mux charge injection and crosstalk. Allow more time after power-up. A four-channel scan then takes approximately 232 ms plus overhead, longer if the first result is discarded. This RC filter does not establish alias rejection for arbitrary broadband input.

## Reference

REF5025IDR is the SOIC high grade. Initial limit ±0.05% is ±1.25 mV at the reference and about ±2.50 mV at 5 V input. The bias arm tracks this reference so its first-order reference error cancels in the zero intercept. Each 100 kΩ branch draws approximately 2.16–23.71 µA over the range. The four together draw at most about 95 µA under nominal driven conditions. ADC reference input current is typically ±10 nA under the manufacturer's test conditions. The static load is well below 10 mA. Allow for dynamic charging and probe loads.

C14 and R17 give 4.7 µF nominal with 1.2 Ω intentional series resistance for noise peaking control. C11 bypasses the ADC reference pins directly. C13 filters TRIM/NR. Check the parallel combination, start-up settling and actual MLCC capacitance at bias. The specified high-grade drift is 3 ppm/°C maximum over the rated interval. Using this as a local slope is an estimate. Low-frequency noise is typically 3 µV p-p/V over 0.1–10 Hz, giving 7.5 µV p-p at 2.5 V and 15 µV p-p referred to 5 V input. Typical 10 Hz–1 kHz noise is 0.9 µV rms/V.

## Arithmetic screening budget

All entries are magnitudes in mV at the connector. The raw column is for a board near 25 °C. The second column assumes individual endpoint calibration after assembly at 25 °C, operation at 0–50 °C, one full thermal excursion and up to 1000 h. Temperature changes on a raw board would add drift. The allocations after calibration must be measured as residuals including changes from the calibration condition. They are design goals. A typical value or a common-mode test at another operating point cannot establish a maximum.

| Contribution | Raw | After calibration | Basis and applicability |
|---|---:|---:|---|
| Three divider arms | 5.484 | 1.371 | All eight resistance corners, ±0.1% independently, then ±250 ppm from 10 ppm/K × 25 K. Raw zero error ≤0.570 mV. |
| Reference scale | 2.502 | 0.376 | 500 ppm initial, then 75 ppm drift estimate, including reciprocal rounding |
| Reference line | 0.050 | 0.050 | 5 ppm/V over an allocated 2 V interval |
| Reference load | 0.025 | 0.025 | 50 ppm/mA × 0.1 mA |
| Reference thermal hysteresis | 0.350 | 0.350 | SOIC cycle 1 typical 70 ppm |
| Reference aging | 0.110 | 0.110 | SOIC typical 22 ppm over first 1000 h |
| ADC gain | 0.795 | 0.530 | 5.3 V effective endpoint × 150 ppm typical bypass gain error. Drift allowance uses 4 ppm/K × 25 K from the general gain row. Bypass typical drift is 1 ppm/K. |
| ADC offset | 0.0696 | 0.018 | 30 µV and 0.3 µV/K used as screening proxies. Bypass differential offset is typically 4 µV. |
| ADC integral nonlinearity | 0.174 | 0.348 | 15 ppm × 5 V bipolar span × 2.32. Twice this for deviations from a fitted endpoint line. Published best-fit condition uses mid-supply common mode. |
| Buffer offset | 0.024 | 0.003 | 10 µV limit at 5 V, drift 0.05 µV/K. Verify on the actual 3.3 V rail. |
| Buffer supply rejection | 0.020 | 0.020 | 5 µV/V × 1.7 V × 2.32 rounded up |
| Buffer common-mode and loop gain | 0.054 | 0.054 | Estimate from 106 dB for each term, using the full biased signal |
| Mux, board and op-amp leakage | 0.028 | 0.028 | Budget 2.33 nA total at 12 kΩ. ADG704 on leakage up to 0.3 nA at stated 3.3 V tests, OPA333 bias 200 pA max at 25 °C. Confirm hot and humid leakage. |
| Input loading and protection | 0.234 | 0.234 | Source resistance up to 1 Ω including a small allowance for TVS leakage. Same bound allocated for a change of source after calibration. |
| ADC input current | 0.024 | 0.024 | Allow 100 nA through 100 Ω at the ADC. Verify from measurements, input current curves are typical. |
| Settling and channel carryover | 0.008 | 0.008 | Allocation at 8 ms after a step |
| Quantization | 0.001 | 0.001 | One input-referred LSB rounded up |
| Combined noise | 0.100 | 0.100 | Allocation per filtered result, discussed below |
| Ground differences, EMI, supply coupling | 0.250 | 0.250 | Board and harness test allocation |
| Solder shift and divider aging | 0.050 | 0.050 | Residual allowance, confirm post-reflow and after aging |
| Thermal EMFs, self-heating and coefficient rounding | 0.050 | 0.050 | Residual allowance, validate gradients and coefficient storage |
| Calibration source and fitting | — | 0.300 | Combined allowance for source uncertainty, repeatability and endpoint fitting |
| **Arithmetic sum** | **10.403** | **4.300** | **0.2081% and 0.0860% FS respectively, conditional estimates only** |

The nominal calibrated headroom is 0.70 mV. These are additive first-order estimates. They omit higher-order interactions that must be included when validating the residual allocations. No root-sum-square cancellation of systematic errors is assumed. The 25 °C raw column includes reserves for aging and thermal history. At greater temperature excursions the drift reserve can be exhausted by the resistors alone.

For context, ADS1220 table 7-3 at 20 SPS, gain 1 and PGA disabled lists 3.89 µV rms and 13.43 µV p-p with the **internal** 2.048 V reference. Those correspond to about 9.0 µV rms and 31.2 µV p-p at the input with this divider. The board uses an external reference, so measure fresh histograms. Divider thermal noise from sqrt(kT/C) at 298 K is about 0.47 µV rms input-referred. The OPA333 typical 1.1 µV p-p at 0.1–10 Hz gives about 2.6 µV p-p input-referred. Peak-to-peak observations depend on bandwidth and record length. Include digital activity, drift and line pickup in the noise test.

## Calibration and acceptance

1. Stabilize the assembled board and traceable low-impedance source at 25 °C. Use the connector ground for each channel. Measure the actual input with a calibrated meter and keep probes off divider nodes. Establish warm-up from a stability run.
2. With unchanged conversion settings, collect at least 64 settled readings at each endpoint per channel. Store measured voltages V0, V5, mean codes C0, C5, temperature, revision and a checksum in FRAM. Use V = V0 + (code − C0) × (V5 − V0) / (C5 − C0). Reject a degenerate span. Check the source and fitting uncertainty against 0.30 mV.
3. Validate independently at 0, 0.25, 1, 2.5, 4, 4.75 and 5 V in both directions. Exercise each channel with its neighbours driven alternately to 0 and 5 V. Repeat at 0, 25 and 50 °C, USB supply corners, quiet and active USB/CPU, and after cycling. Record repeatability, maximum residual and expanded measurement uncertainty.
4. Accept only if maximum absolute residual plus uncertainty stays below 5 mV at every required point. If necessary characterize channel-specific temperature correction with independent verification temperatures. The edge humidity sensor may differ from the resistor temperature. Repeat after reflow, repair or the established calibration interval. DAC loopback is a screening test only.
