# Implementation log and next steps

Update this file at the end of every completed activity. Keep evidence such as asset tags, approved IP ranges, test results, and configuration decisions in the relevant document rather than storing passwords or secrets here.

| Step | Status | Outcome / evidence | Next step |
| --- | --- | --- | --- |
| 0. Initial documentation | Complete — 2026-07-15 | Repository structure, proposed architecture, inventory form, guardrails, and delivery sequence created. | Record the candidate PCs and assess whether they can support the target platform. |
| 1. Hardware inventory and assessment | Complete — 2026-07-15 | Four matching PCs recorded: i5-13500, 8 GB RAM, 512 GB NVMe, VT-x, and one active wired Ethernet interface each. Assessment: CPU/disk are suitable; 8 GB RAM and single-interface networking are deployment gates. | Confirm memory-upgrade options and the approved two-network/VLAN design before selecting final node roles. |
| 1A. Network, approval, and capacity gate | Not started | Obtain switch/VLAN details, link speeds, BIOS/reinstallation approval, UPS/backup plan, class demand, and an upgrade decision. | If approved, finalise controller and compute assignments, the IP plan, quotas, and the installation checklist. |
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

1. Check whether each cloud-node PC can be upgraded from 8 GB to at least 16 GB RAM; reserve 16–32 GB for the controller/network node.
2. Record the switch model, available Gigabit ports, and whether it can provide an approved management VLAN and external/provider VLAN. Record the wired link speed for `enp1s0` on all four PCs.
3. Confirm a second network path for every node: second Ethernet interface or a network-team-approved VLAN/trunk design.
4. Obtain written permission to enable BIOS settings and reinstall the selected PCs.
5. Record UPS availability, a separate backup-drive or NAS option, expected class size, concurrent groups, and expected VMs per group.

When these items are confirmed, update this log with the approved design. The next documentation update will assign System 1 as controller/network and Systems 2–4 as compute nodes, then add the exact IP plan, quota plan, and installation checklist.
