# DCConvert — Data Center Engineering Toolkit

DCConvert is a free collection of browser-based engineering calculators designed for data center, networking, storage and AI infrastructure professionals.

**Official website:** https://dcconvert.dcinfrakit.com/

## Storage Engineering
- [RAID Capacity Calculator](https://dcconvert.dcinfrakit.com/)
- [RAID Rebuild Time Calculator](https://dcconvert.dcinfrakit.com/raid-rebuild-time-calculator)
- [Storage Unit Converter](https://dcconvert.dcinfrakit.com/storage-unit-converter)
- [Rebuild Exposure Calculator](https://dcconvert.dcinfrakit.com/reliability)

## Networking
- [IP Subnet Calculator](https://dcconvert.dcinfrakit.com/subnet)
- [VLSM Calculator](https://dcconvert.dcinfrakit.com/vlsm)
- [Data Transfer Time Calculator](https://dcconvert.dcinfrakit.com/bandwidth-transfer-calculator)
- [dBm to mW Calculator](https://dcconvert.dcinfrakit.com/dbm-to-mw-converter)
- [Fiber Optic Link Budget Calculator](https://dcconvert.dcinfrakit.com/fiber-link-budget-calculator)

## Power and Cooling
- [Three Phase and PDU Power Calculator](https://dcconvert.dcinfrakit.com/pdu-power-calculator)
- [Rack Power Calculator](https://dcconvert.dcinfrakit.com/rack-power-calculator)
- [Data Center Cooling Calculator](https://dcconvert.dcinfrakit.com/cooling-calculator)

## Server Infrastructure
- [Server Memory Calculator](https://dcconvert.dcinfrakit.com/memory)
- [GPU Xid Analyzer](https://dcconvert.dcinfrakit.com/xid)
- [Maintenance Comparison](https://dcconvert.dcinfrakit.com/operations)
- [ChangeCheck](https://dcconvert.dcinfrakit.com/changecheck)

## Practical Engineering Examples

### RAID Capacity
Eight active 4 TB drives provide nominal usable capacities of 28 TB in RAID 5, 24 TB in RAID 6, and 16 TB in RAID 10, before filesystem and controller overhead.

### Network Planning
With a /24 address block, VLSM can accommodate four ordinary IPv4 LANs requiring 100, 50, 20 and 10 host addresses using 240 addresses in total.

### Data Migration
Transferring 60 TB at 10 Gbps and 80% effective throughput takes approximately 16 hours and 40 minutes under constant-throughput assumptions.

## Engineering Reference Guides

Use these worked examples and reference tables as companions to the interactive tools:

- [RAID capacity and redundancy](docs/raid-capacity-and-redundancy.md)
- [IPv4 subnetting and VLSM](docs/ipv4-subnetting-and-vlsm.md)
- [Data transfer time reference](docs/data-transfer-time-reference.md)
- [Single-phase and three-phase power](docs/three-phase-power-reference.md)
- [DCConvert website version history](CHANGELOG.md)

## About
Created by Kaushik Jadage, a data center infrastructure professional with 16 years of industry experience.

Follow [Inside AI Infrastructure](https://www.linkedin.com/company/inside-ai-infrastructure/) for technical insights and practical engineering comparisons.

## Feedback
Submit suggestions or report calculation issues through [GitHub Issues](https://github.com/kaushikjadage-gif/dcconvert-engineering-toolkit/issues).

## Disclaimer
Calculations are engineering estimates and are not a substitute for manufacturer documentation, verified measurements or approved site procedures.

This repository provides documentation and engineering references for DCConvert. Application source code is not included.
