# CF_ADC_DSM20 Datasheet

> Delta-sigma modulator ADC, 12 to 20 bit with external decimation

**Status:** Preliminary. Not approved for customer release.
**Process:** SkyWater 130 nm
**Cell:** `CF_ADC_DSM20`, 962.27 × 621.385 µm (15 µm halo around analog leaf `CF_ADC_DSM20_core`, 932.27 × 591.385 µm)
**Shuttle status:** Not yet shuttle-proven.

## Overview

`CF_ADC_DSM20` is a fully differential, third-order switched-capacitor delta-sigma
modulator. The macro outputs an 8-bit thermometric modulator bus, `dout[7:0]`.
It does not include a decimator. The decimation filter (sinc4 with gain
calibration in the reference design) is a separate block, and the customer or
the integrating project supplies it.

The macro uses an SRAM-style power/ground wrap. Chip power is `vpwr` / `vgnd`.
The analog supplies, references, and differential inputs are signal ports.

## Features

- Fully differential inputs `INP` / `INN`
- Third-order cascade-of-resonators feed-forward (CRFF) architecture
- Programmable quantizer: 2, 3, or 9 levels (9 level is the main mode)
- Output rates from 12 to 20 bit at the external decimator, 16 bit at 48 ksps
- Three power modes: normal, medium, low
- Chopping and dynamic element matching for offset and linearity
- Input overload detection with programmable threshold
- Input buffer bypass paths (`COMBUF_*`, `PBUF_*`) for signal conditioning
- Sign inversion through `SIGN` / `MODBIT`

## Operating Conditions

| Parameter | Min | Max | Unit | Notes |
|---|---:|---:|---|---|
| External input supply (`vpwr_ext`, level shifters) | 1.65 | 5.5 | V | BROS operating condition |
| Core LV supply (`vpwr`; the wrap ties the analog and digital core supplies to it) | 1.6 | 1.95 | V | 1.8 V nominal |
| Operating temperature | −40 | 100 | °C | Industrial. Characterized over this range only |
| Automotive temperature | −40 | 150 | °C | Simulation only. Not characterized |
| Reference current `iin` / `iinc` | 2.25 | 2.5 | µA | 2.4 µA nominal |
| Modulator clock `clk` | — | 6.144 | MHz | Source clock speed (AC.12, ss corner, 12/8-bit mode). Lower limit not in source. With a boost pump, the pump rule below applies |
| Charge-pump clock | 4 | 12 | MHz | Exclusive limits. Pump clock = 4 × modulator clock |
| Clock transition time | — | 1 | ns | Clock input |
| Digital input transition time | — | 5 | ns | All digital inputs except clock |

**Charge-pump rule (only when a boost pump supplies `vpwr_cp`):**
`4 MHz < f_pump = 4 × f_clk < 12 MHz`, which means `1 MHz < f_clk < 3 MHz`.
Both limits are required for the pump to supply adequate switch voltage.
Without a boost pump, the rule does not apply and the modulator clock limit
above applies.

## Reference and Input Requirements

| Signal | Typ | Requirement |
|---|---:|---|
| `VREF` (DAC reference) | 1.0 V | Shielded. Route as signal, not on chip power |
| `VREFQ` (quantizer reference) | 1.0 V | Same voltage as `VREF`. Must drive the quantizer resistor divider (100 kΩ) |
| `VCM` (common mode) | 0.8 V | 0.7 V option for more headroom. A VDD/2 option is also provided. Shielded |
| `VGND_DAC` | — | Direct connection to the bandgap ground. No shared path |
| Input common-mode range | 0 to VDD | Rail-to-rail on the external supply |
| Differential input range | 0 to 0.95 × VREF (p-p) | Design spec 0.9 × VREF. Saturates outside this range |
| Overload threshold | ~0.95 × VREF | Modulator output saturates above this level |
| Input series impedance | < 700 Ω | Includes input muxes |

## Output Rate and Clocking

| Resolution | Output rate | Modulator clock | OSR | Notes |
|---|---:|---:|---:|---|
| 16 bit | 48 ksps | 3.072 MHz | 64 | Audio reference case from the source |
| 12 bit | up to 192 ksps | 3.072 MHz | 16 | Same clock as 16 bit. 192 ksps = 3.072 MHz / 16. Above the 3 MHz pump-rule ceiling if a boost pump is used |
| 20 bit | 100 sps | Not stated | — | Use more decimation at lower output rates |

OSR of 8, 16, 32, 64, 128, and higher is supported by the external decimator.

**Output timing:** `dout[7:0]` updates on the negative edge of the modulator
clock. The decimator reset starts conversion. The first valid quantizer output
appears 2.5 clock cycles after reset.

## Electrical Characteristics

