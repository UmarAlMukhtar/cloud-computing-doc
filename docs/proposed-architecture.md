# Proposed architecture

## Design decision

The lab will be coursework-first and use OpenStack as the primary teaching platform. Selected lab PCs will be repurposed as dedicated cloud nodes; the remaining PCs will stay available for student access.

OpenStack is appropriate because it exposes the cloud concepts students need to practise: projects, users, images, flavors, self-service instances, networks, routers, security groups, the web dashboard, and APIs.

## Target topology after the deployment gate is passed

```text
                         College / Internet network
                                   |
                    Firewall or approved network boundary
                                   |
                    Lab managed Gigabit switch
              _____________|__________________________
             |             |             |            |
      Controller +     Compute node 1  Compute node 2  Student PCs
      network node
             |
       Backup drive or NAS
```

## Node roles

| Role | Quantity | Purpose | Initial target |
| --- | ---: | --- | --- |
| Controller/network node | 1 | Dashboard, identity, image, compute and network control services | Best available PC; 16 GB RAM or more preferred |
| Compute nodes | 2–4 | Run student virtual-machine workloads | 16 GB RAM or more preferred |
| Student access PCs | Remaining PCs | Browser, SSH and Remote Desktop access | 8 GB RAM preferred |
| Backup target | 1 | Store exports and configuration backups | Separate external drive or NAS |

## First-release scope

- Dedicated OpenStack nodes installed directly with Ubuntu Server.
- Kolla-Ansible deployment after the final hardware and network plan is approved.
- Local storage only; no Ceph and no high-availability configuration in the first release.
- Separate management and student/workload networks where the switch and college policy allow it.
- Role-based student access through OpenStack projects and quotas.

## Current hardware constraint

All four inventoried candidates have 8 GB RAM and one active wired Ethernet interface. This matches Kolla-Ansible's published minimum requirement, rather than a comfortable capacity for a student-facing multi-node environment. Kolla-Ansible also specifies two network interfaces per host: a management interface and a separate interface for external Neutron traffic. See the [Kolla-Ansible quick-start requirements](https://docs.openstack.org/kolla-ansible/2026.1/user/quickstart).

Do not assign permanent controller and compute roles or reinstall these PCs until the team has confirmed how the external network will be separated and has decided whether memory can be upgraded. The recommended target is 16 GB RAM or more per compute node and 16–32 GB on the controller/network node.

If no upgrades or second network paths are possible, the safe first exercise is a single-node evaluation lab for staff learning, not a concurrent student cloud. This prevents a weak pilot from being presented as a reliable teaching service.

## Constraints and decisions still required

1. Which PCs can be permanently dedicated and reinstalled?
2. Do the candidate PCs have virtualisation enabled and at least one Gigabit network connection? A second network interface is strongly preferred.
3. Can the college provide a separate VLAN or isolated lab network?
4. What is the expected number of concurrent student groups and VMs?
5. Where will tested backups be stored?

No installation begins until these are documented and approved.
