# Security Validation

## 1. Purpose and scope

I use this document to check whether the security controls in my home lab work as intended. It brings together configuration checks, functional tests and the evidence needed to support their results.

The scope is the Infrastructure Baseline, including historical tests from 26 November and 3–7 December 2026 and the baseline review on 11–15 December 2026. Five active Linux systems were included. The AI VM was inventoried, but guest-level testing was deferred.

The detailed implementation is described in the linked technical documents. Risk ratings and finding status are maintained in the [Security findings register](security-findings.md). Planned changes and their closure tests are maintained in the [Remediation plan](remediation-plan.md).

## 2. How I assess results

For each test, I identify the requirement, expected result, observed result and evidence. I distinguish the outcome of a test from the quality of its evidence.

| Result | Meaning |
| --- | --- |
| Pass (limited scope) | The recorded observation matches the expected result for the tested flow or configuration. |
| Fail | The recorded observation does not meet the security requirement. |
| Partial | Part of the requirement is supported, but further testing is needed. |
| Not tested | No functional result is available for the stated requirement. |

Evidence status is separate: see the evidence index in section 7. Historical notes record earlier work but do not replace original test output. Results are dated observations, not a guarantee of current security.

### Result summary

| Result | Controls |
| --- | ---: |
| Pass (limited scope) | 18 |
| Not tested | 6 |
| Partial | 2 |
| Pass (inventory only) | 2 |
| Fail | 1 |
| Fail (configuration only) | 1 |
| Fail (reported mitigation status) | 1 |
| **Total** | **31** |

6 of the 20 Pass results rely only on historical records whose original output has not been reviewed (NET-03, NET-05, NET-06, DHCP-02, SSH-01, SSH-02). Evidence types: *Functional test* shows how a control behaves; *Configuration* shows a setting or status; *Inventory* records versions, resources or update status; *Historical record* is an earlier result from work notes. A control can have more than one type.

## 3. Network and firewall validation

See [Network segmentation](network-segmentation.md) and [Firewall telemetry](firewall-telemetry.md) for rule details and test methods.

| ID | Requirement and test | Expected result | Recorded observation | Result | Evidence type | Evidence reference / limitation |
| --- | --- | --- | --- | --- | --- | --- |
| NET-01 | Review switch VLAN membership and PVID | HOME and LAB match intended port design | Membership and PVID matched documented design | Pass (limited scope) | Configuration | 15, 16; physical access not tested |
| NET-02 | Review Proxmox bridge and VM VLAN configuration | Active lab guests use VLAN 10 | VM configuration and active bridge membership matched VLAN 10 | Pass (limited scope) | Configuration | 03, 04, 05; does not prove all traffic is isolated |
| NET-03 | Test Kali to router LAB interface with TCP connect scan, 26 Nov | Administrative ports not reachable from LAB | TCP 22, 80 and 443 reported filtered | Pass (limited scope) | Historical record | Historical notes; original output requires review |
| NET-04 | Test Kali to Proxmox with Nmap, 26 Nov and 4–7 Dec | Tested HOME ports filtered | TCP 22 and 8006 filtered in November; 22, 80, 443 and 8006 filtered on 7 December after a router reboot | Pass (limited scope) | Functional test; Historical record | Functional test: 28e (7 Dec, 20:41). November and 4 December results are historical notes; original output not reviewed |
| NET-05 | Observe TCP traffic on router eth1 and eth0, 26 Nov | Test packets arrive on LAB side but do not leave HOME side | Four SYN packets recorded on eth1; none on eth0 in a separate repeat scan | Pass (limited scope) | Historical record | Historical notes; separate captures, not simultaneous; original evidence requires review |
| NET-06 | Test LAB internet access, 23 Nov and 3–4 Dec | External IPv4 destination reachable | Successful ICMP replies recorded | Pass (limited scope) | Historical record | Historical notes; not a test of every internet protocol |
| FW-01 | Review active nftables rules and forwarding settings | Default-drop INPUT/FORWARD, intended allow and block rules, IPv4 forwarding and NAT | Expected configuration recorded | Pass (limited scope) | Configuration | 14 and router baseline; configuration check only |
| FW-02 | Compare drop counter and kernel logs with test traffic, 4–7 Dec | Matching traffic counted and relevant events logged | 7 Dec before reboot: counter at 0, then eight SYN log entries (24) and counter 8 packets / 352 bytes (23) | Pass (limited scope) | Functional test; Historical record | Functional test: 24. 23 has no visible timestamp. Nmap client output for this scan not in the reviewed set. 4 Dec run is a historical note; 14 is a later snapshot |
| FW-03 | Test logging limit with 100 ICMP requests, 7 Dec | All test requests blocked; log volume limited independently | 100 requests, no replies (25); rate-limited log entries with gaps in sequence numbers, and drop counter 108 packets / 8,752 bytes (26) | Pass (limited scope) | Functional test | Functional test: 25, 26. The increase of 100 packets uses 23 as start value (no visible timestamp) and assumes no ruleset reload. Burst behavior and exact log count not shown |
| FW-04 | Repeat selected TCP test after router reboot, 7 Dec | Rules and logging persist and tested ports remain filtered | Reboot at 20:07 (28b); rules with rate-limited logging present (28c); four ports filtered at 20:41 (28e); eight SYN entries from the current boot (28d) | Pass (limited scope) | Functional test; Configuration | Functional test: 28b, 28d, 28e. Configuration: 28a, 28c (no visible timestamps). Drop counter after the scan not captured. Not a full service regression test |
| NET-07 | Test unauthorized access through unused ports and untagged VM placement | No unintended network access | Configuration indicates possible access; no controlled functional test performed | Not tested | Configuration | 04, 05, 15, 16; SEC-03 |
| NET-08 | Test guest-to-guest isolation | Only intended east-west traffic allowed | VM firewall flags observed; effective policy and traffic tests not established | Not tested | Configuration | 03; SEC-06 |

