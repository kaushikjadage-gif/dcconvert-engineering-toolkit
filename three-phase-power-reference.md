# Single-phase and three-phase power: nominal calculation reference

These worked examples explain electrical input-power arithmetic for infrastructure engineers. They are not circuit-loading limits, cable or protection sizing guidance, a wiring procedure, or authorization to connect electrical equipment. Actual electrical design and operation require qualified site review and validated ratings.

## 1. Symbols and units

- V: the specified RMS voltage in volts.
- I: RMS current in amperes (per line in the balanced three-phase calculation).
- PF: power factor, the ratio of real input power to apparent power.
- S: apparent power (kVA).
- P: real input power (kW).
- L–L: line-to-line voltage; L–N: line-to-neutral voltage.

### Single-phase

S = V × I ÷ 1,000

P = V × I × PF ÷ 1,000

### Balanced three-phase, voltage expressed line-to-line

S = √3 × V(L–L) × I ÷ 1,000

P = √3 × V(L–L) × I × PF ÷ 1,000

### Balanced three-phase, voltage expressed line-to-neutral

S = 3 × V(L–N) × I ÷ 1,000

P = 3 × V(L–N) × I × PF ÷ 1,000

The line-to-line and line-to-neutral equations refer to different voltage conventions. In a balanced wye system, V(L–L) = √3 × V(L–N). Do not mix the voltage conventions in an equation. Actual unbalanced loads require appropriate phase-level evidence.

## 2. Worked comparison

The following are hypothetical arithmetic inputs. Every real-power value uses PF = 0.95. These values are not recommendations for permissible loads.

| Model | RMS voltage (V) | RMS current (A per line) | Apparent power (kVA) | Real input power (kW) |
| --- | ---: | ---: | ---: | ---: |
| Single phase (L–N) | 230 | 32 | 7.36 | 6.99 |
| Balanced 3-phase (L–L) | 208 | 30 | 10.81 | 10.27 |
| Balanced 3-phase (L–L) | 400 | 32 | 22.17 | 21.06 |
| Balanced 3-phase (L–L) | 415 | 32 | 23.00 | 21.85 |
| Balanced 3-phase (L–L) | 420 | 64 | 46.56 | 44.23 |

For 230 V single phase at 32 A, apparent power is 7.36 kVA and real input power approximately 6.99 kW. For a balanced three-phase model at 400 V line-to-line and 32 A per line, apparent power is approximately 22.17 kVA and real input power 21.06 kW.

That is approximately three times the nominal power in this comparison; it is not a claim that a single line carries three times as much current.

## 3. Reverse calculation

For balanced three-phase electrical input power with line-to-line voltage:

I = P(kW) × 1,000 ÷ (√3 × V(L–L) × PF)

Hypothetical example: 10 kW electrical input, 400 V line-to-line, PF 0.95 gives approximately 15.19 A per line. This arithmetic does not determine a suitable circuit, breaker or allowable equipment loading.

## 4. Interpreting results

Nominal apparent power, real power, measured consumption and site-approved capacity are different quantities. The DCConvert planning percentage is a user-selected arithmetic assumption, not a safety or regulatory limit. Do not sum redundant A and B paths as if both were available under failure; site-approved redundancy and failover assessments must account for the actual architecture.

Use verified equipment ratings, measurements, applicable requirements, phase-level loading and qualified site review for actual decisions.

## Interactive tools

- [Three-phase and PDU power calculator](https://dcconvert.dcinfrakit.com/pdu-power-calculator)
- [Rack power and energy calculator](https://dcconvert.dcinfrakit.com/rack-power-calculator)
- [Cooling and heat-load calculator](https://dcconvert.dcinfrakit.com/cooling-calculator)

## Reference

- [Electrical Installation Guide: Installed apparent power](https://www.electrical-installation.org/enwiki/Installed_apparent_power_%28kVA%29)

[Return to the toolkit](../README.md)
