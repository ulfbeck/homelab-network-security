# Network Architecture

[Back to project overview](../README.md)

## Purpose and scope

I built this lab to practise IT security without giving lab systems unrestricted access to my home network. The design separates home devices and infrastructure management from virtual machines used for security testing.

This document describes the architecture reviewed on 11–15 December 2026. It is not a live network inventory. Detailed configuration and test results belong in the related documents linked below.

## Logical architecture

```mermaid
flowchart TD
    Internet((Internet)) --- AXE[TP-Link Archer AXE75]
    AXE --- HOME
    subgraph HOME[HOME - VLAN 1]
        PC[Windows admin PC]
        Devices[Home devices]
        MGMT[Proxmox management]
        WAN[rtr-pi eth0]
    end
    WAN --- FW[rtr-pi: routing, nftables and NAT]
    FW --- LAN
    subgraph LAB[LAB - VLAN 10]
        LAN[rtr-pi eth1: gateway and DHCP]
        DNS[dns-pi: Pi-hole]
        SOC[Ubuntu SOC VM]
        KALI[Kali VM]
        AI[Ubuntu AI VM - stopped at baseline]
    end
```

The diagram shows logical network membership, not individual cables. The two interfaces of rtr-pi belong to the same physical Raspberry Pi. Proxmox management and the three VMs share one physical host.

## Network zones

| Zone | Subnet | Gateway | Purpose |
| --- | --- | --- | --- |
| HOME / VLAN 1 | 192.168.0.0/24 | 192.168.0.1 | Home devices and infrastructure management |
| LAB / VLAN 10 | 192.168.10.0/24 | 192.168.10.1 | Virtual machines, DNS and security testing |

HOME is not a dedicated management VLAN. Home devices and Proxmox management share this network, which is an important limitation of the current design.

## Physical and virtual infrastructure

```mermaid
flowchart LR
    AXE[Home router] ---|Port 1| SW[TL-SG108E switch]
    SW ---|Port 2 - HOME| P2[Unused - reported]
    SW ---|Port 6 - LAB| P6[Unused - reported]
    SW ---|Port 8 - HOME| P8[Unused - reported]
    SW ---|Port 3 - HOME| E0[rtr-pi eth0]
    SW ---|Port 5 - LAB| E1[rtr-pi eth1]
    SW ---|Port 4 - LAB| DNS[dns-pi]
    SW ---|Port 7 - VLAN 1 untagged, VLAN 10 tagged| NIC[Proxmox nic0]
    E0 --- RTR[Same physical router]
    E1 --- RTR
    subgraph Host[Proxmox host]
        NIC --- BR[vmbr0 VLAN-aware bridge]
        BR --- M[Host management - VLAN 1]
        BR ---|VLAN 10| SOC[VM 100 SOC]
        BR ---|VLAN 10| AI[VM 101 AI]
        BR ---|VLAN 10| KALI[VM 102 Kali]
    end
```

The physical port assignments are based on the recorded cabling design. VLAN membership and PVID were reviewed in the switch interface, but not every cable and physical port was independently tested during the baseline. Port 6 is an untagged member of VLAN 10 with PVID 10 (evidence [15](../assets/screenshots/03-vlan-segmentation/15-switch-vlan-membership.png) and [16](../assets/screenshots/03-vlan-segmentation/16-switch-pvid-configuration.png)). The operator reports that ports 2, 6 and 8 are unused; port 2 was previously documented as connected to a home device. Physical link status has not been independently checked. A DHCP-enabled device connected to port 6 would normally join LAB and receive network settings if the port and DHCP service are operational. This access path is covered by SEC-03 in the [Security Findings Register](security-findings.md).

The Proxmox network configuration (evidence [04](../assets/screenshots/02-network-architecture/04-proxmox-network-configuration.png)) shows that the VLAN-aware bridge `vmbr0` uses the physical interface `nic0`. This is configuration evidence. It does not show which switch port the cable is connected to, and it does not prove that traffic is isolated.

| Component | Role | Address at baseline |
| --- | --- | --- |
| Archer AXE75 | Home router and internet gateway | 192.168.0.1 |
| TL-SG108E | Managed switch | 192.168.0.50 (previously documented; not reverified) |
| rtr-pi eth0 | HOME-facing interface | 192.168.0.10 (router terminal, 11 Dec; evidence [11](../assets/screenshots/04-dns-dhcp/11-rtr-pi-network-dhcp-baseline.png)) |
| rtr-pi eth1 | LAB-facing interface | 192.168.10.1 |
| dns-pi | Pi-hole DNS | 192.168.10.2 |
| Proxmox | Hypervisor and VM management | 192.168.0.20/24, gateway 192.168.0.1 (evidence [04](../assets/screenshots/02-network-architecture/04-proxmox-network-configuration.png), configuration) |
| Ubuntu SOC | Future security monitoring | 192.168.10.145 (DHCP) |
| Kali | Authorized security testing | 192.168.10.165 (DHCP) |
| Ubuntu AI | Local AI environment | Not verified; VM stopped |

The DHCP addresses are observations, not guaranteed permanent assignments.

## How traffic moves through the network

### Internet access

A LAB client sends traffic for an external destination to rtr-pi. The router checks its firewall rules and uses masquerading to translate the LAB source IP to its HOME-facing IP. The home router provides the next hop to the internet.

### DNS and DHCP

Rtr-pi provides LAB clients with their IP settings through DHCP, including Pi-hole as their DNS server. Pi-hole filters DNS requests and forwards queries when necessary to its configured upstream resolvers. HOME does not depend on Pi-hole in this design.

### Administration

The Windows administration computer connects directly to Proxmox and rtr-pi from HOME. SSH ProxyJump through rtr-pi provides access to LAB systems without requiring a general forwarding rule from HOME to LAB. Key-based access was previously tested on the five active Linux systems. Password authentication remains enabled.

## Trust boundaries and limitations

| Traffic flow | Design or observed state |
| --- | --- |
| LAB to HOME | New forwarded IPv4 traffic matching the HOME destination subnet is blocked by rtr-pi; selected flows were tested earlier. |
| LAB to internet | Permitted by the router after filtering; IPv4 NAT is configured. |
| HOME to LAB | General new forwarded connections are not permitted by the reviewed router policy; SSH administration uses the jump host. |
| LAB to rtr-pi | Selected local services such as DHCP are allowed; SSH from LAB is not explicitly allowed. |
| LAB to LAB | Same-subnet traffic normally bypasses rtr-pi; effective guest firewall policies remain unverified. |
| LAB to external DNS | Conventional external DNS bypass was confirmed during the baseline. |

The router uses default-drop INPUT and FORWARD chains. Established and related traffic is permitted. IPv6 forwarding was disabled at the time of review, but this does not prove complete IPv6 isolation.

The physical host, router and DNS server are important dependencies. A failure of the Proxmox host can affect all its VMs. The router is also a jump host, so administrative access to it is especially sensitive. Independent backup and recovery have not yet been verified.

Open risks and planned improvements are maintained in the [Security Findings Register](security-findings.md) and [Remediation Plan](remediation-plan.md), rather than repeated here.

## Related documentation

- [System baseline](system-baseline.md)
- [Network segmentation](network-segmentation.md)
- [DNS and DHCP](dns-dhcp.md)
- [Firewall and telemetry](firewall-telemetry.md)
- [SSH access control](ssh-access-control.md)
- [Security validation](security-validation.md)
