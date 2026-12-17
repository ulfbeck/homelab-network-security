# DNS and DHCP

Baseline: 11–15 December 2026. Historical troubleshooting: 21 October, 23 November and 3–4 December 2026.

## 1. Purpose

I use separate DNS and DHCP services for LAB so that I can manage network settings, observe DNS requests and test DNS filtering without changing the normal HOME network. For the network layout, see [Network architecture](architecture.md).

## 2. DNS design

The Raspberry Pi `dns-pi` runs Pi-hole at `192.168.10.2/24`, with `192.168.10.1` as its default gateway. HOME does not depend on this Pi-hole instance.

```mermaid
flowchart LR
    C[LAB client] -->|DNS TCP or UDP 53| P[Pi-hole]
    P -->|Uncached allowed requests| R[rtr-pi]
    R --> H[HOME router]
    H --> U[Cloudflare upstream DNS]
    P -->|Cached or blocked response| C
```

This diagram shows the intended DNS path, not an enforced restriction on all client DNS traffic. Pi-hole can answer from its cache or blocklist without sending a request upstream.

| Setting | Recorded value |
| --- | --- |
| Pi-hole listening mode | LOCAL |
| Upstream resolvers | 1.1.1.1 and 1.0.0.1 |
| DNS service | pihole-FTL, active |
| DNS ports | TCP and UDP 53 |
| Blocking | Enabled |
| Pi-hole DHCP | Disabled |
| dns-pi OS resolver | 1.1.1.1 |

The operating system resolver and the upstream resolvers used by Pi-hole are separate settings. The presence of a listening socket does not prove that the service is reachable from every network.

Component versions and pending updates are recorded in [System baseline](system-baseline.md) and SEC-11 in the [Security Findings Register](security-findings.md).

## 3. DHCP design

DHCP runs on `rtr-pi` using dnsmasq. Its DNS function is disabled because Pi-hole provides DNS separately. The configuration recorded in `/etc/dnsmasq.d/lab-dhcp.conf` contains:

```ini
interface=eth1
bind-interfaces
port=0
dhcp-range=192.168.10.100,192.168.10.200,255.255.255.0,12h
dhcp-option=3,192.168.10.1
dhcp-option=6,192.168.10.2
```

This configuration is presented as a reference to the recorded settings, not as a new configuration to deploy.

| Setting | Recorded value |
| --- | --- |
| DHCP interface | eth1 (LAB) |
| Server port | UDP 67 |
| Address range | 192.168.10.100–192.168.10.200 |
| Lease duration | 12 hours |
| Default gateway (option 3) | 192.168.10.1 |
| DNS server (option 6) | 192.168.10.2 |

The December inventory recorded an active dnsmasq service, a successful configuration syntax check and leases for `ubuntu-soc-1` (.145) and `kali-01` (.165). These addresses are observed leases, not a guarantee of permanent assignment. The configuration is intended to restrict DHCP to LAB; independent testing of DHCP isolation from HOME and confirmation of the exact loaded configuration remain outstanding.

## 4. Client and DNS filtering checks

The following results are recorded in the baseline. Evidence references are listed in section 8.

| Check | Recorded result |
| --- | --- |
| Ubuntu SOC resolver | Local systemd-resolved stub 127.0.0.53, configured upstream 192.168.10.2 |
| Kali resolver | 192.168.10.2 |
| Normal DNS resolution | example.com resolved on both clients |
| Pi-hole blocklist query | doubleclick.net matched StevenBlack/hosts |
| Query to Pi-hole for doubleclick.net | IPv4 response 0.0.0.0 |
| Direct external DNS from Kali for doubleclick.net | Valid addresses returned via Cloudflare UDP and TCP, and Google UDP |

The local stub address on Ubuntu is not a separate external DNS server. It passes DNS requests to the configured resolver according to systemd-resolved settings.

The external DNS result shows that Pi-hole filtering is not enforced for the tested client traffic (SEC-12). The DHCP DNS option recommends a resolver; it does not prevent a client from choosing another one. The router currently permits general LAB egress, including direct external DNS.

The planned restriction of external TCP/UDP port 53 is owned by the [Remediation Plan](remediation-plan.md). Even that restriction would not automatically block encrypted DNS (DoH or DoT) or connections made directly to an IP address. No DNS enforcement changes were made during the baseline.

## 5. Troubleshooting and service recovery

### DHCP startup failure (3–4 December)

Kali could not be reached via SSH. QEMU Guest Agent showed that its network interface was up but had no IP address. NetworkManager reported a DHCP timeout. On rtr-pi, dnsmasq had failed with `unknown interface eth1`.

The router logs showed that dnsmasq attempted to start at 13:27:45, while eth1 became active at 13:27:56. This supports a startup timing problem; the underlying reason for the delayed link has not been established.

Restarting dnsmasq and reconnecting the Kali interface restored its lease and SSH access. A systemd drop-in was added at `/etc/systemd/system/dnsmasq.service.d/override.conf`:

