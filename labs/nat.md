# NAT — Network Address Translation (Static, Dynamic & PAT)

**Course:** IFT 166 — Introduction to Internet Networking  
**Institution:** Arizona State University  
**Labs Covered:** Lab 24 (NAT), Lab 25 (NAT Dig Deeper)

---

## 🎯 Objective

Configure Static NAT and Dynamic NAT with PAT on Cisco routers, understand how internal IP addresses are mapped to public addresses, and diagnose NAT misconfigurations in a simulated incident response scenario.

---

## 🔧 Tools Used

- Cisco Packet Tracer
- Cisco Router CLI

---

## 📋 Summary of Work

### Static NAT (Lab 24)
Configured a one-to-one mapping between a server's private IP address and a single public IP address, allowing external hosts to reach an internal server via its public address.

**CLI Commands:**
```bash
# Define static NAT mapping
ip nat inside source static 10.255.255.254 129.219.10.242

# Assign interfaces
interface FastEthernet0/0
 ip nat inside

interface Serial0/0
 ip nat outside
```

---

### Dynamic NAT with PAT (Lab 24)
Configured Dynamic NAT with Port Address Translation (PAT/NAT Overload), allowing multiple internal devices to share a single public IP address — each identified by a unique port number.

**CLI Commands:**
```bash
# Define access list of internal addresses
access-list 1 permit 192.168.10.0 0.0.0.255

# Configure NAT overload (PAT)
ip nat inside source list 1 interface Serial0/0 overload

# Verify NAT translations
show ip nat translations
```

**Sample NAT Translation Table:**
```
Pro  Inside global       Inside local        Outside local
tcp  129.219.10.241:1030  192.168.10.2:1030  129.219.10.242:80
tcp  129.219.10.241:1031  192.168.10.3:1031  129.219.10.242:80
```

---

### NAT Incident Response Scenario (Lab 25)
Placed in a simulated "first day as a network intern" scenario where a terminated engineer had sabotaged the NAT configuration. Diagnosed and resolved three faults under pressure:

| # | Problem | Solution |
|---|---|---|
| 1 | Gig0/0/1 interface toggled off | Router → Config → Gig0/0/1 → Port Status → On |
| 2 | Interface in shutdown state | `config t → int gig0/0/1 → no shutdown` |
| 3 | NAT overload applied to inside interface instead of outside | `ip nat inside source list 1 int gig0/0/1 overload` |

---

## 💡 Key Takeaway

NAT is one of the most fundamental technologies in modern networking — it's how billions of private devices share a limited pool of public IP addresses. NAT misconfigurations are a common source of network outages and security gaps. The incident response scenario in Lab 25 directly mirrors real-world troubleshooting under pressure — a skill directly applicable to SOC and network operations roles.

---

[← Back to Portfolio](../README.md)
