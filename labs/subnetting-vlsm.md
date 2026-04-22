# Subnetting & VLSM — Classless Subnetting and Variable Length Subnet Masking

**Course:** IFT 166 — Introduction to Internet Networking  
**Institution:** Arizona State University  
**Labs Covered:** Lab 10 (Classless Subnetting), Lab 11 (VLSM Design), Lab 12 (VLSM Configuration)

---

## 🎯 Objective

Master classless subnetting using CIDR notation, design optimal subnet schemes using Variable Length Subnet Masking (VLSM), and implement designs in Cisco Packet Tracer.

---

## 🔧 Tools Used

- Cisco Packet Tracer
- Manual subnet calculation

---

## 📋 Key Concepts Demonstrated

### Classless Subnetting (CIDR)
Solved 20 subnetting problems covering:
- Converting between CIDR notation and dotted decimal (e.g. `/26` ↔ `255.255.255.192`)
- Calculating network address, broadcast address, and valid host ranges
- Identifying optimal subnet masks for given host requirements
- Working with subnet masks smaller than /24

**Sample Problems Solved:**

| Problem | Answer |
|---|---|
| `/` notation for `255.255.255.192` | `/26` |
| First valid host on `172.29.17.104/26` | `172.29.17.65` |
| Last valid host on `192.168.88.64/27` | `192.168.88.94` |
| Broadcast address of `172.23.78.0/25` | `172.23.78.127` |
| Optimal mask for 75 hosts | `/25` (126 usable hosts) |

---

### VLSM Design
Designed a multi-department network using VLSM — allocating subnet sizes from largest to smallest to minimize IP address waste.

**Sample VLSM Design (66.66.66.0 network):**

| Department | Hosts Needed | Subnet Mask | Subnet Address | Broadcast |
|---|---|---|---|---|
| R&D | 100 | /25 | 66.66.66.0 | 66.66.66.127 |
| Management | 25 | /27 | 66.66.66.128 | 66.66.66.159 |
| Bookkeeping | 12 | /28 | 66.66.66.160 | 66.66.66.175 |
| Reception | 5 | /29 | 66.66.66.176 | 66.66.66.183 |
| Marketing | 2 | /30 | 66.66.66.184 | 66.66.66.187 |

---

### VLSM Configuration
Implemented the VLSM design in Cisco Packet Tracer — connecting host devices to correct subnets, configuring IP addresses, subnet masks, and default gateways, then verifying connectivity with ping.

---

## 💡 Key Takeaway

Subnetting is the mathematical foundation of all IP networking and a core topic on CompTIA Network+, Security+, and CCNA certifications. VLSM design is used in real enterprise networks to efficiently allocate IP space across departments while maintaining logical network segmentation — a key security practice.

---

[← Back to Portfolio](../README.md)
