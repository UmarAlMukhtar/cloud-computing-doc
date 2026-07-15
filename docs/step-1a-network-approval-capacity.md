# Step 1A — network, approval, and capacity gate

## Purpose

Decide whether the four candidate PCs can safely become a small, multi-node OpenStack teaching lab. This step is **inspection, planning, and approval only**. Do not wipe a PC, change a switch configuration, or install software yet.

## Current findings — 2026-07-15

- Systems 1–4 each have one Samsung 8 GB DDR4-3200, 1.2 V desktop UDIMM in `DIMM1`; `DIMM2` is empty.
- Each system has one Realtek RTL8111/8168/8411 Gigabit Ethernet controller on `enp1s0`.
- The link speed is not yet recorded because `ethtool` is not installed.
- BIOS/reinstallation permission is reported available, and a UPS is present. Record the approving person and the UPS capacity before marking those items complete.
- Step 1A remains **PARTIAL** until a second wired network path, switch/network approval, backup plan, and teaching-demand figures are recorded.

## People and outputs

| Owner | Work | Output |
| --- | --- | --- |
| Infrastructure lead | Memory and hardware checks | Upgrade feasibility for each system |
| Network lead | Switch, cabling, IP, and VLAN checks | Approved two-network design |
| Documentation lead | Evidence and approvals | Completed inventory and decision record |
| Department / IT approver | Reinstallation and network approval | Written approval or recorded restriction |

At the end of the step, the team must record either **PASS** (ready for final design), **PARTIAL** (specific gaps and owners), or **BLOCKED** (use the one-node evaluation fallback).

## 1. Check memory-upgrade feasibility

### What to do

On each candidate PC, record the installed memory, empty slots, maximum supported memory, and compatible memory-module type. If you have Linux administrator access, use:

```bash
sudo dmidecode -t memory
sudo lshw -C memory
```

If the command output is incomplete, consult the PC or motherboard model's official hardware manual, or have an authorised technician inspect the system. Do not open a device unless your lab policy permits it.

### What to record

| System | Installed RAM | Empty slots | Maximum supported RAM | Compatible module type | Upgrade available? | Decision |
| --- | ---: | ---: | ---: | --- | --- | --- |
| System 1 | 8 GB |  |  |  | Yes / No |  |
| System 2 | 8 GB |  |  |  | Yes / No |  |
| System 3 | 8 GB |  |  |  | Yes / No |  |
| System 4 | 8 GB |  |  |  | Yes / No |  |

### Pass condition

- System 1 can reach **16–32 GB RAM** for the controller/network role.
- Systems 2–4 can each reach **at least 16 GB RAM** for compute roles.

If this is not achievable, stop the multi-node plan and use the fallback described below. Four PCs with only 8 GB each should not be presented as a reliable concurrent student cloud.

### Recommended purchase decision

Buy one compatible 8 GB DDR4-3200, 1.2 V desktop UDIMM for every system and install it in `DIMM2`; this produces the minimum 16 GB/node configuration. The existing module is Samsung `M378A1G44CB0-CWE`, so a matching module is preferred. Verify physical slot count and the manufacturer's memory compatibility list before purchasing, because the SMBIOS slot count is inconsistent.

## 2. Inspect the physical network and switch

### What to do on each PC

Record the active wired interface, actual link speed, MAC address, and any additional Ethernet hardware. The systems currently show `enp1s0` as their only active wired interface.

```bash
ip -br link
ip -br address
sudo ethtool enp1s0
lspci | grep -i ethernet
```

From `ethtool`, record the line beginning with `Speed:`. It should report `1000Mb/s` or higher. Do not use Wi-Fi for cloud-node traffic.

### What to obtain from the network lead or IT team

- Switch make and model.
- Number of spare wired ports.
- Confirmation that the selected ports support Gigabit Ethernet or better.
- Whether the switch is managed and supports VLANs.
- Whether the lab can have separate management and provider/external network paths.
- The department contact who can approve switch and firewall changes.

### Evidence table

| System | Active wired interface | Link speed | Extra Ethernet interface present | Connected switch port | Cable tested | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| System 1 | `enp1s0` |  | Yes / No |  | Yes / No |  |
| System 2 | `enp1s0` |  | Yes / No |  | Yes / No |  |
| System 3 | `enp1s0` |  | Yes / No |  | Yes / No |  |
| System 4 | `enp1s0` |  | Yes / No |  | Yes / No |  |

## 3. Approve the two-network design

