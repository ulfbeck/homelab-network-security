# Troubleshooting Log

This document collects the main problems encountered while building the lab, how they were diagnosed and what was learned. The cases are in roughly chronological order.

---

## 1. DHCP server on rtr-pi would not start

**Symptom**

`isc-dhcp-server` went to status `failed`. The configuration file had no syntax errors.

**Diagnosis**

`journalctl` showed:

```text
No subnet declaration for eth1 (192.168.10.1)
Not configured to listen on any interfaces
```

Two separate causes were found:

- The default `/etc/dhcp/dhcpd.conf` only contained example configuration. No subnet block matched the LAN network.
- When no cable was connected, `eth1` reported `NO-CARRIER`. `systemd-networkd` then assigns no IP address, so the interface had no IPv4 address when the DHCP server started.

**Fix**

- Replaced `dhcpd.conf` with a subnet block for `192.168.10.0/24`
- Restricted the DHCP server to the LAN interface in `/etc/default/isc-dhcp-server`:

```text
INTERFACESv4="eth1"
INTERFACESv6=""
```

- Configured a static address on `eth1` via `systemd-networkd` with:

```ini
ConfigureWithoutCarrier=yes
```

This lets the interface keep `192.168.10.1/24` even without a physical link.

**Lesson**

A service that "won't start" is often a logical mismatch, not a syntax error. A DHCP server needs an interface with an IP address and a subnet declaration that matches it. The logs showed the cause directly.

DHCP for the lab was later moved to `dnsmasq` (see README).

---

## 2. NAT and forwarding lost after reboot

**Symptom**

After a reboot, lab clients could reach rtr-pi but not the internet.

**Cause**

IP forwarding and the iptables NAT/FORWARD rules had only been applied at runtime.

**Fix**

- IP forwarding made permanent via `/etc/sysctl.d/`
- iptables rules saved with `iptables-persistent` (`netfilter-persistent save`)

**Lesson**

There is a difference between active and saved configuration. Every change must be made persistent and verified after a reboot.

---

## 3. Network instability when connecting dns-pi

**Symptom**

Intermittent connectivity and unpredictable behavior in the network.

**Cause**

dns-pi was connected to the switch before the VLAN configuration was finished. Several network roles therefore shared the same broadcast domain, which caused ARP and routing confusion.

**Fix**

1. Disconnected dns-pi
2. Finished the VLAN membership and PVID configuration on the switch
3. Reconnected dns-pi to a port in VLAN 10

**Lesson**

Configure VLANs before connecting devices that belong to different networks. A router must never have two links in the same VLAN.

---

## 4. dns-pi lost its network configuration

**Symptom**

- SSH to dns-pi intermittently failed with `No route to host`
- The interface was UP but had no IPv4 address
- `.network` files were empty even though they had been saved
- Interface names varied between `eth0` and `end0`

**Cause**

The network configuration was changed over SSH. When `systemd-networkd` was restarted, the DHCP address was released before the static address was active, and the SSH session died before the changes were written to disk. The `.network` file also matched the wrong interface name after a reinstall.

**Fix**

After several overlapping problems, the OS was reinstalled to get back to a known state. The configuration was then redone in a fixed order:

1. Verify physical link and DHCP
2. Confirm SSH access
3. Create the static network configuration
4. Switch from NetworkManager to `systemd-networkd`
5. Verify IP, routing and SSH again
6. Only then install services (Pi-hole)

**Lesson**

Never change network configuration over SSH without a fallback. Reinstalling to reach a known good state can be a deliberate troubleshooting decision.

---

## 5. Home client could not reach dns-pi

**Symptom**

A client in the home network (`192.168.0.0/24`) with DNS manually set to `192.168.10.2` lost all connectivity. `ping 192.168.10.2` timed out.

**Cause**

The client sends traffic for other subnets to its default gateway, the TP-Link router. The TP-Link router had no route to `192.168.10.0/24`, so the traffic never reached rtr-pi.

This was a routing problem, not a DNS problem.

**Fix**

Added a static route in the TP-Link router:

| Destination | Mask | Next hop |
|-------------|------|----------|
| 192.168.10.0 | 255.255.255.0 | 192.168.0.10 (rtr-pi WAN) |

**Lesson**

A switch does not route. Reaching a different subnet requires a route in the gateway. Verify routing before troubleshooting DNS, so that the two fault sources are not mixed up.

Note: this route also made the lab reachable from the home network. See the known limitation in [Firewall Policy](firewall-policy.md).

---

## 6. Pi-hole did not answer routed clients

**Symptom**

`ping 192.168.10.2` and `ping 8.8.8.8` worked from the client, but `nslookup google.com` timed out. `dig google.com @127.0.0.1` worked locally on dns-pi.

**Cause**

Pi-hole was set to **Allow only local requests**, which only answers clients at most one hop away. Clients behind a router are refused.

**Fix**

Changed the setting to **Respond only on interface eth0**, which accepts queries from routed networks.

**Lesson**

"Local requests" does not mean "everything in my network". A service can work locally and still refuse remote clients.

---

## 7. Pi-hole broke banking and IPTV in the home network

**Symptom**

After pointing the TP-Link DHCP DNS setting at Pi-hole (`192.168.10.2`):

- BankID / online banking login failed in the browser
- The IPTV box reported network errors

**Cause**

The whole home network was now using Pi-hole. Banking and IPTV depend heavily on DNS (CDN, authentication, geo checks, anti-fraud), and the Pi-hole logs showed blocked or failed queries from home clients.

**Fix**

- Restored the TP-Link DHCP DNS setting to the default
- Restarted the router so all clients received new leases
- Kept Pi-hole for the lab only

**Lesson**

DNS is controlled by DHCP, not by routing. A static route does not change which DNS server clients use. Test services like Pi-hole in an isolated network, not in production. This led to the design with a separate DHCP server for the lab on rtr-pi.

---

## 8. Firewall block rule had no effect

**Symptom**

Traffic from the lab to the home network was not blocked as intended, despite a DROP rule.

**Cause**

iptables evaluates rules top-down, and the first matching rule decides. A broad ACCEPT rule placed before the DROP rule matched first.

**Fix**

Flushed the FORWARD chain and added the rules in the correct order: established/related, log, drop lab → home, then allow lab → internet. Packet counters (`iptables -L -v -n`) were used to confirm which rules matched.

**Lesson**

Rule order is part of the security policy. Packet counters show whether a rule actually matches traffic.
