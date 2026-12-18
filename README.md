# Packet-tracer-static-routing
4 router network with static routing in Cisco Packet Tracer
# 🌐 4-Router Network with Static Routing | Cisco Packet Tracer

A mini network built in **Cisco Packet Tracer** using four Cisco 2901 routers connected in a chain. All IP addresses are assigned manually and static routing is used so every router can reach every network.

---

## 📌 Project Overview

- **Tool:** Cisco Packet Tracer (version [X.X])
- **Devices:** 4 × Cisco 2901 routers (R0, R1, R2, R3)
- **Links:** GigabitEthernet point-to-point links
- **IP assignment:** Manual (no DHCP)
- **Routing:** Static routing
- **Goal:** Achieve end-to-end connectivity between R0 and R3 and verify packet flow using ping, traceroute and Simulation Mode.

---

## 🗺️ Network Topology

```
R0 ──── R1 ──── R2 ──── R3
```

| Link | Connection |
|------|------------|
| Link 1 | R0 Gig0/0 ↔ R1 Gig0/0 |
| Link 2 | R1 Gig0/1 ↔ R2 Gig0/0 |
| Link 3 | R2 Gig0/1 ↔ R3 Gig0/0 |

![Topology](topology.png)

---

## 🔢 IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Connected To |
|--------|-----------|------------|-------------|--------------|
| R0 | Gig0/0 | 192.168.1.1 | 255.255.255.252 | R1 Gig0/0 |
| R1 | Gig0/0 | 192.168.1.2 | 255.255.255.252 | R0 Gig0/0 |
| R1 | Gig0/1 | 192.168.2.1 | 255.255.255.252 | R2 Gig0/0 |
| R2 | Gig0/0 | 192.168.2.2 | 255.255.255.252 | R1 Gig0/1 |
| R2 | Gig0/1 | 192.168.3.1 | 255.255.255.252 | R3 Gig0/0 |
| R3 | Gig0/0 | 192.168.3.2 | 255.255.255.252 | R2 Gig0/1 |

### Networks

| Network | Between |
|---------|---------|
| 192.168.1.0/30 | R0 – R1 |
| 192.168.2.0/30 | R1 – R2 |
| 192.168.3.0/30 | R2 – R3 |

---

## ⚙️ Configuration

### Interface configuration (example: R0)

```
enable
configure terminal
hostname R0
interface gigabitEthernet 0/0
 ip address 192.168.1.1 255.255.255.252
 no shutdown
exit
```

### Static routes

**R0**
```
ip route 192.168.2.0 255.255.255.252 192.168.1.2
ip route 192.168.3.0 255.255.255.252 192.168.1.2
```

**R1**
```
ip route 192.168.3.0 255.255.255.252 192.168.2.2
```

**R2**
```
ip route 192.168.1.0 255.255.255.252 192.168.2.1
```

**R3**
```
ip route 192.168.1.0 255.255.255.252 192.168.3.1
ip route 192.168.2.0 255.255.255.252 192.168.3.1
```

> Each router only needs static routes for networks that are **not directly connected** to it.

---

## ✅ Verification

```
show ip interface brief
show ip route
ping 192.168.3.2
traceroute 192.168.3.2
```

### Results

- ✔️ All interfaces are up/up
- ✔️ Routing tables show static routes (`S`)
- ✔️ Ping from R0 to R3 (192.168.3.2) is successful
- ✔️ Traceroute shows the path R0 → R1 → R2 → R3
- ✔️ Packet travel verified in Simulation Mode

![Routing Table](show-ip-route.png)
![Ping Output](ping-output.png)

---

## 📁 Repository Files

| File | Description |
|------|-------------|
| `4-router-static-routing.pkt` | Cisco Packet Tracer project file |
| `topology.png` | Network topology screenshot |
| `show-ip-route.png` | Routing table output |
| `ping-output.png` | Successful ping / traceroute output |

---

## ▶️ How to Open the Project

1. Install **Cisco Packet Tracer** (free from Cisco Networking Academy).
2. Download the `.pkt` file from this repository.
3. Open it in Packet Tracer.
4. Switch to **Simulation Mode**, send a packet from R0 to R3, and watch it travel hop by hop through the routers.

---

## 📚 What I Learned

- Planning IP addresses and point-to-point subnets (/30)
- How routers build and use routing tables
- Configuring static routes with the correct next-hop address
- Troubleshooting with ping, traceroute and `show` commands

---

## 🚀 Future Improvements

- Add PCs and LANs to each router
- Implement dynamic routing (RIP / OSPF)
- Add a default route and route summarization
- Configure ACLs and basic security

---

## 👩‍💻 Author

**Unnati Saxena**
🔗 LinkedIn: https://www.linkedin.com/in/saxenaunnati/

⭐ If you found this project useful, please star the repository!