```ini
[Service]
Restart=on-failure
RestartSec=5s
```

The effective restart settings were checked. During a later reboot, dnsmasq started successfully and DHCP Discover, Offer, Request and Acknowledge (DORA) were observed for Ubuntu SOC. Kali also received a lease acknowledgement. Automatic recovery after an actual service failure has not been demonstrated; the restart policy did not need to intervene during that reboot.

### Stale DNS answers (OPS-04)

Some DNS responses contained `EDE: 3 (Stale Answer)` and a TTL of zero. This means an expired cached answer was returned. Later queries succeeded, but the reason for the recurring stale answers has not been established. A stale response alone does not prove an upstream outage. Further investigation should compare fresh and cached responses and review upstream connectivity and logs.

### Earlier Proxmox DNS issue

On 21 October the HOME router returned SERVFAIL for the Proxmox download hostname while an external resolver returned an answer. On 23 November both resolvers worked and `apt update` completed successfully. The original cause was not established and no resolver change was needed at that time. This issue is separate from LAB Pi-hole filtering.

## 6. Verification commands

These are read-only checks or DNS queries for the recorded environment. They do not change the service configuration.

| System | Command | Purpose |
| --- | --- | --- |
| dns-pi | `systemctl is-active pihole-FTL` | Check DNS service status |
| dns-pi | `sudo ss -tulpn` | Inspect listening services |
| dns-pi | `sudo pihole query doubleclick.net` | Check blocklist membership |
| Ubuntu SOC | `resolvectl status` | Check configured resolver |
| Kali | `cat /etc/resolv.conf` | Check resolver settings |
| LAB client | `dig @192.168.10.2 example.com` | Test normal resolution via Pi-hole |
| LAB client | `dig @192.168.10.2 doubleclick.net` | Test blocking via Pi-hole |
| Kali | `dig @1.1.1.1 doubleclick.net` | Test direct external UDP DNS |
| Kali | `dig +tcp @1.1.1.1 doubleclick.net` | Test direct external TCP DNS |
| rtr-pi | `systemctl is-active dnsmasq` | Check DHCP service status |
| rtr-pi | `sudo dnsmasq --test` | Check configuration syntax |
| rtr-pi | `systemctl show dnsmasq -p Restart -p RestartUSec` | Check effective restart policy |
| rtr-pi | `sudo journalctl -b -u dnsmasq --no-pager` | Inspect DHCP and startup events |

Detailed security test results and evidence are maintained in [Security validation](security-validation.md). A successful syntax check or an active service alone does not prove correct client behavior.

## 7. Limitations and security considerations

DNS filtering is one security control, not a complete network security solution. LAB devices can communicate directly within the same VLAN, and Pi-hole does not control every connection. Both DHCP and DNS depend on individual devices, with no verified failover or full restore capability.

The findings register covers rpcbind (SEC-07), Avahi (SEC-08), NTP (SEC-09), wildcard listeners (SEC-10), Pi-hole updates (SEC-11), DNS bypass (SEC-12) and stale answers (OPS-04). Listening services are not automatically exploitable or reachable from other networks. Findings, risk ratings and remediation steps remain in their respective documents.

## 8. Evidence references

| Evidence ID | Recorded content | Publication |
| --- | --- | --- |
| 06 | dns-pi network and service baseline | Internal evidence (not published) |
| 07a | Pi-hole versions and DNS test | Internal evidence (not published) |
| 07b | Pi-hole service validation | Internal evidence (not published) |
| [08](../assets/screenshots/04-dns-dhcp/08-soc-client-dns-validation.png) | Ubuntu SOC DNS validation | Published |
| 09 | Kali DNS validation | Internal evidence (not published) |
| 10a | Pi-hole blocklist verification | Internal evidence (not published) |
| [10b](../assets/screenshots/04-dns-dhcp/10b-pihole-blocking-validation.png) | Pi-hole blocking test | Published |
| [11](../assets/screenshots/04-dns-dhcp/11-rtr-pi-network-dhcp-baseline.png) | rtr-pi network and DHCP service baseline | Published |
| [12](../assets/screenshots/04-dns-dhcp/12-dhcp-configuration-and-lease-validation.png) | DHCP configuration and lease validation | Published |
| [13](../assets/screenshots/04-dns-dhcp/13-dns-bypass-validation.png) | DNS bypass test results | Published |

Evidence IDs link to reviewed public copies where they are published. Historical DHCP troubleshooting and restart results are based on internal work logs; original evidence has not been independently reviewed for this document. Evidence 13 starts in the middle of the output and does not show the commands. The server and protocol of each answer are visible in the output.

## 9. Related documentation

- [Network architecture](architecture.md)
- [Network segmentation](network-segmentation.md)
- [System baseline](system-baseline.md)
- [Firewall and telemetry](firewall-telemetry.md)
- [Security validation](security-validation.md)
- [Security findings](security-findings.md)
- [Remediation plan](remediation-plan.md)
