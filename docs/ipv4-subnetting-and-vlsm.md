# IPv4 subnetting and VLSM: worked examples

Variable Length Subnet Masking (VLSM) allocates differently sized blocks according to network requirements. Fixed Length Subnet Masking (FLSM) uses a single block size for all subnets.

The examples below model traditional IPv4 LANs with network and broadcast addresses reserved. Count gateway addresses, management interfaces and other reservations in the usable-host requirements before planning. A /31 point-to-point link or /32 host route has different rules and is not part of this VLSM workflow.

## 1. Prefix-size quick reference

| CIDR prefix | Subnet mask | Total IPv4 addresses | Typical usable host addresses |
| --- | --- | ---: | ---: |
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |

For ordinary LANs, total block size = 2^(32 − prefix). Typical usable addresses = block size − 2.

## 2. Worked example: plan four networks within 10.20.0.0/24

Requirements for usable addresses (including planned infrastructure addresses): 90 for production, 45 for management, 21 for storage and 9 for monitoring.

### FLSM

The largest subnet needs 90 usable addresses, so a /25 with 126 typical usable addresses is necessary. Four equal /25 networks need 4 × 128 = 512 total addresses. They cannot fit in one /24.

### VLSM

Add two reserved addresses to each requirement, round up to the next power of two, sort the resulting blocks largest first, and allocate them at valid network boundaries.

| Network | Required usable addresses | Network/prefix | Usable range | Broadcast | Total addresses |
| --- | ---: | --- | --- | --- | ---: |
| Production | 90 | 10.20.0.0/25 | 10.20.0.1–10.20.0.126 | 10.20.0.127 | 128 |
| Management | 45 | 10.20.0.128/26 | 10.20.0.129–10.20.0.190 | 10.20.0.191 | 64 |
| Storage | 21 | 10.20.0.192/27 | 10.20.0.193–10.20.0.222 | 10.20.0.223 | 32 |
| Monitoring | 9 | 10.20.0.224/28 | 10.20.0.225–10.20.0.238 | 10.20.0.239 | 16 |

**Result:** 240 of 256 addresses are allocated. The remaining free block is 10.20.0.240/28 (16 total addresses, typically 14 usable in an ordinary LAN if deployed as that subnet).

The allocation consumes 272 fewer total addresses than the fixed-mask alternative. That is approximately 53.13% less allocated address space for these requirements—not a universal savings ratio.

## 3. Practice exercise

Can you allocate four networks requiring 60, 25, 12 and 6 usable addresses within 192.168.10.0/25?

<details>
<summary>Answer</summary>

The blocks need 64, 32, 16 and 8 total addresses, respectively. Allocate 192.168.10.0/26, 192.168.10.64/27, 192.168.10.96/28 and 192.168.10.112/29. Total allocated: 120. Remaining: 192.168.10.120/29, eight total addresses.

</details>

## 4. Planning checks

- Reserve sufficient space for growth, gateways and other infrastructure addresses.
- Confirm subnets are aligned, non-overlapping and contained within the assigned parent.
- Verify assignments in the authoritative IP address management system and review routing and segmentation.
- Subnet arithmetic alone does not demonstrate live reachability or detect existing address conflicts.

## Interactive tools

- [VLSM planner](https://dcconvert.dcinfrakit.com/vlsm)
- [IP subnet calculator](https://dcconvert.dcinfrakit.com/subnet)

## Reference

- [Cisco: Configure IP Addresses and Unique Subnets for New Users](https://www.cisco.com/c/en/us/support/docs/ip/routing-information-protocol-rip/13788-3.pdf)

[Return to the toolkit](../README.md)
