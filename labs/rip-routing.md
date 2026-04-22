# RIP Routing Protocol — Dynamic Routing via GUI & CLI

**Course:** IFT 166 — Introduction to Internet Networking  
**Institution:** Arizona State University  
**Labs Covered:** Lab 18 (Route Tables), Lab 19 (RIP via GUI), Lab 20 (RIP via CLI)

---

## 🎯 Objective

Understand how routers make forwarding decisions using route tables, configure the RIP dynamic routing protocol on multiple routers via both GUI and command line, and verify inter-network communication.

---

## 🔧 Tools Used

- Cisco Packet Tracer
- Cisco Router CLI (`show ip route`, `router rip`, `network`)

---

## 📋 Summary of Work

### Route Table Analysis (Lab 18)
Accessed a Cisco router CLI and used `show ip route` to inspect directly connected routes. Added a third network to the topology and verified the route table updated to reflect the new network.

**Key CLI Command:**
```bash
show ip route
```

**Sample Route Table Output:**
```
C    192.168.40.0/24 is directly connected, FastEthernet0/0
C    192.168.50.0/24 is directly connected, FastEthernet0/1
C    192.168.60.0/24 is directly connected, FastEthernet1/0
```

---

### RIP Configuration via GUI (Lab 19)
Built a two-router topology connected via serial DCE cable. Demonstrated why a ping between end hosts failed (R1 had no route to R2's network), then configured RIP on both routers to advertise their directly connected networks.

**Why the initial ping failed:**
R1 only knew about its directly connected networks. When it received a packet destined for `192.168.20.0`, it had no route table entry and dropped the packet.

**After RIP configuration:**
```
R    192.168.20.0/24 [120/1] via 192.168.30.2
```
The `R` prefix confirms the route was learned via RIP protocol.

---

### RIP Configuration via CLI (Lab 20)
Repeated the RIP configuration entirely through the Cisco command line — no GUI.

**CLI Commands Used:**
```bash
# Enter global configuration mode
Router> enable
Router# configure terminal

# Enable RIP and advertise networks
Router(config)# router rip
Router(config-router)# network 192.168.50.0
Router(config-router)# network 192.168.60.0

# Save configuration to NVRAM
Router(config)# do write memory
```

---

## 💡 Key Takeaway

Understanding route tables and dynamic routing protocols is essential for network engineers and security professionals alike. SOC analysts use route table knowledge to trace traffic paths during incident investigations, and penetration testers analyze routing configurations to identify lateral movement opportunities across network segments.

---

[← Back to Portfolio](../README.md)
