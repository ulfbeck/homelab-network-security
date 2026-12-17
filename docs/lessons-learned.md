# Lessons Learned

## 1. Purpose

This document describes what I learned while rebuilding and reviewing my home lab. It covers my work up to the Infrastructure Baseline in December 2026. My goal is to understand how the systems work together, rather than only follow installation instructions.

## 2. Technical lessons

### Network segmentation

I learned how VLAN membership, tagged and untagged traffic, and PVID settings work together. I also worked with a VLAN-aware bridge in Proxmox.

One important lesson is that a firewall cannot protect a network from traffic that does not pass through it. If two devices are in the same VLAN and IP subnet, they can normally communicate without using the router. For example, a new VM without the correct VLAN tag could end up in HOME instead of LAB with my current configuration. This is a risk identified from the configuration, not an incident I have reproduced.

Before starting a new lab VM, I need to check its network settings and then verify its IP address and gateway. This is a manual precaution, not an enforced security control.

See [Network segmentation](network-segmentation.md).

### Routing, NAT, DNS and DHCP

I have a better understanding of the different roles of these services:

- Routing moves packets between IP networks.
- NAT changes network addresses and allows my lab to use the upstream internet connection.
- DHCP provides IP configuration to clients.
- DNS resolves names to IP addresses and other DNS records.

A successful ping to an external IP address does not prove that DNS works. I learned to test IP connectivity and name resolution separately.

I also learned that giving clients the Pi-hole address through DHCP does not force them to use it. The DNS bypass test demonstrated this limitation for conventional DNS traffic. A working DNS filter is not the same as an enforced DNS policy.

See [DNS and DHCP](dns-dhcp.md).

### Firewalls and network monitoring

I worked with nftables and learned the difference between INPUT, FORWARD and OUTPUT. Rule order matters because a matching accept or drop decision can end processing in the chain.

I also learned to distinguish three functions: blocking packets, counting packets and logging packets. A counter can show the volume of matching traffic, while logs provide details about individual events. Limiting the logging rate does not need to limit the number of packets blocked when the drop rule is separate.

Using Nmap, tcpdump and firewall information together gives a better basis for interpreting network tests than relying on a single tool. A filtered port does not mean that the service is disabled, and a small set of successful tests does not prove complete network isolation.

See [Firewall telemetry](firewall-telemetry.md) and [Security validation](security-validation.md) for the recorded tests and evidence limitations.

### SSH and administrative access

I configured SSH aliases, ProxyJump, Ed25519 keys and SSH Agent with guidance. I learned to distinguish a user key, which is used for authentication, from a host key, which helps verify the identity of the server.

Working key-based access does not prove that password authentication is disabled. A changed host key also needs independent verification before it is accepted. My earlier troubleshooting did not fully document this verification, which is something I need to improve.

See [SSH access control](ssh-access-control.md).

### Virtualization and system maintenance

I worked with VM creation, resource allocation, snapshots and QEMU Guest Agent. During troubleshooting, the guest agent provided a way to inspect a VM without a working SSH connection.

I learned to distinguish allocated virtual disk capacity from actual storage usage, and a VM snapshot from a separate backup. A snapshot on the same storage cannot protect against the loss of that storage.

I also learned that refreshing package lists is not the same as installing updates. The number of available package updates is not the number of security vulnerabilities.

See [System baseline](system-baseline.md).

## 3. Troubleshooting and change management

The DHCP incident was a useful example of why I should not assume that the first visible error identifies the faulty component. An SSH connection failed, but the investigation showed that the VM had no IP address and that the DHCP service had failed to start.

By checking the network interface, client logs, server status and systemd logs, I could narrow down the problem. The recorded startup sequence pointed to an interface readiness problem. Restarting the service restored operation, and a systemd restart policy was added. However, the underlying link delay was not fully explained, and automatic recovery from an actual service failure has not been demonstrated.

I learned to separate service recovery, identification of a likely failure mechanism and confirmation of the root cause. These are different outcomes.

I also worked with syntax checks and timed rollback during an earlier firewall change. The later telemetry change did not demonstrate the same rollback procedure. In future, I need to prepare recovery access and rollback before making risky changes, not only after a problem occurs.

## 4. Security validation and documentation

One of the main lessons from this project is that a configured control is not automatically a verified control. I need to define what a control should do, test it and record what actually happened.

During the documentation review, I learned to check whether screenshots show the command as well as its output, whether warnings affect the reliability of a status check, and whether the evidence supports the exact claim being made. Historical notes are useful, but they do not replace original test output when that output is needed to support a result.

I also learned to keep findings, risk assessments, remediation plans and test results separate and link them using IDs. This makes changes easier to track and reduces the risk of conflicting documentation. The [Security validation matrix](security-validation.md), [Security findings register](security-findings.md) and [Remediation plan](remediation-plan.md) serve different purposes.

## 5. Relevance to professional IT security

| Area | How this experience can be applied |
| --- | --- |
| Security engineering | Design network boundaries, review configurations and test security controls. |
| Security operations | Interpret firewall events and investigate unexpected traffic. |
| Incident response | Follow a troubleshooting process, document observations and distinguish recovery from root cause. |
| Vulnerability management | Review update status, investigate findings and plan changes based on risk. |
| Technical GRC | Link requirements, controls, evidence and remaining risks. |
| Change management | Prepare recovery options and verify services after changes. |

These are examples of how the skills can be applied in a professional environment. The lab does not demonstrate production-scale experience or compliance with a security standard. Improvements in administration time or business impact have not been formally measured.

## 6. What I still need to improve

I can explain the main purpose of the technologies used in this project, but I still need practice to configure and troubleshoot them independently.

My current learning priorities are:

- Trace tagged and untagged traffic through switches and virtual bridges, including PVID and native VLAN behavior.
- Practice routing and NAT, and understand how they interact with firewall rules.
- Improve my understanding of DNS caching, TTL and stale responses.
- Understand memory allocation, thin provisioning and storage capacity more clearly.
- Write and troubleshoot firewall rules with less guidance, and prepare safe rollback procedures.
- Improve evidence collection and repeat tests where the original evidence is missing.
- Practice backup and restore, including measuring recovery time and recovery point.

## 7. Next steps

The next technical project is Backup and Disaster Recovery. I need to establish separate backup storage and demonstrate that systems and configurations can be restored before making higher-risk changes or expanding the lab.

The planned security improvements are maintained in the [Remediation plan](remediation-plan.md). The next stage of the lab will also help me develop Windows Server, Active Directory and automation skills.

My aim is to become more independent in building, securing, testing and troubleshooting infrastructure. I want to be able to explain why I chose a control, what the evidence shows and what risks remain.