## 4. DNS and DHCP validation

See [DNS and DHCP](dns-dhcp.md) for configuration, troubleshooting and the DNS bypass test details.

| ID | Requirement and test | Expected result | Recorded observation | Result | Evidence type | Evidence reference / limitation |
| --- | --- | --- | --- | --- | --- | --- |
| DNS-01 | Review resolver settings and query from Ubuntu SOC and Kali | Clients use Pi-hole and resolve allowed names | Pi-hole resolver configured; successful DNS responses recorded | Pass (limited scope) | Functional test; Configuration | 07b, 08, 09; does not establish forced DNS use |
| DNS-02 | Check blocklist and query a blocked domain through Pi-hole | Listed test domain returns a blocked response | doubleclick.net listed and returned 0.0.0.0; allowed domain resolved | Pass (limited scope) | Functional test; Configuration | 10a, 10b; functional result is primary evidence; 07b supports status |
| DNS-03 | Query blocked domain directly through external resolvers from Kali | Clients cannot bypass intended DNS filtering with conventional DNS | Valid addresses returned via Cloudflare UDP/TCP 53 and Google UDP 53 | Fail | Functional test | 13 and internal records; commands not visible in 13; SEC-12 |
| DHCP-01 | Review dnsmasq configuration, syntax, leases and client settings | LAB clients receive intended address, gateway and resolver | Expected configuration and SOC/Kali leases recorded | Pass (limited scope) | Configuration; Functional test | 08, 09, 11, 12 and internal records |
| DHCP-02 | Review service and leases after router restart, 3–4 Dec | DHCP starts and clients obtain leases | Service started and client leases recorded | Pass (limited scope) | Historical record | Historical notes; original logs require review |
| DHCP-03 | Verify automatic recovery after a real dnsmasq start failure | Service restarts and DHCP becomes available | Restart policy configured; actual automatic recovery not demonstrated | Not tested | Configuration; Historical record | Historical configuration checks; normal reboot is not a failure test |
| DHCP-04 | Test DHCP isolation from HOME | LAB DHCP does not serve HOME clients | Interface restriction configured; separate isolation test not performed | Not tested | Configuration | 12; configuration only |

The warning in evidence item 07a limits its value for the blocking status. I use it for version information rather than proof of active filtering. A blocked response for one domain does not establish coverage of every domain or prevent DNS bypass.

## 5. Administrative access validation

