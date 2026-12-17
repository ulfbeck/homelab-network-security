# System Baseline

**Assessment period:** 11–15 December 2026  
**Scope:** Proxmox, its virtual machines and the two Raspberry Pi infrastructure systems.

## Purpose

I recorded the current hardware, virtual machines, storage and update status before making further changes. This gives me a reference for future maintenance, troubleshooting and recovery. The values in this document describe the assessment period, not the current live state.

## 1. Proxmox host

| Component | Observed configuration |
| --- | --- |
| Hardware | Lenovo ThinkCentre M920q |
| CPU | Intel Core i7-9700, 8 cores and 8 threads |
| Physical RAM | 32 GB (31 GiB reported by Linux) |
| Internal storage | One 1 TB NVMe SSD (931.5 GiB reported) |
| Virtualization platform | Proxmox VE 9.3.1 |
| Base operating system | Debian 13 |
| Running kernel | 7.0.14-32-pve |
| BIOS | M1UKT71A, dated 2023-03-24 |

Intel hardware virtualization is available. The host provides compute and storage for the lab VMs. Its network configuration and management boundary are described in [Architecture](architecture.md).

A follow-up check on 17 December 2026 confirmed that `/etc/network/interfaces.d/` was empty. The physical interface `nic0` and bridge `vmbr0` were active. The wireless interface `wlo1` was down. The configured interface `nic1` was not present in the runtime interface list. Its absence was not investigated further. These terminal checks are internal evidence (not published).

## 2. Memory and storage

The resource measurements below were taken on 11 December. Ubuntu SOC and Kali were running; the AI VM was stopped.

| Memory metric | Observed value |
| --- | --- |
| Total RAM visible to Linux | 31 GiB |
| Available RAM | 25 GiB |
| Configured swap | 8 GiB |
| Swap used | 0 GiB |

| Proxmox storage | Type | Observed capacity and usage |
| --- | --- | --- |
| `local` | Directory storage | Used for files such as installation ISOs |
| `local-lvm` | LVM thin pool | 794.3 GiB capacity; 6.20% used |

Available RAM is an estimate of memory that can be used without swapping, not a guarantee of capacity under future workloads.

LVM thin provisioning allows virtual disks to have a larger logical size than their current physical usage. As guests write data, physical storage consumption can increase. I need to monitor thin-pool usage as the lab grows.

Both storage areas depend on the same physical SSD. They do not provide independent recovery if the disk fails. A separate 5 TB backup disk is available but has not yet been configured or tested.

## 3. Virtual machine inventory

| VM ID | Name | State at assessment | vCPU | RAM | Virtual disk |
| --- | --- | --- | ---: | ---: | ---: |
| 100 | ubuntu-soc-1 | Running | 2 | 4 GiB | 32 GiB |
| 101 | ubuntu-ai-01 | Stopped | 4 | 16 GiB | 100 GiB |
| 102 | kali-01 | Running | 2 | 4 GiB | 40 GiB |

All three VMs use VirtIO networking, `vmbr0`, VLAN tag 10 and `local-lvm` for their virtual disks. The VM firewall flag and QEMU Guest Agent option are enabled in their configurations. No LXC containers were listed.

The firewall flag alone does not demonstrate that effective guest firewall rules are enforced. Guest Agent functionality was tested previously on Kali, but was not revalidated for all guests in this assessment.

Kali has a snapshot reference named `baseline-patched`. Its installation ISO remains attached. The snapshot is a local recovery point, not an independent backup.

The AI VM was inventoried from Proxmox without starting it. Its guest operating system, services and actual memory requirements were not assessed.

## 4. Infrastructure services

| System | Role |
| --- | --- |
| rtr-pi | Routing, nftables firewall, NAT, DHCP and SSH jump host |
| dns-pi | Pi-hole DNS resolution and filtering |
| ubuntu-soc-1 | Linux server for future security monitoring |
| kali-01 | Authorized security testing |
| ubuntu-ai-01 | Separate local AI project |

Detailed network services and authentication settings belong in [DNS and DHCP](dns-dhcp.md), [Firewall and telemetry](firewall-telemetry.md) and [SSH access control](ssh-access-control.md).

## 5. Package update status

On 15 December, package indexes were refreshed and pending updates were counted. No package upgrades were installed during this assessment.

