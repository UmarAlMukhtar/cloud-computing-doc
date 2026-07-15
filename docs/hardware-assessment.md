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

The CPUs, NVMe disks, and hardware virtualisation support are strong for a teaching lab. Every system has one Samsung 8 GB DDR4-3200 module in `DIMM1` and an empty `DIMM2` slot. Each system also has one active Realtek RTL8111/8168/8411 Gigabit Ethernet controller. The actual negotiated link speed remains unverified because `ethtool` is not installed.

The SMBIOS report describes a 128 GB maximum memory array but reports four devices while displaying only `DIMM1` and `DIMM2`. Treat the empty `DIMM2` slot as confirmed; verify the PC or motherboard manual and physical slots before assuming a 128 GB upgrade is supported.

## Capacity conclusion

Kolla-Ansible's current quick-start lists a minimum of 8 GB main memory, 40 GB disk space, and two network interfaces per host. These PCs satisfy the memory and disk minimum, but the measured memory leaves little practical space for the OpenStack control plane plus student workloads. They do not yet meet the expected two-interface topology with their current active connections. [Official requirements](https://docs.openstack.org/kolla-ansible/2026.1/user/quickstart)

## Recommended deployment decision

Do not begin a four-node student deployment in the present configuration.

Proceed once both items below are resolved:

1. Upgrade memory to at least 16 GB in every cloud node; use 16–32 GB in the controller/network node.
2. Provide a second network path for each node: ideally a second physical Gigabit interface, or an approved VLAN/trunk design that cleanly separates management and external/provider traffic. The external interface must not carry the host's management IP address.

After these changes, assign System 1 as controller/network and Systems 2–4 as compute nodes. Local NVMe storage is sufficient for the initial pilot; do not enable Ceph or high availability in the first release.

## Confirmed upgrade route

### Memory

The minimum purchase route is one compatible 8 GB DDR4-3200, 1.2 V desktop UDIMM for each system, installed in the confirmed empty `DIMM2` slot. This brings all four nodes to 16 GB. Matching the installed Samsung part `M378A1G44CB0-CWE` is the lowest-risk option; an equivalent, vendor-certified DDR4-3200 UDIMM may also work.

For a 32 GB controller, do not rely on undiscovered slots. Assuming only the two displayed slots exist, use a matched 2 × 16 GB DDR4-3200 UDIMM kit in System 1 and keep the existing 8 GB modules as spares. Confirm compatibility with the PC manufacturer before ordering.

### Second wired network path

Each node needs a second wired Ethernet interface for provider/external traffic. The preferred procurement is **one PCIe x1 (or larger) Gigabit Ethernet adapter per PC**, provided an authorised technician confirms that a compatible free expansion slot exists. This gives each node one interface for management and one for provider/external traffic.

If no usable PCIe slot exists, a **USB 3.x Gigabit Ethernet adapter** is an acceptable pilot fallback. Do not buy USB 2.0 adapters, and test one adapter with the current Linux installation before buying all four. A VLAN-only design is possible only when the network team explicitly approves and validates it against the OpenStack network design.

### Link-speed check

With approval to install a diagnostic package, run the following on every system:

```bash
sudo apt update
sudo apt install -y ethtool
sudo ethtool enp1s0 | grep -E 'Speed|Duplex|Link detected'
```

Record the result. If package installation is not allowed, ask IT for the negotiated speed of each switch port instead.

## Fallback path

If memory upgrades and a viable two-network design are unavailable, use one PC as a staff-only OpenStack evaluation system. It can support demonstrations and a small number of test instances, but it should not be advertised as a concurrent student cloud.

## Evidence still needed

- Ethernet link speed for `enp1s0` on every system.
- Switch make/model, spare ports, VLAN capability, and network-team approval.
- Permission to enable BIOS settings and reinstall the chosen PCs.
- UPS availability and a separate backup destination.
- Expected class size, concurrent groups, and VM quota per group.
