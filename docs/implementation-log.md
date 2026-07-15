# Implementation log and next steps

Update this file at the end of every completed activity. Keep evidence such as asset tags, approved IP ranges, test results, and configuration decisions in the relevant document rather than storing passwords or secrets here.

| Step | Status | Outcome / evidence | Next step |
| --- | --- | --- | --- |
| 0. Initial documentation | Complete — 2026-07-15 | Repository structure, proposed architecture, inventory form, guardrails, and delivery sequence created. | Record the candidate PCs and assess whether they can support the target platform. |
| 1. Hardware inventory and assessment | Complete — 2026-07-15 | Four matching PCs recorded: i5-13500, 8 GB RAM, 512 GB NVMe, VT-x, and one active wired Ethernet interface each. Assessment: CPU/disk are suitable; 8 GB RAM and single-interface networking are deployment gates. | Confirm memory-upgrade options and the approved two-network/VLAN design before selecting final node roles. |
| 1A. Network, approval, and capacity gate | Partial — 2026-07-15 | All four systems have an empty `DIMM2` slot and can reach 16 GB with a compatible DDR4-3200 UDIMM. Reinstallation is reported permitted and a UPS is present. All systems currently have one Realtek Gigabit controller; link speed, switch details, second interfaces, backup plan, and demand remain unconfirmed. | Procure or validate a second wired Ethernet interface for each node, measure link speeds, and collect the remaining network, backup, and demand records. |
| 2. Final design | Not started | Assign node roles; document IP ranges, VLANs, backup target, and student quotas. | Prepare installation media and schedule the node build. |
| 3. Build the OpenStack foundation | Not started | Install the approved operating system and deploy the first OpenStack release. | Verify dashboard, projects, images, networks, and a test instance. |
| 4. Pilot, backup, and handover | Not started | Test student workflows, quotas, isolation, and restore procedures. | Run the pilot class and record improvements. |

## Operating rhythm

For every step:

1. Perform only the approved work in scope.
2. Record the evidence, decisions, and any blockers in this file and the linked document.
3. Mark the step complete only after its acceptance criteria are met.
4. Start the stated next step.

## Current next step: Step 1A — network, approval, and capacity gate

Follow the [detailed Step 1A checklist](step-1a-network-approval-capacity.md). It is inspection and approval work only: do not reinstall a PC, change its switch configuration, or install OpenStack during this step.

Collect the following before changing any machine:

1. Request four second wired Gigabit interfaces: PCIe adapters are preferred; USB 3.x Gigabit adapters are the tested fallback. Confirm a free compatible PCIe slot before buying PCIe adapters.
2. Install `ethtool` or obtain switch-port reports, then record the wired link speed for `enp1s0` on all four PCs.
3. Record the switch model, available Gigabit ports, and whether it can provide an approved management VLAN and external/provider VLAN.
4. File the reported reinstallation/BIOS permission in the department record.
5. Record UPS capacity and protected equipment, a separate backup-drive or NAS option, expected class size, concurrent groups, and expected VMs per group.

When these items are confirmed, update this log with the approved design. The next documentation update will assign System 1 as controller/network and Systems 2–4 as compute nodes, then add the exact IP plan, quota plan, and installation checklist.