See [SSH access control](ssh-access-control.md) for the administration design, authentication configuration and host identity handling.

| ID | Requirement and test | Expected result | Recorded observation | Result | Evidence type | Evidence reference / limitation |
| --- | --- | --- | --- | --- | --- | --- |
| SSH-01 | Connect from Windows to five active systems using SSH keys, 3–4 Dec | Authorized key access works | Five sessions recorded as successful without server passwords | Pass (limited scope) | Historical record | Historical notes; original session output requires review; AI excluded |
| SSH-02 | Connect to LAB systems through ProxyJump and repeat after reboot | Authorized administration works without general routed HOME-to-LAB access | Successful connections recorded | Pass (limited scope) | Historical record | Historical notes; not an exhaustive direct-access test |
| SSH-03 | Review SSH server base settings | Key authentication enabled | Public-key authentication enabled in recorded settings | Pass (limited scope) | Configuration | 17, 18 and other terminal checks |
| SSH-04 | Assess password and root authentication policy | Administrative access restricted according to intended future hardening policy | Password authentication remains enabled; Proxmox base configuration allows root login | Fail (configuration only) | Configuration | 17, 18 and internal checks; actual password login and Match exceptions not tested; SEC-05, SEC-13 |
| SSH-05 | Independently verify changed server host keys | Server identity confirmed before accepting changed key | Earlier host-key replacement not supported by a documented independent fingerprint check | Partial | Historical record | Historical notes; see SSH document |

## 6. Platform and recovery validation

See [System baseline](system-baseline.md) for the inventory and dated resource and package measurements.

