# Network Topology

![Network Topology – VLAN Segmentation](../screenshots/17-network-topology-vlan-segmentation-dark.png)

## Goal
Build a homelab that is isolated from the production home network to ensure critical services (e.g., online banking, IPTV) remain stable while enabling security and networking experiments.

---

## Logical Segmentation
Two zones are separated using VLANs:

- **VLAN 1 – Home Network:** `192.168.0.0/24`
- **VLAN 10 – Lab Network:** `192.168.10.0/24`

---

## Physical Topology (High-Level)

```text
                 Internet
                     |
             [ TP-Link Router / Deco ]
             LAN: 192.168.0.1/24
                     |
              VLAN 1 (Home)
                     |
              [ Managed Switch ]
                 |           |
              VLAN 1      VLAN 10
                 |           |
            eth0 (WAN)   eth1 (LAN)
               [ rtr-pi ]
             192.168.0.10
             192.168.10.1
                     |
              VLAN 10 (Lab)
                     |
          -----------------------
          |                     |
     [ dns-pi ]           [ Lab Client ]
   192.168.10.2         DHCP + DNS
```


---

## Roles and Responsibilities

### TP-Link Home Router (Production)
- Provides internet access to the home network
- DHCP and DNS remain on the home router for home clients
- Contains a static route to reach the lab network via `rtr-pi`

### Managed Switch
- Enforces Layer 2 separation via VLANs
- Provides dedicated access ports for home and lab devices

### rtr-pi (Lab Router)
- Routes between VLAN 10 (lab) and VLAN 1 (home uplink)
- Performs NAT for lab clients to reach the internet
- Runs DHCP for the lab network
- Enforces firewall rules (lab → home blocked, lab → internet allowed)

### dns-pi (Pi-hole)
- Provides DNS filtering and visibility for lab clients
- Used only inside VLAN 10 to avoid impacting home services

---

## Switch VLAN Assignment
- rtr-pi `eth0` (WAN) → VLAN 1 (Home), untagged
- rtr-pi `eth1` (LAN) → VLAN 10 (Lab), untagged
- dns-pi → VLAN 10 (Lab), untagged
- Dedicated lab client port → VLAN 10 (Lab), untagged

Each access port uses a PVID matching its VLAN, so untagged traffic from the connected device is placed in the correct VLAN. All other ports remain in VLAN 1 for the production home network.

rtr-pi is the only device with a link in both VLANs, so all traffic between home and lab must pass through it at Layer 3.
