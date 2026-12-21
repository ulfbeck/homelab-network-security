# Remediation Plan

**Project:** homelab-network-security  
**Planning date:** 2026-12-15  
**Status:** Proposed; phases 1A and 1B executed within limited scope (see execution table), all other tasks planned

## Scope and ownership

The [Security Findings Register](security-findings.md) is the authoritative source for finding descriptions, evidence, risk ratings, closure status and residual risk. This plan owns implementation order, dependencies, scheduling and execution records. The proposed owner for all tasks is the lab operator. Target dates are not yet agreed; phases below define relative scheduling, not deadlines.

## Implementation sequence

| Phase / task | Finding IDs | Implementation and dependencies | Validation / acceptance test |
|---|---|---|---|
| 1A — Recovery design | SEC-04 | Define scope, RPO/RTO and retention; identify the external 5 TB disk before any destructive operation; check capacity and existing contents | Confirm disk identity and approved recovery objectives |
| 1B — Backup and restore | SEC-04, OPS-03 (verification) | Prepare separate guest backups, host and Pi configuration backups; check guest-agent availability; document recovery steps and offline/offsite options | Restore a VM under a separate ID with isolated networking; verify boot, services and data; test configuration recovery safely and record actual recovery time and recovery point |
| 2A — Administrative access | SEC-13, SEC-05 | After recovery preparation, establish and test named administration and key access; inspect effective SSH policy including Match rules; retain working console access and existing session; change one system at a time | Validate SSH configuration before reload; test new authorized key session, denied password and disallowed root access according to approved policy; test recovery access and Proxmox management workflows |
| 2B — Critical system patching | SEC-14, SEC-15 | Review advisories and proposed package changes; patch Proxmox and router in separate maintenance windows with recovery options | Check running kernel, package state, VM boot, routing, NAT, DHCP, firewall rules and log counters as applicable; verify after reboot |
| 3A — Firmware and CPU protection | SEC-01, SEC-02 | Verify Lenovo model compatibility, current vendor release and Intel CPU-specific guidance; prepare firmware recovery and stable power; update only approved components; do not assume BIOS update fixes GDS | Check BIOS version, active microcode, kernel GDS status, logs, VM operation and workload compatibility; reassess residual risk |
| 3B — Remaining patching | SEC-11, SEC-17, SEC-18, SEC-19 | Back up configurations; review OS and Pi-hole releases; update one system at a time; review Kali rolling-release changes before applying | Verify package/component versions, boot, SSH, network and required services; for Pi-hole test normal DNS and blocked-domain response |
| 4A — DNS egress | SEC-12 | Define approved upstream destinations; preserve Pi-hole access; place client external DNS restrictions before broad LAB egress allowance | Repeat Kali tests to external resolvers on UDP/TCP 53; verify allowed DNS and Pi-hole upstream traffic, web access and LAB-to-HOME isolation |
| 4B — VM firewall and exposure | SEC-06, SEC-10 | Inspect effective Proxmox and guest policies, service bindings and reachable interfaces; define intended flows before changing rules | Test permitted and prohibited east-west and inter-segment traffic; verify IPv4/IPv6 exposure where applicable |
| 5A — VLAN and switch port hardening | SEC-03 | Review VLAN requirements; restrict unused VLANs; evaluate moving Proxmox management to a tagged VLAN and assigning untagged guest traffic to an isolated unused VLAN with no gateway or DHCP; review bridge and switch ingress settings together, check console access and rollback before any migration; until then check VLAN tag 10 before starting new LAB VMs; verify physical link status and intended use of ports 2, 6 and 8; disable unused ports where supported, or use a dedicated isolated VLAN with no gateway or DHCP and appropriate ingress restrictions; preserve console access | Verify VLAN membership, management access and isolation; test that disabled or isolated ports cannot obtain HOME/LAB DHCP settings or reach HOME/LAB services, including with a static IP and tagged traffic where applicable; after any native VLAN redesign, use an isolated test guest without a VLAN tag to verify that it cannot obtain HOME/LAB DHCP settings or reach those networks even with static addressing; verify tagged LAB guests and management still work |
| 5B — Operational improvements | OPS-01, OPS-02, OPS-03 (completion), OPS-04 | Detach unused Kali ISO; review AI resource profiles; complete guest-agent checks; investigate stale DNS responses | Verify boot, memory headroom, agent operation and fresh/cached DNS behavior |
| 5C — Service and package hardening | SEC-07, SEC-08, SEC-09, SEC-16 | Review package and service dependencies; remove or disable unnecessary functions only when justified; change one system at a time; preserve console access | Verify listeners, time synchronization, DHCP, routing and DNS |

## Change control and execution

Phases 1A and 1B were executed in December 2026; all other tasks are planned, not started. Before each change: confirm current evidence, review dependencies and advisories, agree an owner and target date, identify rollback/recovery options, and record expected results. Apply one bounded change at a time. Stop if management access, network isolation or required services fail; recover using the approved procedure before continuing. Urgent verified exposure may justify reprioritization rather than waiting for the entire plan.

| Task | Owner | Target / actual date | Change reference | Validation evidence | Execution status |
|---|---|---|---|---|---|
| 1A | Lab operator | — / 2026-12-18–21 | [homelab-backup-disaster-recovery](https://github.com/ulfbeck/homelab-backup-disaster-recovery) | Disk identified read-only before formatting; RPO/RTO targets and retention defined | Completed |
| 1B | Lab operator | — / 2026-12-18–21 | [homelab-backup-disaster-recovery](https://github.com/ulfbeck/homelab-backup-disaster-recovery) | 3/3 VMs backed up; 1/3 restored in isolation; host and Pi configuration sample-tested; recovery time and point not measured end to end; no offline/offsite copy | Partially completed |
| 2A–5C | Lab operator (proposed) | TBD / — | — | — | Planned; expand into individual rows before execution |

After validation, update the corresponding finding in the register with closure evidence and assessed residual risk. A successful test VM restore alone does not establish full disaster recovery or 3-2-1 compliance. Conventional DNS restrictions do not eliminate encrypted DNS, direct-IP access or same-segment bypass. AI guest-level assessment remains deferred and must be completed before relying on its security posture.