| ID | Requirement and test | Expected result | Recorded observation | Result | Evidence type | Evidence reference / limitation |
| --- | --- | --- | --- | --- | --- | --- |
| SYS-01 | Inventory host, resources, storage and guests | Hardware and guest configuration documented | Host and three VMs inventoried | Pass (limited scope) | Inventory | 01–03; point-in-time measurements |
| SYS-02 | Review package update status | Update needs identified for active systems | Pending updates recorded across five systems | Pass (inventory only) | Inventory | 19 and 15 Dec notes; not proof of patch compliance; SEC-14, SEC-15, SEC-17–19 |
| SYS-03 | Check kernel GDS status and microcode | CPU mitigation status established and exposure addressed | Kernel reported Vulnerable; microcode revision recorded | Fail (reported mitigation status) | Inventory | 20, 21; cause unresolved; SEC-02 |
| SYS-04 | Check Pi-hole version status | Update needs identified | Component updates recorded | Pass (inventory only) | Inventory | 07a; SEC-11 remains open |
| SYS-05 | Review VM guest agent operation | Agent responds when required | Enabled in configuration; Kali agent worked in earlier tests, current coverage not established | Partial | Configuration; Historical record | 03 and historical notes; OPS-03 |
| REC-01 | Restore a backup to an isolated environment | Data and required services recovered from separate storage | No verified full restore | Not tested | None | SEC-04. Result reflects this baseline. A later isolated restore test (December 2026) is documented in [homelab-backup-disaster-recovery](https://github.com/ulfbeck/homelab-backup-disaster-recovery) |
| MON-01 | Verify central security log collection and detection | Relevant events reach a central platform and are actionable | Local firewall telemetry recorded; no verified central collection or detection | Not tested | None | See firewall telemetry and future SOC work |

## 7. Evidence index

Evidence IDs in the tables above refer to this index. Published images are reviewed copies; account names, MAC addresses, IPv6 link-local addresses, DHCP client IDs and hardware identifiers were masked where needed. Original screenshots remain private.

| Evidence | Type | Publication | Note |
| --- | --- | --- | --- |
| [01](../assets/screenshots/01-system-baseline/01-proxmox-system-baseline.png) | Inventory | Published |  |
| [02](../assets/screenshots/01-system-baseline/02-proxmox-memory-storage-baseline.png) | Inventory | Published |  |
| [03](../assets/screenshots/01-system-baseline/03-proxmox-vm-inventory.png) | Configuration | Published |  |
| [04](../assets/screenshots/02-network-architecture/04-proxmox-network-configuration.png) | Configuration | Published |  |
| [05](../assets/screenshots/02-network-architecture/05-proxmox-vlan-membership.png) | Configuration | Published |  |
| 06 | Configuration | Internal evidence (not published) |  |
| 07a | Inventory | Internal evidence (not published) | Versions only; status shown without sudo |
| 07b | Configuration | Internal evidence (not published) |  |
| [08](../assets/screenshots/04-dns-dhcp/08-soc-client-dns-validation.png) | Functional test | Published |  |
| 09 | Functional test | Internal evidence (not published) |  |
| 10a | Configuration | Internal evidence (not published) |  |
| [10b](../assets/screenshots/04-dns-dhcp/10b-pihole-blocking-validation.png) | Functional test | Published |  |
| [11](../assets/screenshots/04-dns-dhcp/11-rtr-pi-network-dhcp-baseline.png) | Configuration | Published |  |
| [12](../assets/screenshots/04-dns-dhcp/12-dhcp-configuration-and-lease-validation.png) | Configuration | Published |  |
| [13](../assets/screenshots/04-dns-dhcp/13-dns-bypass-validation.png) | Functional test | Published | Commands not visible |
| [14](../assets/screenshots/06-firewall-telemetry/14-router-firewall-and-nat-baseline.png) | Configuration | Published | Commands not visible |
| [15](../assets/screenshots/03-vlan-segmentation/15-switch-vlan-membership.png) | Configuration | Published |  |
| [16](../assets/screenshots/03-vlan-segmentation/16-switch-pvid-configuration.png) | Configuration | Published |  |
| [17](../assets/screenshots/05-ssh-hardening/17-rtr-pi-ssh-authentication-baseline.png) | Configuration | Published |  |
| [18](../assets/screenshots/05-ssh-hardening/18-proxmox-ssh-authentication-baseline.png) | Configuration | Published |  |
| [19](../assets/screenshots/01-system-baseline/19-proxmox-patch-management-baseline.png) | Inventory | Published |  |
| [20](../assets/screenshots/01-system-baseline/20-proxmox-microcode-vulnerability-baseline.png) | Inventory | Published |  |
| [21](../assets/screenshots/01-system-baseline/21-proxmox-active-microcode-validation.png) | Inventory | Published |  |
| [23](../assets/screenshots/06-firewall-telemetry/23-firewall-drop-counter-baseline.png) | Functional test | Published | No visible timestamp |
| [24](../assets/screenshots/06-firewall-telemetry/24-firewall-tcp-syn-logging.png) | Functional test | Published |  |
| [25](../assets/screenshots/06-firewall-telemetry/25-icmp-load-test.png) | Functional test | Published | No visible timestamp |
| [26](../assets/screenshots/06-firewall-telemetry/26-icmp-rate-limit-logging-and-counter.png) | Functional test | Published |  |
| 28a | Configuration | Internal evidence (not published) | No visible timestamp |
| [28b](../assets/screenshots/06-firewall-telemetry/28b-router-reboot-validation.png) | Functional test | Published |  |
| 28c | Configuration | Internal evidence (not published) | No visible timestamp; overlaps 28d |
| [28d](../assets/screenshots/06-firewall-telemetry/28d-tcp-syn-logging-after-reboot.png) | Functional test | Published |  |
| [28e](../assets/screenshots/06-firewall-telemetry/28e-nmap-scan-after-reboot.png) | Functional test | Published |  |

Results based only on internal work notes are not listed here: the 26 November scans and packet captures, the 4 December scan, and the 3–4 December SSH and DHCP work. These remain historical records until they are reviewed or repeated.

No new tests were run for this document. A passing configuration check is not equivalent to a passing functional test or a closed security finding.

## 8. Conclusion

The recorded tests support the intended separation of HOME and LAB for selected flows, basic DNS and DHCP operation, local firewall telemetry and key-based administration. The DNS bypass test demonstrates that working filtering is not the same as enforced filtering. The remaining gaps include secure VM placement, east-west isolation, administrative hardening, central monitoring and verified recovery.

The next implementation steps and their required closure tests are defined in the [Remediation plan](remediation-plan.md). This validation matrix is not a claim of full security or compliance.
