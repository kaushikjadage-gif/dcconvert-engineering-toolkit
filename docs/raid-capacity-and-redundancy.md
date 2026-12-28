
# RAID Capacity and Redundancy — Engineering Reference

This guide provides nominal planning calculations for conventional RAID configurations.

## RAID Capacity Comparison

| RAID Level | Minimum Disks | Usable Capacity | Failure Tolerance |
| --- | --- | --- | --- |
| RAID 0 | 2 | N × S | None |
| RAID 1 | 2 | S | 1 disk in a two-drive mirror |
| RAID 5 | 3 | (N − 1) × S | 1 disk |
| RAID 6 | 4 | (N − 2) × S | 2 disks |
| RAID 10 | 4 | (N ÷ 2) × S | Depends on mirror pairs |
| RAID 50 | 6 | (N − G) × S | 1 disk per group |
| RAID 60 | 8 | (N − 2G) × S | 2 disks per group |

N = active disk count  
S = individual disk capacity  
G = number of equal parity groups

## Practical Example: 12 × 8 TB Drives

| RAID Configuration | Usable Capacity |
| --- | ---: |
| RAID 5 | 88 TB |
| RAID 6 | 80 TB |
| RAID 10 | 48 TB |
| RAID 60 (2 groups of 6) | 64 TB |

These are nominal capacities before filesystem, controller and metadata overhead.

## RAID Rebuild Time

Rebuilding 8 TB at a sustained reconstruction rate of 100 MB/s takes approximately 22 hours and 13 minutes.

Actual rebuild times depend on workload, controller performance, media health and rebuild throttling.

## Free Interactive Engineering Calculators

- [RAID Capacity Calculator](https://dcconvert.dcinfrakit.com/)
- [RAID Rebuild Time Calculator](https://dcconvert.dcinfrakit.com/raid-rebuild-time-calculator)
- [Storage Unit Converter](https://dcconvert.dcinfrakit.com/storage-unit-converter)

## Reference

- [Dell RAID Levels and Specifications](https://www.dell.com/support/kbdoc/en-ca/000128635/dell-servers-what-are-the-raid-levels-and-their-specifications)

## Disclaimer

RAID is not a substitute for backups. Always verify manufacturer specifications, controller limitations and approved maintenance procedures.

[Return to DCConvert Engineering Toolkit](../README.md)
