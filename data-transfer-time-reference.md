# Data transfer time: engineering reference

Estimate the transfer duration of a given payload at an assumed sustained throughput. These examples model uninterrupted data movement, not the full migration or service-downtime window.

## 1. Units and assumptions

- 1 byte = 8 bits.
- Decimal units: 1 GB = 10^9 bytes; 1 TB = 10^12 bytes; 1 Gbit/s = 10^9 bits/s.
- Binary units: 1 GiB = 2^30 bytes; 1 TiB = 2^40 bytes.
- MB/s is a byte rate; Mbit/s is a bit rate. Do not apply the eightfold conversion twice.

Effective payload rate (bits/s) = entered link rate (bits/s) × effective fraction.

Estimated time (seconds) = payload bytes × 8 ÷ effective payload rate (bits/s).

An 80% effective fraction is an illustrative scenario, not a universal network-efficiency assumption. If the supplied rate is already a measured net payload rate, use a factor of 100% so the reduction is not counted twice.

## 2. Reference table: transfer of 1 TB and 60 TB

All amounts are decimal TB. Values are rounded to the nearest second; both the ideal and 80% examples assume constant throughput.

| Link rate (Gbit/s) | 1 TB at 100% | 1 TB at 80% | 60 TB at 100% | 60 TB at 80% |
| ---: | ---: | ---: | ---: | ---: |
| 1 | 2 h 13 min 20 s | 2 h 46 min 40 s | 133 h 20 min | 166 h 40 min |
| 10 | 13 min 20 s | 16 min 40 s | 13 h 20 min | 16 h 40 min |
| 25 | 5 min 20 s | 6 min 40 s | 5 h 20 min | 6 h 40 min |
| 40 | 3 min 20 s | 4 min 10 s | 3 h 20 min | 4 h 10 min |
| 100 | 1 min 20 s | 1 min 40 s | 1 h 20 min | 1 h 40 min |
| 200 | 40 s | 50 s | 40 min | 50 min |
| 400 | 20 s | 25 s | 20 min | 25 min |

## 3. Six-hour migration question

A 60 TB payload must be transferred within six hours, with no separate allowance for validation or cutover.

Required average net payload throughput = (60 × 10^12 × 8) ÷ (6 × 3,600) ≈ **22.22 Gbit/s**.

At 25 Gbit/s link rate this is approximately 88.89% of line rate. At an illustrative 80% effective fraction, the estimated transfer time is 6 h 40 min, exceeding the six-hour transfer window. At 100 Gbit/s and 80%, the modeled result is 1 h 40 min.

This does not guarantee that a 100 Gbit/s connection will achieve the modeled throughput. Measure source and destination storage performance, actual payload rate, packet loss, contention, application behavior, file distribution and any validation or cutover requirements.

## 4. Using a measured transfer

A 2 TB decimal sample completes in 40 minutes. Its average delivered payload rate is:

(2 × 10^12 × 8) ÷ (40 × 60) = approximately **6.67 Gbit/s**.

If that rate persisted for a representative 12 TB payload, the transfer would take approximately four hours. The extrapolation is only valid if the workload and conditions remain comparable.

## 5. Planning checklist

- Match decimal or binary storage units to the actual measured dataset.
- Measure net throughput with representative files and storage paths.
- Identify any time during which migration cannot run.
- Include verification, retries, final synchronization and cutover as separate planning items.

## Interactive tools

- [Data transfer time calculator](https://dcconvert.dcinfrakit.com/bandwidth-transfer-calculator)
- [Storage unit converter](https://dcconvert.dcinfrakit.com/storage-unit-converter)

## Reference

- [AWS DataSync: Estimating migration timelines](https://docs.aws.amazon.com/datasync/latest/userguide/datasync-large-migration-timelines.html)

[Return to the toolkit](../README.md)
