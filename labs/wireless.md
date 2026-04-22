# Wireless Networking — Router, Access Points & WPA2 Security

**Course:** IFT 166 — Introduction to Internet Networking  
**Institution:** Arizona State University  
**Labs Covered:** Lab 28 (Wireless Router), Lab 29 (Access Points), Lab 30 (WAP Challenge)

---

## 🎯 Objective

Configure wireless routers and access points in Cisco Packet Tracer, implement WPA2-AES security, manage DHCP for wireless clients, and design a complete wireless network for a real-world scenario.

---

## 🔧 Tools Used

- Cisco Packet Tracer
- Linksys Wireless Router (simulated)
- WPA2-PSK (AES) encryption
- DHCP configuration via router CLI

---

## 📋 Summary of Work

### Wireless Router Configuration (Lab 28)
Configured a Linksys wireless router through its web management interface:
- Set static WAN configuration
- Configured LAN IP range and DHCP pool
- Enabled **WPA2-Personal with AES encryption**
- Set custom wireless passphrase
- Installed wireless adapter on laptop by swapping hardware modules
- Used `ipconfig /release` and `ipconfig /renew` to force DHCP lease renewal
- Verified wireless connectivity with successful ping

---

### Multi-AP Network (Lab 29)
Built a mixed wired/wireless topology with two access points using unique SSIDs:

| Access Point | SSID | Connected Device |
|---|---|---|
| AP1 | `Beer` | Homer (wireless) |
| AP2 | `Marge` | Bart (wireless) |
| Router Fa0/2 | Wired | Lisa (wired) |

Verified cross-network connectivity — Homer successfully pinged both Bart (wireless) and Lisa (wired) across three separate network segments.

---

### WAP Challenge — ASU Café Network Design (Lab 30)
Acted as **network administrator for ASU**, designing a complete café wireless network from requirements to verified implementation:

**Requirements Met:**
- DHCP server configured with `192.168.0.0/24` network
- Two access points deployed with unique SSIDs
- WPA2-PSK security configured on both APs

| Network | SSID | Password | Users |
|---|---|---|---|
| Student WiFi | `CafeWifi` | `NoFreeWiFi4U!` | Students |
| Staff WiFi | `OfficeWifi` | `NachoWiFi2025!` | Staff/Directors |

- DHCP verified — all wireless clients received correct subnet addresses
- End-to-end ping confirmed between Director's laptop and Student laptop

**Why WPA2-AES was chosen:**
WPA2 with AES provides strong encryption using the Advanced Encryption Standard algorithm, protecting data in transit from interception. PSK (Pre-Shared Key) ensures only authorized users with the passphrase can connect, preventing rogue device access.

---

## 💡 Key Takeaway

Wireless networks are one of the most common attack surfaces in small business environments. Properly configured SSIDs, strong WPA2-AES encryption, and network segmentation between staff and guest networks are foundational security controls. This lab directly mirrors the kind of network design work done when securing small business infrastructure — one of my core professional goals.

---

[← Back to Portfolio](../README.md)
