# College OpenStack Teaching Lab

This repository documents the setup and operation of a small private-cloud teaching lab built from selected lab PCs. The lab will use OpenStack as the student-facing cloud platform, initially with local storage and without high availability.

## Goal

Students will use a real private cloud to create virtual machines, manage projects and users, work with virtual networks and security groups, and deploy cloud-native workloads.

## Current status

The first hardware inventory is complete for four candidate PCs. They are suitable for a tightly constrained OpenStack pilot only after the network design is confirmed; memory upgrades are strongly recommended before a student-facing multi-node deployment.

See [the implementation log](docs/implementation-log.md) for the current step and [the asset-inventory form](docs/asset-inventory.md) for the information to collect.

## Documentation index

- [Proposed architecture](docs/proposed-architecture.md)
- [Asset inventory and approval checklist](docs/asset-inventory.md)
- [Hardware assessment and deployment gate](docs/hardware-assessment.md)
- [Step 1A detailed checklist](docs/step-1a-network-approval-capacity.md)
- [Implementation log and next steps](docs/implementation-log.md)

## Guardrails

- Do not reinstall or wipe a lab PC until the department approves its dedication to the cloud lab.
- Do not give students unrestricted administrator access to cloud nodes.
- Keep the management network separate from student and college networks where possible.
- Test restores before treating backups as complete.
