# Topic 02 — Networking Devices

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.2: Network Appliances & Applications** $\cdot$ **Focus:** Device Functions, Domains & Cybersecurity

---

## 1. ELI5 — What Are Networking Devices?

Imagine your college network:

- Computers need to communicate.
- A **switch** connects computers within a local network.
- A **router** connects your college network to the internet.
- A **firewall** protects the network from unauthorized traffic.
- An **access point** allows wireless devices to connect.

These are **networking devices**. Each performs a specific function to move, convert, extend, or secure traffic across the network.

---

## 2. Important Networking Devices

### 1. Router

![TP-Link Router (Front and Back Ports)](./images/02_router.jpg)

- **Purpose:** Connects different networks and forwards packets using IP addresses.
- **OSI Layer:** Layer 3 (Network)
- **Uses:** IP addresses
- **Function:** Routing
- **Example:** Your home router connects your home LAN to the internet.
- **Remember:** `Router = Connects networks`

---

### 2. Switch

![ZyXEL GS1900-24E 24-Port Layer 2 Switch](./images/02_switch.jpg)

- **Purpose:** Connects multiple devices within a LAN.
- **OSI Layer:** Layer 2 (traditional switch)
- **Uses:** MAC addresses
- **Function:** Frame forwarding
- **Example:** Computers in a computer laboratory connect through a switch.
- **Remember:** `Switch = Connects devices within a LAN`

---

### 3. Hub

![Netgear EN108 8-Port Ethernet Hub](./images/02_hub.jpg)

- **Purpose:** Connects multiple devices and broadcasts incoming signals to all other ports.
- **OSI Layer:** Layer 1 (Physical)
- **Uses:** Electrical signals
- **Function:** Repeats incoming signals
- **Example:** If one computer sends data, the hub repeats it to all connected devices.
- **Remember:** `Hub = Sends everything everywhere`

---

### 4. Firewall

![Palo Alto Networks PA-5550 Hardware Firewall](./images/02_firewall.jpg)

- **Purpose:** Monitors and controls incoming and outgoing network traffic according to security rules.
- **OSI Layer:** Depends on firewall type
- **Uses:** Rules, IP addresses, ports, protocols, and sometimes application data
- **Function:** Traffic filtering
- **Example:** A firewall blocks unauthorized connections to your college server.
- **Remember:** `Firewall = Security gatekeeper`

---

### 5. Modem

![ARRIS DOCSIS 3.1 Cable Modem](./images/02_modem.jpg)

- **Purpose:** Modulates and demodulates signals to communicate over an ISP's transmission system.
- **Function:** Signal conversion
- **Connects:** Customer network to ISP access network
- **Example:** Your ISP provides a modem for your broadband connection.
- **Remember:** `Modem = Modulator + Demodulator`

---

### 6. Wireless Access Point (AP)

![Cisco Ceiling-Mounted Wireless Access Point](./images/02_access_point.jpg)

- **Purpose:** Allows wireless devices to connect to a wired network.
- **OSI Layer:** Primarily Layer 2
- **Technology:** Wi-Fi
- **Function:** Wireless connectivity
- **Example:** Your college Wi-Fi access point connects your phone to the college LAN.
- **Remember:** `AP = Connects wireless devices to a network`

---

### 7. Repeater

![Gigabit Ethernet Repeater](./images/02_repeater.jpg)

- **Purpose:** Regenerates signals to extend transmission distance.
- **OSI Layer:** Layer 1 (Physical)
- **Function:** Signal regeneration
- **Example:** Extending a network signal across a longer physical distance.
- **Remember:** `Repeater = Extends signal distance`

---

### 8. Bridge

![Cabletron NB-25E Ethernet Bridge](./images/02_bridge.jpg)

*Photo credit: Adolfo G. Yagüe (CC BY-NC-SA)*

- **Purpose:** Connects LAN segments and filters traffic using MAC addresses.
- **OSI Layer:** Layer 2 (Data Link)
- **Uses:** MAC addresses
- **Function:** Frame filtering
- **Example:** Connecting two LAN segments while reducing unnecessary traffic between them.
- **Remember:** `Bridge = Connects LAN segments`

