# Hardware assessment and deployment gate

## Assessment date

2026-07-15

## Inventory summary

| System | CPU | Memory | Storage | Virtualisation | Wired network | Result |
| --- | --- | ---: | --- | --- | --- | --- |
| 1 | Intel Core i5-13500; 20 logical CPUs | 8 GB | 512 GB NVMe | VT-x detected | One active Ethernet interface | Suitable after capacity/network gate |
| 2 | Intel Core i5-13500; 20 logical CPUs | 8 GB | 512 GB NVMe | VT-x detected | One active Ethernet interface | Suitable after capacity/network gate |
| 3 | Intel Core i5-13500; 20 logical CPUs | 8 GB | 512 GB NVMe | VT-x detected | One active Ethernet interface | Suitable after capacity/network gate |
| 4 | Intel Core i5-13500; 20 logical CPUs | 8 GB | 512 GB NVMe | VT-x detected | One active Ethernet interface | Suitable after capacity/network gate |

The CPUs, NVMe disks, and hardware virtualisation support are strong for a teaching lab. The constraints are identical on all four systems: 8 GB RAM is the minimum, and only one active wired network interface has been observed.

## Capacity conclusion

Kolla-Ansible's current quick-start lists a minimum of 8 GB main memory, 40 GB disk space, and two network interfaces per host. These PCs satisfy the memory and disk minimum, but the measured memory leaves little practical space for the OpenStack control plane plus student workloads. They do not yet meet the expected two-interface topology with their current active connections. [Official requirements](https://docs.openstack.org/kolla-ansible/2026.1/user/quickstart)

## Recommended deployment decision

Do not begin a four-node student deployment in the present configuration.

Proceed once both items below are resolved:

1. Upgrade memory to at least 16 GB in every cloud node; use 16–32 GB in the controller/network node.
2. Provide a second network path for each node: ideally a second physical Gigabit interface, or an approved VLAN/trunk design that cleanly separates management and external/provider traffic. The external interface must not carry the host's management IP address.

After these changes, assign System 1 as controller/network and Systems 2–4 as compute nodes. Local NVMe storage is sufficient for the initial pilot; do not enable Ceph or high availability in the first release.

## Fallback path

If memory upgrades and a viable two-network design are unavailable, use one PC as a staff-only OpenStack evaluation system. It can support demonstrations and a small number of test instances, but it should not be advertised as a concurrent student cloud.

## Evidence still needed

- Ethernet link speed for `enp1s0` on every system.
- Switch make/model, spare ports, VLAN capability, and network-team approval.
- Permission to enable BIOS settings and reinstall the chosen PCs.
- UPS availability and a separate backup destination.
- Expected class size, concurrent groups, and VM quota per group.
