# Asset inventory and approval checklist

Complete one row for every candidate cloud node and attach photos or screenshots only if college policy permits.

## Candidate PC inventory

| Asset tag / name | Proposed role | CPU model and cores | RAM | Disk type and size | NICs / speed | VT-x or AMD-V enabled | BIOS access | OS may be reinstalled | Power / UPS | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| System 1 | Candidate controller/network | Intel Core i5-13500; 20 logical CPUs | 8 GB Samsung DDR4-3200 in `DIMM1`; `DIMM2` empty | 512 GB NVMe (476.9 GiB reported) | One active Realtek RTL8111/8168/8411 Gigabit controller on `enp1s0`; link speed not yet measured | Yes — VT-x; 40 `vmx` flags reported | Reported permitted | Reported permitted | UPS present; capacity to confirm | DMI reports 128 GB array maximum; verify PC manual and physical slot count before purchasing memory |
| System 2 | Candidate compute 1 | Intel Core i5-13500; 20 logical CPUs | 8 GB Samsung DDR4-3200 in `DIMM1`; `DIMM2` empty | 512 GB NVMe (476.9 GiB reported) | One active Realtek RTL8111/8168/8411 Gigabit controller on `enp1s0`; link speed not yet measured | Yes — VT-x; 40 `vmx` flags reported | Reported permitted | Reported permitted | UPS present; capacity to confirm | DMI reports 128 GB array maximum; verify PC manual and physical slot count before purchasing memory |
| System 3 | Candidate compute 2 | Intel Core i5-13500; 20 logical CPUs | 8 GB Samsung DDR4-3200 in `DIMM1`; `DIMM2` empty | 512 GB NVMe (476.9 GiB reported) | One active Realtek RTL8111/8168/8411 Gigabit controller on `enp1s0`; link speed not yet measured | Yes — VT-x; 40 `vmx` flags reported | Reported permitted | Reported permitted | UPS present; capacity to confirm | DMI reports 128 GB array maximum; verify PC manual and physical slot count before purchasing memory |
| System 4 | Candidate compute 3 | Intel Core i5-13500; 20 logical CPUs | 8 GB Samsung DDR4-3200 in `DIMM1`; `DIMM2` empty | 512 GB NVMe (476.9 GiB reported) | One active Realtek RTL8111/8168/8411 Gigabit controller on `enp1s0`; link speed not yet measured | Yes — VT-x; 40 `vmx` flags reported | Reported permitted | Reported permitted | UPS present; capacity to confirm | DMI reports 128 GB array maximum; verify PC manual and physical slot count before purchasing memory |

## Network inventory

| Item | Record |
| --- | --- |
| Switch make and model |  |
| Number of spare ports |  |
| Gigabit available on all candidate ports | Yes / No |
| VLAN support and permitted VLANs |  |
| Proposed management IP range |  |
| Proposed workload IP range |  |
| DNS, gateway and NTP details |  |
| Internet access policy |  |

## Lab demand and approval

| Question | Answer |
| --- | --- |
| Expected class size |  |
| Concurrent groups |  |
| Expected VMs per group |  |
| Main use: coursework, projects, or both |  |
| Approved owner for cloud-node PCs |  |
| Approved to wipe/reinstall cloud-node PCs | Yes / No |
| Backup location and retention period |  |
| Department contact for network changes |  |

## Acceptance criteria for the first build

- At least one controller and two compute PCs are approved for dedicated use.
- Every chosen node has hardware virtualization enabled, a Gigabit connection, and enough free disk space.
- The team has BIOS access and written permission to reinstall the chosen PCs.
- A management address plan and an isolated student/workload network approach are agreed.
- A separate backup destination is available.

## Inventory status

The hardware characteristics are recorded for four candidates. RAM layout, reported reinstallation permission, and the presence of a UPS are now known. The remaining required records are verified link speeds, switch details, network/VLAN approval, second network interfaces, UPS capacity/protected equipment, backup destination, and expected student demand.
