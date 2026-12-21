# Security Findings Register

**Project:** homelab-network-security  
**Assessment period:** 2026-12-11–2026-12-15  
**Status:** Baseline assessment; remediation pending

## Scope and method

Five active Linux systems were assessed: Proxmox, rtr-pi, dns-pi, ubuntu-soc-1 and kali-01. The AI VM was inventoried but not started for guest-level checks. Earlier firewall tests (4–7 December) complement the baseline. Configuration review is distinguished from functional testing. Evidence numbers refer to the evidence index in [Security validation](security-validation.md); other references are terminal results or internal notes.

Likelihood (L) and impact (I) are preliminary qualitative estimates: 1 = low, 2 = medium, 3 = high. Score = L × I; 1–2 low, 3–4 medium, 6–9 high. Impact considers confidentiality, integrity and availability of this lab. Unknown exposure or dependencies are not treated as proven vulnerabilities. Priorities may differ from scores where recovery dependencies or system criticality require it. No CVSS scores are implied. All findings except SEC-04 remain open. SEC-04 was updated to Partially Remediated on 2026-12-21 after the backup and disaster recovery project; it is not closed. Residual risk after remediation is not yet scored for any finding.

## Security findings

| ID | Asset / finding | Evidence and classification | L × I / risk | Proposed remediation | Validation / closure criteria | Status |
|---|---|---|---|---|---|---|
| SEC-01 | Proxmox: older BIOS/UEFI | 01, BIOS M1UKT71A dated 2023-03-24; newer release previously reported, vendor applicability to be rechecked | 2×2 / Medium | Review Lenovo advisories and exact model compatibility; update with recovery plan | Verify BIOS version, boot, networking and VM operation; reassess relevant advisories | Open: update candidate |
| SEC-02 | Proxmox: Gather Data Sampling (CVE-2022-40982) | 20, 21; kernel reports Vulnerable, microcode 0x104 loaded; no explicit disabling boot parameter observed | 1×3 / Medium | Investigate CPU-specific mitigation; review firmware, microcode and kernel; avoid untested AVX changes | Recheck kernel vulnerability status, logs and workloads after approved changes | Open: confirmed kernel-reported exposure; root cause unresolved |
| SEC-03 | Proxmox and switch: broad VLAN allowance, unused access ports and untagged VM placement | 04, 05: bridge-vids 2-4094; 15, 16: port 6 untagged in VLAN 10, PVID 10; operator reports ports 2, 6 and 8 unused. Physical connection and unauthorized DHCP access not tested. Bridge PVID 1 and switch port 7 untagged VLAN 1 indicate that a VM without a VLAN tag can join HOME; this is a configuration risk, not a tested bypass | 1×2 / Low | Restrict allowed VLANs to required design and review unused access ports and safer default VM placement after recovery preparation | Verify management connectivity, VLAN membership and isolation; verify unused ports do not provide unauthorized network access and untagged test guests cannot reach HOME or LAB | Open: hardening opportunity; physical access risk conditional on unused port being operational |
| SEC-04 | Lab: no verified disaster recovery | 02; one internal NVMe, external backup disk not yet commissioned; earlier local config backup is not full DR | 2×3 / High | Establish separate backups for guests, host and Pis; define RPO/RTO and retention; plan offline/offsite copy | Perform isolated VM restore and verify configuration recovery, service functionality and measured recovery metrics | Partially remediated (2026-12-21): local USB backups of 3/3 VMs, host and Pi configuration; isolated restore of 1/3 VMs and sample configuration checks. Not met: measured end-to-end recovery metrics, full service recovery. Remaining risk: no offline/offsite copy, Pi backups manual. See [homelab-backup-disaster-recovery](https://github.com/ulfbeck/homelab-backup-disaster-recovery) |
| SEC-05 | Active Linux systems: SSH passwords allowed | 17, 18 and terminal checks; keys also enabled | 2×2 / Medium | Verify key access and recovery, then disable password and unnecessary interactive methods; review Match rules | New key-based session succeeds, password-based authentication rejected, recovery path works | Open: configuration finding |
| SEC-06 | Proxmox: VM firewall enforcement unverified | 03; firewall flags set, actual effective policies not established | 2×2 / Medium | Review datacenter, node and VM firewall configuration and intended east-west flows | Test permitted and prohibited guest traffic; check effective rules | Open: verification gap |
| SEC-07 | rtr-pi / dns-pi: rpcbind | 06, 11; port 111 listening | 1×2 / Low | Review dependencies and exposure; disable if unnecessary | Verify listener removed and required services still work | Open: hardening candidate |
| SEC-08 | rtr-pi / dns-pi: Avahi/mDNS | 06, 11; UDP 5353 and related listeners | 1×2 / Low | Review discovery requirements and disable if unnecessary | Verify listeners and required service functionality | Open: hardening candidate |
| SEC-09 | dns-pi: NTP service | 06; UDP 123 listening | 1×2 / Low | Review time-service requirements and restrict or disable server function if unnecessary | Verify time synchronization and intended NTP exposure | Open: hardening candidate |
| SEC-10 | Pi systems: wildcard service listeners | 06, 11; wildcard bindings observed | 2×2 / Medium | Review interface bindings, IPv4/IPv6 reachability and firewall policies | Test access from authorized and unauthorized segments | Open: exposure not fully verified |
| SEC-11 | dns-pi: Pi-hole component updates | 07a; Core 6.4.3→6.6, Web 6.6→6.6.1, FTL 6.7→6.9 as reported on 11 Dec | 2×2 / Medium | Review release notes, back up configuration, update in maintenance window | Verify component versions, normal DNS and blocking | Open: update need |
| SEC-12 | LAB: DNS filtering bypass | 13; Kali received valid addresses for a blocked domain via external resolvers on UDP/TCP 53 | 2×2 / Medium | Define egress policy; allow approved Pi-hole upstream traffic, deny client external DNS on TCP/UDP 53 | Repeat blocked-domain tests; verify legitimate resolution and upstream connectivity | Open: confirmed bypass for tested flows |
| SEC-13 | Proxmox: direct root password SSH allowed by base configuration | 18; PermitRootLogin yes, PasswordAuthentication yes | 2×3 / High | Validate key access, named administration and recovery; restrict root/password access without breaking required management workflows | Verify effective per-user policy and positive/negative login tests | Open: configuration finding; actual password login not tested |
| SEC-14 | Proxmox: pending package updates | 19; 26 packages including security repository updates | 2×3 / High | Review advisories and package changes; patch after recovery preparation | Verify running kernel, package state, reboot and VM/network functionality | Open: update need |
| SEC-15 | rtr-pi: pending package updates | 15 Dec terminal result: 92 packages including security repository updates | 2×3 / High | Review security updates, back up configuration and patch in controlled window | Verify routing, NAT, DHCP, firewall rules, telemetry and reboot persistence | Open: update need |
| SEC-16 | rtr-pi: potentially unnecessary software | 15 Dec package list: Chromium, camera and multimedia packages | 1×2 / Low | Review installed software and dependencies; remove only unnecessary packages | Verify package removal and all router functions | Open: hardening candidate |
| SEC-17 | dns-pi: pending OS package updates | 15 Dec user-reported APT count: 92 | 2×2 / Medium | Review advisories and patch after configuration backup | Verify package status, DNS, filtering and SSH after reboot | Open: update need |
| SEC-18 | ubuntu-soc-1: pending package updates | 15 Dec user-reported APT count: 25 | 2×2 / Medium | Review advisories and patch | Verify package status, network access and existing services | Open: update need |
| SEC-19 | kali-01: pending package updates | 15 Dec user-reported APT count: 325 | 2×2 / Medium | Review rolling-release changes and patch with recovery option | Verify package status, boot, network and required tools | Open: update need |

## Operational observations

| ID | Observation / evidence | Proposed action and validation | Status |
|---|---|---|---|
| OPS-01 | Kali installation ISO remains attached (03) | Detach when safe; verify boot from virtual disk | Open |
| OPS-02 | AI VM configured with 16 GiB fixed RAM (03) | Review workload profiles and actual memory demand; verify host headroom and AI performance | Open |
| OPS-03 | QEMU Guest Agent configured for all three VMs (03); operation not verified | Test guest agent responses before relying on integration or backup consistency | Open |
| OPS-04 | Repeated EDE 3 / Stale Answer and TTL 0 (09 and DNS tests) | Review cache behavior and upstream health; compare fresh and cached DNS responses | Open; cause unresolved |

## Remediation Planning

Remediation priorities, implementation sequence, dependencies and validation procedures are maintained in the [Remediation Plan](remediation-plan.md). All remediation activities reference the corresponding finding IDs in this register.

## Limitations and closure rules

- Findings reflect assessment dates, not current live state. Package counts total 560 across five active systems and do not equal vulnerability counts; Pi-hole component updates are separate.
- SSH base settings do not prove account-specific access; Kali root setting was transcribed by the operator. AI guest checks are deferred.
- DHCP isolation on every physical port, all guest east-west flows, central logging, and full disaster recovery remain unverified. Earlier firewall tests support only tested flows.
- Risk ratings and sequencing are proposed, not accepted risk decisions. Record owner, target date, implementation evidence, test results and residual risk when each item is handled. No finding is closed by this document.
- Public portfolio version requires review of evidence, identifiers and disclosure of open weaknesses. Keep original screenshots and sensitive operational details private. Do not publish credentials or keys.