Column key:
- **Spec**: design limit. This is the target the characterized data is compared against.
- **Characterized**: silicon characterization, worst-case range as reported.
- **Simulated**: pre-silicon simulation. Schematic, extracted, or behavioral.

### Input and Accuracy

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| Input range, 9-level | ≤ 0.9 | ≤ 0.95 | 0.95 | × VREF | Differential. Modulator saturates outside |
| Input range, 2-level | report | — | 0.75 | × VREF | Information only |
| Input range, 3-level | report | — | 0.85 | × VREF | Information only |
| Input capacitance | ≤ 5.0 | — | 4.4 to 4.8 | pF | Extracted |
| Input capacitance with gain | report | — | 17.2 to 19.4 | pF | Extracted |
| Offset error | ±200 | −110 to 165 | ≤ 50 | µV | Chopping on. Inputs shorted to VGND. Characterized while sweeping chop frequency. Recommended `fchop` = Fclk/16 (`fchop` = 011) |
| Offset drift | ≤ 0.45 | 0.02 to 0.22 | — | µV/°C | |
| Gain error drift | ≤ 50 | 4.0 to 22.0 | ≤ 15 | ppm/°C | Measured with decimator calibration at typical |
| Power supply rejection (DC) | ≤ −90 | −99 to −93 | — | dB | |
| INL, 20-bit mode | ±32 | 8.6 to 23.4 | — | LSB | Histogram method. Not simulated |
| DNL, 20-bit mode | ±1 | 0.09 to 0.32 | — | LSB | Histogram method |
| INL, 16-bit mode | ±2 | 0.26 to 0.99 | — | LSB | Histogram method. Not simulated |
| DNL, 16-bit mode | ±1 | 0.25 to 0.43 | — | LSB | Histogram method |
| INL, 12-bit mode | ±1 | 0.13 to 0.61 | — | LSB | Histogram method |
| DNL, 12-bit mode | ±1 | 0.11 to 0.25 | — | LSB | Histogram method |
| INL, 8-bit mode | ±1 | 0.10 to 0.50 | — | LSB | Histogram method |
| DNL, 8-bit mode | ±1 | 0.10 to 0.37 | — | LSB | Histogram method |

Characterized INL and DNL values are shown as magnitudes. The source ranges are all positive. The offset range is signed.

Absolute gain error is ±0.2% before calibration. After decimator calibration it
is ±0.1%, excluding reference accuracy.

### Dynamic Performance

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| SNDR, 16-bit, external reference | ≥ 84 | 85.9 to 90.7 | 90.0 | dB | |
| SNR, 16-bit, external reference | ≥ 88 | 89.6 to 90.7 | 94.3 | dB | Simulated value is behavioral |
| SNDR, 16-bit, internal reference | ≥ 81 | 83.1 to 86.3 | — | dB | |
| SNR, 16-bit, internal reference | ≥ 82 | 84.6 to 86.7 | — | dB | |
| SNDR, 12-bit, internal reference | ≥ 66 | 68.4 to 70.8 | — | dB | |
| SNR, 12-bit, internal reference | ≥ 67 | 69.6 to 70.9 | — | dB | |
| SNDR, 8-bit, internal reference | ≥ 43 | 45.8 to 48.3 | — | dB | |
| SNR, 8-bit, internal reference | ≥ 43 | 45.8 to 48.4 | — | dB | |
| SNR, 2-level quantizer | ≥ 85 | — | 88.0 | dB | Information only |
| SNR, 3-level quantizer | ≥ 87 | — | 90.3 | dB | Information only |
| SQNR, 9-level | report | — | 93.0 | dB | |
| ENOB, 16-bit external (derived) | — | 14.0 to 14.8 | — | bits | Derived from SNDR: (SNDR − 1.76) / 6.02 |
| ENOB, 16-bit internal (derived) | — | 13.5 to 14.0 | — | bits | Derived from SNDR |
| ENOB, 12-bit internal (derived) | — | 11.1 to 11.5 | — | bits | Derived from SNDR |
| ENOB, 8-bit internal (derived) | — | 7.3 to 7.7 | — | bits | Derived from SNDR |

INL and DNL are not simulated. The source keeps distortion below the 16-bit
limit (~98 dB) instead, which is why the 16-bit INL and DNL rows are
characterized only.

### Supply Current

| Parameter | Spec | Characterized | Simulated | Unit | Notes |
|---|---:|---:|---:|---|---|
| IDD, normal mode (3 MHz clock) | ≤ 1.2 | 0.722 to 0.896 | 0.96 | mA | ff, −40 °C, 1.95 V, Iref 2.5 µA |
| IDD, 6 MHz operation | ≤ 1.4 | 0.974 to 1.154 | 1.20 | mA | Same conditions |
| IDD, medium power | report | — | 0.32 | mA | Simulated |
| IDD, low power | report | — | 0.16 | mA | Simulated |

