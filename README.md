# Homelab Network Security

## Executive summary

This project documents my private IT security lab. I use it to learn how to build, administer, troubleshoot and secure a small network with virtual machines and Linux systems.

The main goal is to keep my lab separate from my home network while allowing the lab systems to access the internet. I also want to understand how security controls work, how to test them and how to identify their limitations.

The initial assessment was carried out on 11–15 December 2026, with earlier firewall tests on 4–7 December. The baseline is complete for the active systems within the assessment scope. Remediation is planned but has not yet been carried out.

## Project objectives

- Separate the home network from the lab network using VLANs and firewall rules.
- Provide routing, DHCP, DNS and internet access for lab systems.
- Use SSH keys for remote administration.
- Test security controls instead of relying only on their configuration.
- Document security findings, prioritize risks and plan improvements.
- Develop practical skills in network security, Linux, virtualization and security operations.

## Architecture overview

```mermaid
flowchart TD
    Internet((Internet)) --- Archer[Home router]
    Archer --- HOME[HOME - VLAN 1]
    HOME --- Router[rtr-pi: routing, NAT, firewall, DHCP]
    Router --- LAB[LAB - VLAN 10]
    HOME --- PVE[Proxmox management]
    LAB --- DNS[dns-pi: Pi-hole]
    LAB --- SOC[Ubuntu SOC VM]
    LAB --- Kali[Kali Linux VM]
    LAB --- AI[Ubuntu AI VM - powered off during assessment]
```

This is a logical network diagram, not a physical cabling diagram. The managed switch and Proxmox VLAN-aware bridge carry the two VLANs. The router controls traffic between the networks; devices in the same VLAN can normally communicate without passing through that router.

| Network | Purpose | Intended access |
| --- | --- | --- |
| HOME (VLAN 1) | Home devices and infrastructure management | Authorized administration |
| LAB (VLAN 10) | Virtual machines and security testing | Internet access; unauthorized connections to HOME blocked |

## Infrastructure

| Component | Role |
| --- | --- |
| Lenovo ThinkCentre M920q | Proxmox host, Intel Core i7-9700, 32 GB RAM, 1 TB NVMe |
| TP-Link Archer AXE75 | Home router |
| TP-Link TL-SG108E | Managed switch and VLAN separation |
| Raspberry Pi (rtr-pi) | Routing, nftables firewall, NAT, dnsmasq DHCP and SSH jump host |
| Raspberry Pi (dns-pi) | Pi-hole DNS and DNS filtering |
| Ubuntu SOC VM | Environment for future security monitoring |
| Kali Linux VM | Network testing and security exercises |
| Ubuntu AI VM | Separate AI environment; guest-level assessment deferred |

## Security controls and validation

I use configuration reviews and practical tests to check whether controls work as intended. A configured control is not necessarily an effective control.

| Control | What I checked | Result |
| --- | --- | --- |
| VLAN segmentation | Switch VLAN membership, PVID settings and Proxmox VLAN configuration | Configuration matched the intended design for the active systems |
| Network isolation | TCP and ICMP tests from Kali towards HOME | On 7 December, tested TCP ports 22, 80, 443 and 8006 on Proxmox were reported filtered after a router reboot. 100 ICMP requests received no replies, and the firewall drop counter was consistent with 100 blocked packets. The starting counter value comes from a screenshot without a visible timestamp. Results apply to the tested flows only |
| Firewall telemetry | nftables logging, counters, rate limiting and reboot persistence | Counters and rate-limited kernel logs recorded the tested traffic. Rules and logging were present and working after a router reboot. The drop counter after the post-reboot scan was not captured |
| DNS | Name resolution from Ubuntu SOC and Kali | Both clients resolved test domains using Pi-hole |
| DNS filtering | Blocked domain and allowed control domain | Pi-hole returned a blocked response for the test domain and resolved the allowed domain |
| DNS enforcement | External DNS queries from Kali | Bypass confirmed for the tested conventional DNS flows |
| DHCP | Configuration, leases and client network settings | Observed client settings matched the intended configuration |
| SSH | Key-based access and authentication settings | Key access was tested previously on five systems; password authentication remains enabled |

These results apply to the specific tests performed. They do not prove that every possible traffic path is isolated or that every service is secure.

## Risk assessment and remediation

The assessment identified 19 security findings and four operational observations. These include confirmed control weaknesses, patching needs, possible hardening improvements and controls requiring further verification. They are not 19 confirmed vulnerabilities.

The highest-priority areas include recovery capability, administrative access and patching of critical systems. Detailed evidence, preliminary risk ratings and finding status are maintained in the [Security Findings Register](docs/security-findings.md). Implementation order, dependencies and validation requirements are maintained in the [Remediation Plan](docs/remediation-plan.md).

No finding has been closed as a result of this assessment.

## Security principles