Kolla-Ansible's quick-start requires two network interfaces per host: one for management-style traffic and one for Neutron external/provider traffic. The external interface must be active and must not carry the host's management IP address. Read the [official network requirements](https://docs.openstack.org/kolla-ansible/2026.1/user/quickstart) before selecting a design.

### Preferred design: two physical Ethernet interfaces per cloud node

| Traffic | Purpose | Example connection |
| --- | --- | --- |
| Management | OpenStack services, administration, and internal APIs | Existing `enp1s0` |
| Provider / external | Instance external connectivity and floating-IP exercises | Second onboard or approved USB Gigabit Ethernet adapter |

This is the clearest design for a teaching lab. Record the name of the second interface after it is installed, but do not install or configure it until approval is given.

### How to obtain the second interface

1. Ask an authorised technician to confirm whether each desktop has a free PCIe x1 or larger expansion slot.
2. If available, request one PCIe Gigabit Ethernet adapter per node. This is the preferred solution.
3. If no slot is available, request one USB 3.x Gigabit Ethernet adapter per node. Test one adapter under the current Linux installation before buying four; do not use USB 2.0 adapters.
4. Connect the existing `enp1s0` interface to the management network and reserve the new interface for provider/external traffic after Step 2 approves the IP and VLAN plan.
5. If the department proposes VLANs instead, obtain written validation from the network team before treating it as a replacement for a separate physical interface.

### Alternative design: approved VLAN/trunk approach

An authorised network team may be able to provide logically separate management and provider networks through a VLAN-capable switch. Do not assume that a single physical interface is sufficient: ask the network team to validate the proposed arrangement against Kolla-Ansible's two-interface requirement and college network policy before proceeding.

### Required approval record

| Item | Required decision | Approver | Date | Result |
| --- | --- | --- | --- | --- |
| Management network | IP range, gateway, DNS, and NTP source |  |  |  |
| Provider/external network | Separate path, VLAN or physical ports, and firewall policy |  |  |  |
| Switch changes | VLAN, trunk, or port configuration allowed |  |  |  |
| Firewall policy | Student instances may access approved services only |  |  |  |

## 4. Obtain permission to repurpose the PCs

Get a written answer for each item below. An email from the responsible department or IT person is sufficient if formal paperwork is not available.

| Question | Required answer |
| --- | --- |
| May Systems 1–4 be dedicated to the cloud lab? | Yes / No |
| May their present operating systems and data be erased? | Yes / No |
| May BIOS virtualisation settings be changed? | Yes / No |
| Who owns the systems after deployment? | Named role or person |
| Who approves hardware repairs or memory/NIC purchases? | Named role or person |
| Who approves network changes? | Named role or person |

If any answer is `No`, record it as a blocker. Do not work around it by installing a hypervisor inside an ordinary student desktop without approval.

## 5. Confirm power, backup, and teaching demand

### Power and backup

Record whether a UPS can protect the controller, compute nodes, switch, and backup destination. Identify one separate backup device or NAS, its usable capacity, its physical location, and the person responsible for it.

| Item | Record |
| --- | --- |
| UPS make/model and available outlets |  |
| Equipment protected by UPS |  |
| Backup device/NAS and usable capacity |  |
| Backup device location |  |
| Backup owner |  |
| Planned backup frequency |  |
| Planned restore-test frequency |  |

### Student demand

Ask the instructor how many students and groups will use the lab at one time. Start with a deliberately conservative target: **one small Linux VM per group**. Do not promise larger quotas until the pilot has measured memory, disk, and network use.

| Question | Record |
| --- | --- |
| Expected class size |  |
| Concurrent groups |  |
| Students per group |  |
| VMs per group during the pilot |  |
| Proposed first VM flavor |  |
| Coursework, student projects, or both |  |

## 6. Make the gate decision

Mark Step 1A **PASS** only when all of these are true:

- Memory upgrades are approved and feasible: 16–32 GB for System 1 and at least 16 GB for Systems 2–4.
- Every node has an approved second network path.
- The switch, IP plan, VLAN/firewall approach, and link speeds are documented.
- The department has approved BIOS access and OS reinstallation.
- A UPS and separate backup destination are identified.
- Student demand is known well enough to set initial quotas.

If any item is missing, mark it **PARTIAL** and name an owner and due date. If memory upgrades, two-network separation, or reinstallation approval cannot be obtained, mark it **BLOCKED** and use the fallback.

## Fallback: staff-only, single-node evaluation

Use System 1 as one evaluation host only after permission to reinstall it is granted. Keep the scope to instructor demonstrations and a few test instances; do not onboard a class or expose it to the college network as a service. This preserves the learning objective while avoiding an unreliable student platform.

## Step 1A completion record

Paste this completed summary into the implementation log when the team finishes:

```text
Step 1A result: PASS / PARTIAL / BLOCKED
Date:
Infrastructure lead:
Network lead:
Department approver:

RAM decision:
Second-network decision:
Switch and VLAN decision:
Reinstallation approval:
UPS and backup decision:
Teaching demand:
Open blockers and owner:
```

## Next step after PASS

Step 2 is the final design. It assigns System 1 as controller/network, Systems 2–4 as compute nodes, and documents the IP ranges, VLANs, student projects, quotas, backup schedule, and installation order.