| System | Pending APT package updates |
| --- | ---: |
| Proxmox | 26 |
| rtr-pi | 92 |
| dns-pi | 92 |
| Ubuntu SOC | 25 |
| Kali | 325 |
| **Total** | **560** |

The counts for dns-pi, Ubuntu SOC and Kali were reported during the assessment. These numbers include general package updates and must not be interpreted as a count of security vulnerabilities. Pi-hole component updates are tracked separately. The stopped AI VM is excluded.

## 6. Firmware and CPU security

The CPU security review found that Linux reported Gather Data Sampling (GDS, CVE-2022-40982) as `Vulnerable`.

The active CPU microcode revision was `0x104`, loaded early during boot from revision `0xf4`. The installed Intel microcode package matched the available APT candidate at the time of the check. No explicit GDS mitigation disabling parameter was observed in the kernel command line.

These observations do not establish why the kernel reports the vulnerable state. A newer BIOS or microcode package cannot be assumed to resolve it. Firmware compatibility, CPU applicability and mitigation status need further investigation before a change is made.

See SEC-01 and SEC-02 in the [Security Findings Register](security-findings.md) for risk assessment and closure criteria.

## 7. Verification method

These are the relevant read-only commands for reviewing the baseline. The table is a reference for repeat checks, not a claim that every command was used in exactly this form during the assessment.

| Command on Proxmox | What it shows |
| --- | --- |
| `pveversion` | Proxmox version |
| `lscpu` | CPU information and virtualization capabilities |
| `free -h` | Memory and swap usage |
| `lsblk` | Physical and logical block devices |
| `pvesm status` | Proxmox storage capacity and usage |
| `qm list` | VM inventory and runtime state |
| `qm config 100` | Configuration of an individual VM (repeat for IDs 101 and 102) |
| `pct list` | Container inventory |
| `cat /sys/devices/system/cpu/vulnerabilities/gather_data_sampling` | Kernel-reported GDS status |
| `apt-cache policy intel-microcode` | Installed and candidate microcode package versions |

Package update counts can be refreshed using `apt update` followed by `apt list --upgradable`. The first command refreshes package metadata; it does not install upgrades.

### Evidence references

The linked images are reviewed public copies. Sensitive identifiers were masked where needed.

| Evidence ID | Filename | Subject |
| --- | --- | --- |
| 01 | [`01-proxmox-system-baseline.png`](../assets/screenshots/01-system-baseline/01-proxmox-system-baseline.png) | Hardware and operating system |
| 02 | [`02-proxmox-memory-storage-baseline.png`](../assets/screenshots/01-system-baseline/02-proxmox-memory-storage-baseline.png) | Memory and storage |
| 03 | [`03-proxmox-vm-inventory.png`](../assets/screenshots/01-system-baseline/03-proxmox-vm-inventory.png) | VM configuration and inventory |
| 19 | [`19-proxmox-patch-management-baseline.png`](../assets/screenshots/01-system-baseline/19-proxmox-patch-management-baseline.png) | Host package update status |
| 20 | [`20-proxmox-microcode-vulnerability-baseline.png`](../assets/screenshots/01-system-baseline/20-proxmox-microcode-vulnerability-baseline.png) | Microcode and kernel vulnerability status |
| 21 | [`21-proxmox-active-microcode-validation.png`](../assets/screenshots/01-system-baseline/21-proxmox-active-microcode-validation.png) | Active microcode revision |
| 17 Dec checks | Internal evidence (not published) | `/etc/network/interfaces.d/` contents and runtime interface list |

## 8. Capacity and limitations

The measurements show available memory and storage during the current Linux workload. They do not demonstrate sufficient capacity for Windows Server, Windows 11, Wazuh and the AI VM running together. I will check actual resource usage before adding those workloads.

The single physical host and SSD are important dependencies. Full recovery has not been verified. This baseline does not include performance testing under load, a complete vulnerability scan or guest-level assessment of the AI VM.

Risk ratings, findings and operational observations are maintained in the [Security Findings Register](security-findings.md). The [Remediation Plan](remediation-plan.md) defines the implementation order and verification steps. No remediation is recorded as completed by this baseline.

## Related documentation

- [Architecture](architecture.md)
- [Network segmentation](network-segmentation.md)
- [Security validation](security-validation.md)
- [Lessons learned](lessons-learned.md)
