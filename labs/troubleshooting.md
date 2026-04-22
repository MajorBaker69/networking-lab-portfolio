# Network Troubleshooting — Scenarios & Diagnostic Utilities

**Course:** IFT 166 — Introduction to Internet Networking  
**Institution:** Arizona State University  
**Labs Covered:** Lab 26 (Troubleshooting Utilities), Lab 27 (Troubleshooting Scenario), Labs 13, 21, 31 (Spot the Difference series)

---

## 🎯 Objective

Develop systematic network troubleshooting methodology using industry-standard diagnostic utilities, and diagnose multi-fault network topologies by comparing working and broken configurations.

---

## 🔧 Tools Used

- `ping` — Connectivity testing
- `tracert` — Path tracing and fault isolation
- `ipconfig` / `ipconfig /all` — Host configuration inspection
- `nslookup` — DNS resolution testing
- `arp -a` — ARP table inspection
- Cisco Packet Tracer

---

## 📋 Diagnostic Toolkit

### Command Reference

| Command | Purpose | Key Information Revealed |
|---|---|---|
| `ipconfig` | Basic IP configuration | IP address, subnet mask, default gateway |
| `ipconfig /all` | Full network details | MAC address, DHCP server, DNS server, lease info |
| `ping <IP>` | Test connectivity | Reachability, packet loss, round-trip time |
| `tracert <IP>` | Trace packet path | Identifies exactly where communication fails |
| `nslookup <domain>` | DNS resolution | Resolves domain names to IP addresses |
| `arp -a` | View ARP table | Maps IP addresses to MAC addresses on local network |

---

### Troubleshooting Scenario (Lab 27)
Diagnosed a five-fault multi-router topology and restored full connectivity from Chewbacca to Yoda:

| Fault # | Problem Found | Fix Applied |
|---|---|---|
| 1 | R1 missing static route to 192.168.30.0 | Added static route on R1 |
| 2 | R2 missing static route to 192.168.20.0 | Added static route on R2 |
| 3 | Chewbacca default gateway incorrect | Corrected DG to 192.168.10.1 |
| 4 | R1 IP address misconfigured | Corrected to 192.168.10.1 |
| 5 | R2 missing RIP advertisement for 192.168.10.0 | Added network to RIP config |

---

### Spot the Difference Series (Labs 13, 21, 31)
Three progressive labs comparing working and broken Packet Tracer topologies, identifying configuration errors across IP addressing, subnet masks, default gateways, interface states, and wireless adapters.

**Notable finds:**
- Identified a **6th unrequested fault** in Lab 21 — a completely malformed IP address (`254.71.114`) with wrong subnet mask
- Used `arp -a` in Lab 17 to investigate subnet membership before correcting a misconfigured web server IP

---

## 💡 Key Takeaway

Systematic troubleshooting is one of the most valuable skills in both networking and cybersecurity. The OSI model provides a structured framework — start at Layer 1 (physical) and work up. Each diagnostic command targets a specific layer, allowing methodical isolation of faults rather than random guessing. This same methodology applies directly to incident response in a SOC environment.

---

[← Back to Portfolio](../README.md)