---

## 3. Comparison Table — Must Memorize

| Device | OSI Layer | Main Function |
| :--- | :---: | :--- |
| **Router** | 3 | Connects networks |
| **Switch** | 2 | Connects LAN devices |
| **Hub** | 1 | Repeats signals |
| **Firewall** | Varies | Filters traffic |
| **Modem** | Depends on technology | Signal conversion |
| **Access Point** | 2 primarily | Wireless connectivity |
| **Repeater** | 1 | Regenerates signals |
| **Bridge** | 2 | Connects LAN segments |

---

## 4. Important Networking Concepts

### Collision Domain

A **collision domain** is a network segment where simultaneous transmissions can collide.

- **Hub:** All connected devices share **one** collision domain.
- **Traditional switch:** Each switch port has its **own** collision domain.

### Broadcast Domain

A **broadcast domain** is a group of devices that receive a Layer 2 broadcast.

- **Switch:** Normally forwards broadcasts within the same VLAN.
- **Router:** Separates broadcast domains by default.
- **VLANs:** Can divide a switch network into multiple broadcast domains.

> **Exam Trap:**  
> A switch separates **collision domains**, but a normal Layer 2 switch does **not** automatically separate **broadcast domains**.

---

## 5. Real-World Example

Imagine this network:

![Network Infrastructure Diagram](./images/02_network_architecture.jpg)

*Source: [fastwork.id — Pembaharuan Infrastruktur Jaringan](https://fastwork.id/user/msyahrulf/technical-support-14411601)*

Data travels through:

1. **Modem / ISP connection** provides internet access.
2. **Router** forwards packets between networks.
3. **Firewall** checks traffic against security rules.
4. **Switch** forwards frames to the correct LAN device.
5. **Access Point** connects wireless devices.

*(This is a simplified architecture; in home and small-office setups, the modem, router, and firewall may be combined into one physical device.)*

---

## 6. Cybersecurity Interview Connections

Three concepts worth knowing:

- **MAC flooding:** An attack that attempts to overwhelm a switch's MAC address table.
- **IP spoofing:** An attacker falsifies the source IP address in packets.
- **Firewall bypass:** Attempts to get unauthorized traffic past network security controls.

*(These concepts become much easier when studying networking functions, IP addressing, and security architecture.)*

---

## 7. Quick Revision

Remember these eight devices:

- **Router** $\to$ IP $\to$ Layer 3
- **Switch** $\to$ MAC $\to$ Layer 2
- **Hub** $\to$ Broadcast signals $\to$ Layer 1
- **Firewall** $\to$ Traffic filtering
- **Modem** $\to$ Signal conversion
- **Access Point** $\to$ Wi-Fi
- **Repeater** $\to$ Signal regeneration
- **Bridge** $\to$ LAN segments

> **Most Important Exam Distinction:**  
> **Router** separates **broadcast domains**. A **traditional switch** separates **collision domains**.

---

## 8. Active Learning — Test Yourself

**Q1. Which device forwards packets between different networks using IP addresses?**
- [ ] Switch
- [ ] Router
- [ ] Hub
- [ ] Repeater

**Q2. Which device sends incoming signals to all other connected ports?**
- [ ] Router
- [ ] Firewall
- [ ] Hub
- [ ] Bridge

**Q3. Which device primarily connects wireless devices to a wired LAN?**
- [ ] Access Point
- [ ] Modem
- [ ] Bridge
- [ ] Repeater

**Q4. Practical scenario**  
Your college has 30 computers connected to a switch. All computers can communicate with each other, but unauthorized internet traffic must be blocked.

Answer:
1. Which device would you deploy to control internet traffic?
2. Which OSI layer does a traditional switch operate at?
3. Does a normal Layer 2 switch separate broadcast domains automatically?

---

*Next topic: **Topic 03 — Networking Functions** (DHCP, DNS, NAT, VPN, proxy servers, and other important networking functions).*