External-reference mode IDD includes the charge pump, the common-mode reference
buffer, and the decimator, per the characterization footnote.

### Sleep and Disable Currents

Sleep and disable currents are schematic simulations only. No silicon
characterization was reported for these values.

| Parameter | Spec | Simulated | Unit | Conditions |
|---|---:|---:|---|---|
| Sleep, analog supply, typical | ≤ 2.0 | 1.25 | nA | 25 °C, 1.8 V |
| Sleep, digital supply, typical | ≤ 0.1 | 0.0 | nA | 25 °C, 1.8 V |
| Sleep, external supply, typical | ≤ 0.5 | 0.2 | nA | 25 °C, 5.5 V |
| Sleep, analog supply, worst case | ≤ 20 | 7.0 | nA | 85 °C, 1.95 V |
| Sleep, digital supply, worst case | ≤ 5 | 1.5 | nA | 85 °C, 1.95 V |
| Sleep, external supply, worst case | ≤ 5 | 4.3 | nA | 85 °C, 5.5 V |
| Sleep, analog supply | report | 13.9 / 54.8 / 206 | nA | 100 / 125 / 150 °C, 1.95 V |
| Disable (`disable_mod` = 1), analog, typical | report | 3.5 | nA | 25 °C, 1.8 V |
| Disable, digital, typical | report | 9.4 | nA | 25 °C, 1.8 V |
| Disable, external, typical | report | 0.49 | nA | 25 °C, 5.5 V |
| Disable, analog, 85 °C | report | 5474 | nA | 85 °C, 1.95 V |
| Disable, digital, 85 °C | report | 14951 | nA | 85 °C, 1.95 V |
| Disable, external, 85 °C | report | 24.8 | nA | 85 °C, 5.5 V |

## Operating Modes

| Mode | Control | Behavior |
|---|---|---|
| Normal | `sleep` = 0, `disable_mod` = 0 | Active. Power level set by the power-control bits |
| Disable | `disable_mod` = 1 | Signal paths off. Leakage is higher than sleep |
| Sleep | `sleep` = 1, `iso` = 1 | Lowest leakage. Core supplies are power-gated. Digital outputs held at zero |

Assert `sleep` when the chip is in scan mode. This keeps any input toggling from
causing damage.

Power-up sequence: the modulator must have its registers loaded, its references
and clock applied, and its supplies valid before the decimator issues the start
pulse.

## Pinout

The pinout shows the integration cell only.

![CF_ADC_DSM20 pinout](generated/CF_ADC_DSM20_pinout.svg)

Full pin list, directions, and widths: see the Pin Description in the package
`README.md`. The package README is the reference for pin names.

## Integration Requirements

- Route `INN` and `INP` symmetrically. Shield them on both sides. Box-shield them over other routing.
- Route `VREF` and `VCM` shielded from switching signals.
- Modulator IR drop to `vpwr` / `vgnd` must be under 10 Ω. Give the modulator dedicated power and ground connections.
- Keep `dout[7:0]` (continuously switching) away from analog routes. Load under 300 fF.
- No routing over the block on M1, M2, or M3. M4 / M5 over the block is allowed only in the right-edge section over digital logic, with M3 shielding underneath.
- `vpwr_cp` is the charge-pump supply. The pump is not part of this package. The charge-pump clock rule applies only when a boost pump supplies `vpwr_cp`. Pump-free operation is not characterized (see open items).
- The decimator is not part of this package.

## Limitations

- Functional simulation uses the ideal behavioral model in `verify/beh_model/`. It is not a silicon model and not SPICE.
- Liberty timing is not included in this package. P&R uses the wrap LEF.
- Trim, capacitor, chop, bandwidth, and decimation behavior are not modeled in the behavioral model.
- Automotive temperature range is not characterized.
- Single-ended operation is supported by tying the unused input to VGND.

## Open Items Before Release

These items must be resolved before this datasheet is released. Remove this
section from the customer version.

1. **Charge pump: to be released.** The source uses the s8pump boost pump, which has no public CF cell. The pump voltage and current spec will be released in a later revision. Pump-free operation is not characterized, because the IDD figures include the pump.
2. **Clock basis.** Sample rates and the "3 MHz clock" IDD row assume `clk` = 3.072 MHz. That is above the 3 MHz pump-rule ceiling if a boost pump is used. The rate table and IDD conditions depend on the final clock choice.

## Revision History

| Version | Date | Notes |
|---|---|---|
| Draft 0.1 | 2026-12-03 | First draft from characterization source. Not released |
