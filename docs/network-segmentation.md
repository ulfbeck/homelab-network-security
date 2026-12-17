# Network Segmentation

[Back to project overview](../README.md) | [Network architecture](architecture.md)

## 1. Purpose

I use VLANs to separate my home network from the systems used for security testing. The goal is to allow LAB clients to access the internet without allowing unauthorized connections to HOME.

This document describes the configuration reviewed on 11–15 December 2026. It explains how the switch, Proxmox and the router work together. Detailed firewall rules and test results are maintained in the related documents.

## 2. VLAN design

| VLAN | Name | IPv4 subnet | Purpose |
| --- | --- | --- | --- |
| 1 | HOME | 192.168.0.0/24 | Home devices and infrastructure management |
| 10 | LAB | 192.168.10.0/24 | Lab VMs, DNS and security testing |

A VLAN separates Ethernet traffic at Layer 2. Devices in different VLANs normally need a router to communicate at Layer 3. The router's firewall controls which forwarded connections are allowed. A VLAN alone is not a firewall.

## 3. Switch configuration

The TP-Link TL-SG108E switch uses the following VLAN membership and Port VLAN ID (PVID) settings.

| Port | VLAN 1 | VLAN 10 | PVID | Recorded purpose |
| --- | --- | --- | --- | --- |
| 1 | Untagged | Not member | 1 | Home router |
| 2 | Untagged | Not member | 1 | HOME, reported unused |
| 3 | Untagged | Not member | 1 | rtr-pi eth0 |
| 4 | Not member | Untagged | 10 | dns-pi |
| 5 | Not member | Untagged | 10 | rtr-pi eth1 |
| 6 | Not member | Untagged | 10 | LAB, reported unused |
| 7 | Untagged | Tagged | 1 | Proxmox hybrid port |
| 8 | Untagged | Not member | 1 | HOME, reported unused |

The VLAN settings were recorded during the baseline review. Physical connections are based on the recorded cabling design and operator reports, not a separate test of every port. See [architecture.md](architecture.md) for the cabling diagram and device addresses.

### Tagged, untagged and PVID

- **Tagged:** Ethernet frames carry an 802.1Q VLAN identifier across a link.
- **Untagged:** Frames leave the switch port without an 802.1Q VLAN tag.
- **PVID:** The VLAN assigned to incoming untagged frames on a switch port.

For example, an untagged frame arriving on port 4 is assigned to VLAN 10 because its PVID is 10. Traffic leaving port 4 in VLAN 10 is untagged, so dns-pi does not need to add or remove VLAN tags itself.

Port 7 carries both networks over one cable. HOME traffic is untagged, while LAB traffic carries VLAN tag 10. This is a hybrid port rather than a link on which all VLANs are tagged.

## 4. Proxmox VLAN-aware bridge

Proxmox uses one physical network interface (`nic0`) connected to switch port 7. Its Linux bridge (`vmbr0`) is VLAN-aware.

The relevant configuration is shown in evidence 04 (`cat /etc/network/interfaces`):

```text
bridge-ports nic0
bridge-vlan-aware yes
bridge-vids 2-4094
```

The host management address is on `vmbr0` in the untagged HOME network. All three lab VMs have VLAN tag 10 configured on their virtual network interfaces. The AI VM was stopped during the inventory.

The configured range `2-4094` is broader than the tagged VLANs required by the current design. This does not mean that all those VLANs are active or available across the physical switch. It is a configuration hardening opportunity recorded under SEC-03.

### Example: a LAB VM reaching dns-pi

```mermaid
flowchart LR
    VM[LAB VM] -->|Untagged guest frame| BR[vmbr0 - VLAN 10]
    BR -->|Tagged VLAN 10 via nic0| P7[Switch port 7]
    P7 -->|Forward within VLAN 10| P4[Switch port 4]
    P4 -->|Untagged| DNS[dns-pi]
```

Proxmox assigns the VM traffic to VLAN 10. The switch forwards it within that VLAN and removes the tag when sending it out of port 4. Because the VM and dns-pi are in the same subnet, the traffic does not normally pass through rtr-pi.

## 5. Routing and the security boundary

Traffic from LAB to HOME or the internet uses rtr-pi as its default gateway. The router applies nftables forwarding rules and performs IPv4 source NAT for outbound LAB traffic.

The intended policy is to block new forwarded IPv4 traffic from LAB to the HOME subnet while permitting internet access and established or related traffic. Traffic addressed to the router itself is handled by its INPUT chain, not FORWARD.