| Principle | Application in this lab |
| --- | --- |
| Network segmentation | Separate HOME and LAB using VLANs and routing controls |
| Default deny | Block forwarded traffic by default unless a firewall rule permits it |
| Defense in depth | Combine network isolation, authentication and DNS filtering |
| Least privilege | Review administrative access and plan more restrictive permissions |
| Security validation | Test allowed and blocked traffic and record results |
| Risk-based prioritization | Consider system importance and potential impact when planning changes |
| Availability | Plan independent backups and verify recovery before major changes |

This is a mapping to security principles, not a claim of compliance with a formal security standard.

## Control mapping

The table maps lab work to selected [CIS Controls v8.1](https://www.cisecurity.org/controls/CIS-controls-navigator). Status describes the lab, not an audit result.

| CIS Control | Lab activity | Status |
| --- | --- | --- |
| 1. Inventory and Control of Enterprise Assets | Host, VM and network inventory in the system baseline | Partly supported |
| 4. Secure Configuration of Enterprise Assets and Software | Default-drop router firewall; SSH and service configuration reviewed | Partly supported; password SSH and unneeded services remain (SEC-05, SEC-07–09, SEC-13) |
| 6. Access Control Management | SSH keys and jump host for administration | Partly supported; password authentication still enabled |
| 7. Continuous Vulnerability Management | Pending updates and CPU vulnerability status recorded; findings register and remediation plan | Partly supported; no remediation completed |
| 8. Audit Log Management | Local firewall logs and counters on rtr-pi | Partly supported; no central collection or retention |
| 11. Data Recovery | Local backups and an isolated restore test added in [homelab-backup-disaster-recovery](https://github.com/ulfbeck/homelab-backup-disaster-recovery); no isolated offline copy (SEC-04) | Partly supported |
| 12. Network Infrastructure Management | VLAN segmentation, router-controlled traffic between HOME and LAB | Supported for tested flows |
| 13. Network Monitoring and Defense | Firewall telemetry and DNS filtering; DNS bypass found (SEC-12) | Partly supported |

This mapping illustrates how the homelab supports selected CIS Controls. It does not represent a formal compliance assessment or certification.

## Business impact

The lab is a learning environment, so no business benefit has been measured. In a real organization, the same controls would help in these ways:

| Control area | Why it matters in an organization |
| --- | --- |
| Network segmentation | Limits how far an attacker or a faulty test system can reach |
| Firewall logs and counters | Give evidence when investigating blocked or unexpected traffic |
| DNS filtering and egress control | Reduce access to known bad domains; the bypass test shows why egress rules are also needed |
| Key-based administration | Reduces reliance on passwords for admin access |
| Inventory and patch status | Shows what needs updating and helps prioritize risk |
| Backup and recovery | Reduces downtime and data loss after a failure; local backups in place since December 2026, no offsite copy |

## Limitations and remaining risks

- Backup and disaster recovery have not yet been fully verified.
- DNS filtering can be bypassed using conventional external DNS in the tested scenarios.
- Effective VM firewall policies and all traffic flows between lab systems have not been verified.
- DHCP isolation has not been tested separately on every physical port.
- Central security logging is not yet established as a verified control.
- The AI VM was not assessed at guest level during this baseline.

The findings register contains further details. The lab is a learning environment, not a production-ready security architecture.

## Lessons learned

One important lesson from this project is the difference between configuring a control and proving that it works. Pi-hole blocked the test domain, but the client could still resolve it through another DNS server. This showed me why DNS filtering and firewall policy need to work together.

I also learned why firewall rule order matters, why virtual machines on the same VLAN are not automatically isolated from each other, and why snapshots on the same disk cannot replace independent backups.

I am still developing my practical skills, particularly in VLAN configuration, NAT and storage management. I use the lab to connect technical concepts with actual test results and risk decisions.

## Project status and future work

The current focus is documenting the baseline and reviewing the evidence before publication. The backup and disaster recovery project has since been completed within a limited scope ([homelab-backup-disaster-recovery](https://github.com/ulfbeck/homelab-backup-disaster-recovery)), and SEC-04 is partially remediated. Prioritized hardening will follow the remediation plan.

Future lab projects include Windows Server and Active Directory, automation with Ansible, and centralized security monitoring with Wazuh. These are planned capabilities, not completed implementations in this lab.

## Documentation

- [Network architecture](docs/architecture.md)
- [System baseline](docs/system-baseline.md)
- [Network segmentation](docs/network-segmentation.md)
- [DNS and DHCP](docs/dns-dhcp.md)
- [Firewall and telemetry](docs/firewall-telemetry.md)
- [SSH access control](docs/ssh-access-control.md)
- [Security validation](docs/security-validation.md)
- [Security Findings Register](docs/security-findings.md)
- [Remediation Plan](docs/remediation-plan.md)
- [Lessons learned](docs/lessons-learned.md)

Reviewed screenshots are stored in `assets/screenshots/` and are linked from the documents.

## Project history

This repository documents the rebuilt lab environment. The earlier lab project is maintained separately as legacy documentation so that its development history is preserved.
