# Firewall Policy (iptables)

## Purpose
The firewall on the lab router (`rtr-pi`) is designed to isolate the lab environment from the production home network, while still allowing controlled internet access and secure management.

The policy is implemented using stateful iptables rules.

---

## High-Level Policy
- Allow lab network → internet
- Block lab network → home network
- Allow established/related traffic back
- Restrict management access (SSH)
- Log denied traffic for visibility and troubleshooting

---

## Default Policy – Known Limitation

The FORWARD chain used the default policy **ACCEPT** (visible in the screenshot below: `Chain FORWARD (policy ACCEPT ...)`).

This means:

- Only traffic that matched an explicit DROP rule was blocked
- Any traffic not matching a rule was forwarded
- Traffic from the home network to the lab network was **not restricted**, since the home router had a static route to the lab network via `rtr-pi` and no rule blocked that direction

The segmentation was therefore enforced in one direction only (lab → home). This is not a least-privilege design. A default-deny policy, where only explicitly allowed flows are forwarded, would have been the correct approach.

---

## Traffic Flow Overview

| Source | Destination | Action | Reason |
|--------|-------------|--------|--------|
| Lab (192.168.10.0/24) | Internet | Allow | Required for testing and updates |
| Lab (192.168.10.0/24) | Home (192.168.0.0/24) | Drop + log | Protect production network |
| Home (192.168.0.0/24) | Lab (192.168.10.0/24) | Not restricted | No rule; default policy ACCEPT |
| Home (192.168.0.0/24) | Router (SSH) | Allow | Management access |
| Lab (192.168.10.0/24) | Router (SSH) | Drop | Prevent lab lateral movement |
| Established flows | Originator | Allow | Stateful firewall behavior |

---

## FORWARD Chain Rules (Order Matters)

The FORWARD chain is evaluated **top to bottom**. Rules are ordered intentionally to ensure correct behavior.

![Firewall FORWARD chain rules](../screenshots/05-firewall-forward-chain.png)

### Rule 1 – Allow established and related connections

```bash
-A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
```

### Rule 2 – Log blocked lab → home traffic

```bash
-A FORWARD -s 192.168.10.0/24 -d 192.168.0.0/24 -m limit --limit 5/min --limit-burst 10 -j LOG --log-prefix "LABB->HEM BLOCK: "
```

The rate limit prevents log flooding if a lab host generates large amounts of blocked traffic.

### Rule 3 – Drop lab → home traffic

```bash
-A FORWARD -s 192.168.10.0/24 -d 192.168.0.0/24 -j DROP
```

### Rule 4 – Allow lab → internet traffic (via WAN interface)

```bash
-A FORWARD -s 192.168.10.0/24 -o eth0 -j ACCEPT
```

Rule 3 must come before Rule 4. Since `eth0` faces the home network, lab → home traffic would otherwise match Rule 4 and be accepted.

---

## INPUT Chain Rules (Router Protection)

Allow SSH from home network:

```bash
-A INPUT -p tcp -s 192.168.0.0/24 --dport 22 -j ACCEPT
```

Drop SSH from lab network:

```bash
-A INPUT -p tcp -s 192.168.10.0/24 --dport 22 -j DROP
```

This prevents lab devices from accessing the router over SSH.

---

## Logging and Verification

Blocked traffic is logged to the kernel log and verified using:

```bash
journalctl -k | grep "LABB->HEM BLOCK"
```

This confirms that the lab → home rules are active and functioning as intended.

---

## Persistence

Firewall rules are made persistent across reboots using `iptables-persistent`.

This ensures the security policy survives restarts and power outages.

---

## Key Learning Outcomes

- Firewall rules are evaluated top-down
- Stateful filtering is critical for functionality
- Logging is essential for validation and troubleshooting
- Persistence is required for production-like stability
- The default policy matters as much as the explicit rules: with policy ACCEPT, anything not explicitly blocked is allowed

The lab → home rules were validated by actively attempting blocked connections from lab clients and verifying both traffic denial and log entries.