Earlier internal records describe filtered TCP ports on the router and Proxmox, as well as packet captures on the router interfaces. The original test evidence has not yet been reviewed for publication. These reported observations apply to the tested flows only. See [security-validation.md](security-validation.md) for test methods, results and evidence, and [firewall-telemetry.md](firewall-telemetry.md) for firewall configuration and logging.

## 6. Configuration checks

The following checks were used during the baseline inventory.

| System | Command or view | What it shows |
| --- | --- | --- |
| Switch | 802.1Q VLAN membership | Tagged and untagged VLAN membership per port |
| Switch | PVID settings | VLAN assignment for incoming untagged frames |
| Proxmox | `cat /etc/network/interfaces` | Bridge configuration and management network |
| Proxmox | `bridge -compressvlans vlan show` | Current bridge port VLAN membership |
| Proxmox | `qm config 100`, `qm config 101`, `qm config 102` | Configured VLAN tag and virtual network settings |

The active bridge membership review recorded VLAN 10 on the running VM firewall bridge ports `fwpr100p0` and `fwpr102p0`. Evidence 05 also lists other VM-related ports, such as `tap100i0`, `fwbr100i0` and `fwln100i0`, with PVID 1. I have not verified how Proxmox applies the VLAN tag across these internal firewall bridge ports, so this output alone should not be read as showing the VMs in VLAN 1. The VM configuration shows tag 10 (evidence 03), and Ubuntu SOC received a LAB address from the LAB DHCP server (evidence 08 and 12). The stopped AI VM's configured tag was reviewed, but its guest connectivity was not tested during this inventory.

These checks establish the recorded configuration. They do not prove that every possible traffic path is blocked.

## 7. Limitations and security considerations

Port 6 is an untagged LAB access port with PVID 10. If it is operational, a DHCP-enabled device connected to it would normally join LAB and receive network settings. This has not been tested with a separate physical client. Ports 2 and 8 similarly provide potential access to HOME if operational. Physical access is therefore relevant even in a private lab.

Devices within LAB share a Layer 2 network. The router cannot normally filter direct traffic between them. The VM firewall flag is configured, but effective Proxmox firewall enforcement has not been established during the baseline.

A VM created on `vmbr0` without a VLAN tag can join HOME instead of LAB because VLAN 1 is the untagged network; this configuration risk has not been tested with an untagged VM.

HOME also contains infrastructure management interfaces and is not a dedicated management VLAN. IPv6 forwarding was disabled on rtr-pi at the time of review, but complete IPv6 isolation has not been tested.

SEC-03 covers the broad VLAN allowance, unused access ports and the risk of missing VM VLAN tags. SEC-06 covers the unverified VM firewall enforcement. Risk ratings, findings and action status are maintained in the [Security Findings Register](security-findings.md). The [Remediation Plan](remediation-plan.md) defines the implementation and verification steps. No port or VLAN changes were made as part of this documentation.

## 8. Evidence references

| Evidence ID | Content |
| --- | --- |
| [03](../assets/screenshots/01-system-baseline/03-proxmox-vm-inventory.png) | VM inventory and configured VLAN tags |
| [04](../assets/screenshots/02-network-architecture/04-proxmox-network-configuration.png) | Proxmox network configuration: management address 192.168.0.20/24, gateway 192.168.0.1, `vmbr0` with `bridge-ports nic0`, `bridge-vlan-aware yes` and `bridge-vids 2-4094`. Evidence type: Configuration. It does not prove that segmentation works. |
| [05](../assets/screenshots/02-network-architecture/05-proxmox-vlan-membership.png) | Active Linux bridge VLAN membership |
| [15](../assets/screenshots/03-vlan-segmentation/15-switch-vlan-membership.png) | Switch VLAN membership |
| [16](../assets/screenshots/03-vlan-segmentation/16-switch-pvid-configuration.png) | Switch PVID configuration |

Evidence IDs link to reviewed public copies. Historical traffic-test evidence is tracked in the security validation document rather than duplicated here.

## 9. Related documentation

- [Network architecture](architecture.md)
- [System baseline](system-baseline.md)
- [DNS and DHCP](dns-dhcp.md)
- [Firewall and telemetry](firewall-telemetry.md)
- [Security validation](security-validation.md)
- [Security findings](security-findings.md)
- [Remediation plan](remediation-plan.md)
