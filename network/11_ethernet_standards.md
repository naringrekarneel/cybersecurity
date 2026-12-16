# Topic 11 — Ethernet Standards

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.5: Transmission Media & Physical Layer** $\cdot$ **Focus:** Physical + Data Link Layer

Ethernet is everywhere—college computer labs, offices, data centers, gaming PCs, and home networks. The key question: **How do computers communicate using Ethernet cables, and what determines their network speed?**

---

## 1. ELI5 — What Is Ethernet?

Imagine connecting two computers using a cable. Instead of communicating through radio waves like Wi-Fi, they exchange data through a wired connection.

**Ethernet** is a family of networking technologies used primarily in wired Local Area Networks (LANs). It defines:
- Data transmission
- Frame formats
- Physical connections
- Network speeds
- Cabling requirements

Ethernet is standardized by IEEE under the **`802.3`** family.

![Wired Ethernet LAN Connected via Switch and Router](./images/11_ethernet_switches.jpg)

*Source: [Advanced Network Switches (Compton)](https://compton.in/switching.html)*

> **Remember:**  
> - **Ethernet** = `IEEE 802.3`  
> - **Wi-Fi** = `IEEE 802.11`

---

## 2. Ethernet Standards and Speeds

> **Exam Note:** This is one of the most important sections for exams.

| Ethernet Type | Standard | Speed |
| :--- | :--- | :---: |
| **Ethernet** | `10BASE-T` | `10 Mbps` |
| **Fast Ethernet** | `100BASE-TX` | `100 Mbps` |
| **Gigabit Ethernet** | `1000BASE-T` | `1 Gbps` |
| **2.5 Gigabit Ethernet** | `2.5GBASE-T` | `2.5 Gbps` |
| **5 Gigabit Ethernet** | `5GBASE-T` | `5 Gbps` |
| **10 Gigabit Ethernet** | `10GBASE-T` | `10 Gbps` |
| **40 Gigabit Ethernet** | `40GBASE-SR4` | `40 Gbps` |
| **100 Gigabit Ethernet** | `100GBASE-SR4` | `100 Gbps` |

![Ethernet Speed Evolution Diagram](./images/11_ethernet_standards.jpg)

*Source: [What Is Ethernet? (GeeksforGeeks)](https://www.geeksforgeeks.org/computer-networks/what-is-ethernet/)*

### Understand the Names

- **`1000BASE-T`:**
  - `1000` = `1000 Mbps` (`1 Gbps`)
  - `BASE` = Baseband transmission
  - `T` = Twisted-pair copper cabling
- **`10GBASE-SR`:**
  - `10G` = `10 Gigabits per second`
  - `BASE` = Baseband transmission
  - `SR` = Short Reach optical fiber

### Common Abbreviations

| Abbreviation | Meaning |
| :---: | :--- |
| **`T`** | Twisted-pair copper |
| **`SX`** | Short-wavelength fiber |
| **`LX`** | Long-wavelength fiber |
| **`SR`** | Short Reach |
| **`LR`** | Long Reach |
| **`ER`** | Extended Reach |
| **`CR`** | Copper cable, commonly twinax |

> **Exam Tip:** `10BASE-T`, `100BASE-TX`, and `1000BASE-T` are especially important.

---

## 3. Ethernet Cable and RJ45 Connector

![Close-Up of RJ45 Connector with Twisted-Pair Wires](./images/11_rj45_twisted_pair.jpg)

Ethernet commonly uses **twisted-pair copper cables** with an 8-position modular connector commonly called **RJ45**.

The cable contains **four twisted pairs**:
- Orange pair
- Green pair
- Blue pair
- Brown pair

### Why Twist the Wires?
Two wires carrying electrical signals can be affected by external electrical interference. Twisting the wire pairs together improves noise rejection and helps reduce **electromagnetic interference (EMI)** and **crosstalk**.

- **Remember:** `Twisted-pair Ethernet cable uses twisted wire pairs to reduce interference and crosstalk`

---

## 4. Ethernet Cable Categories

Labels such as `Cat5e`, `Cat6`, and `Cat6a` indicate cable performance categories.

![Ethernet Cable Categories Comparison (Cat5 to Cat8)](./images/11_cable_categories.jpg)

*Source: [Comparing Ethernet Cables (Afroz Ahmad)](https://afrozahmad.com/blog/cat-5-vs-cat-5e-vs-cat-6-vs-cat-6a-vs-cat-7-vs-cat-8-ethernet-cables/)*

| Category | Typical Maximum Bandwidth | Common Maximum Ethernet Speed |
| :---: | :---: | :--- |
| **`Cat5e`** | `100 MHz` | `1 Gbps` up to `100 m` |
| **`Cat6`** | `250 MHz` | `1 Gbps` up to `100 m`; `10 Gbps` over shorter distances |
| **`Cat6a`** | `500 MHz` | `10 Gbps` up to `100 m` |
| **`Cat8`** | `2000 MHz` | `25/40 Gbps` up to `30 m` |

*(Actual performance depends on cable quality, installation, equipment, and applicable Ethernet standard. `Cat7` is also encountered, though less commonly used in typical structured cabling installations.)*

> **Important Difference:** Bandwidth rating and Ethernet data rate are **not** the same thing—for example, `Cat6`'s `250 MHz` rating does **not** mean `250 Mbps`.

---

## 5. Half-Duplex vs. Full-Duplex

![Full-Duplex vs Half-Duplex Communication](./images/11_duplex_modes.jpg)

*Source: [Half-Duplex vs Full-Duplex (CBT Nuggets)](https://www.cbtnuggets.com/blog/communication/half-duplex-vs-full-duplex)*

- **A. Half-Duplex:** Devices can transmit and receive, **but not simultaneously** (like walkie-talkie communication, where one person speaks while the other listens).
- **B. Full-Duplex:** Devices can transmit and receive **simultaneously** (like a modern switched Ethernet connection).

| Feature | **Half-Duplex** | **Full-Duplex** |
| :--- | :--- | :--- |
| **Direction** | One direction at a time | Both directions simultaneously |
| **Medium sharing** | Shared transmission opportunity | Simultaneous transmission |
| **Collisions** | Possible in shared Ethernet environments | No Ethernet collisions in normal full-duplex operation |
| **Typical hardware** | Legacy hubs | Modern switched Ethernet |

> **Must Remember:** Modern switched Ethernet generally operates in **full-duplex** mode.

---

## 6. CSMA/CD — Collision Detection

**CSMA/CD** stands for **Carrier Sense Multiple Access with Collision Detection** and was used in traditional shared, half-duplex Ethernet.

### How Does It Work?

1. Device checks whether the network medium is busy.
2. If the medium is free, it transmits.
3. If two devices transmit simultaneously and a collision occurs, they detect it.
4. They stop transmitting.
5. They wait for a randomized backoff period.
6. They try again.

![CSMA/CD Collision Detection Flowchart](./images/11_csma_cd.jpg)

*Source: [EtherNet — IEEE 802.3 (MCUs Garage)](https://mcusgarage.github.io/jekyll/2024-04-20-EtherNet.html)*

> **Important Distinction:**  
> - **CSMA/CD** = Traditional shared half-duplex Ethernet collision detection  
> - **CSMA/CA** = Wireless networks use collision avoidance mechanisms  
> *(Modern full-duplex switched Ethernet does **not** use CSMA/CD for normal operation.)*

---

## 7. Ethernet Frame Structure

Ethernet uses **frames** at the Data Link layer.

![Ethernet and IEEE 802.3 Frame Structure](./images/11_ethernet_frame.jpg)

*Source: [Building a Simple Network (SlideServe)](https://www.slideserve.com/ollie/building-a-simple-network)*

| Field | Purpose |
| :--- | :--- |
| **Preamble** | Synchronization |
| **SFD** | Indicates start of frame |
| **Destination MAC** | Identifies receiving interface |
| **Source MAC** | Identifies sending interface |
| **Type / Length** | Identifies payload type or length |
| **Data** | Carries payload |
| **FCS** | Error detection using CRC |

> **Important Exam Fact:**  
> A standard Ethernet frame has a **minimum size of `64 bytes`** and a **maximum size of `1518 bytes`** (measured from **Destination MAC** through **FCS**, excluding the preamble and SFD, without VLAN tagging).

---

## 8. Ethernet vs. Wi-Fi

| Feature | **Ethernet** | **Wi-Fi** |
| :--- | :--- | :--- |
| **Communication type** | Wired communication | Wireless communication |
| **IEEE standard** | `IEEE 802.3` | `IEEE 802.11` |
| **Medium** | Uses cables | Uses radio waves |
| **Latency & interference** | Generally more consistent latency | More affected by interference |
| **Physical access** | Physical access needed for cable connection | Can connect without cables |
| **Access method** | Full-duplex is common | Uses wireless medium-sharing mechanisms |

*(Both technologies can connect devices to the same LAN.)*

---

## 9. Cybersecurity Connection

Attackers and defenders both interact with wired network infrastructure:

| Threat | Explanation |
| :--- | :--- |
| **MAC spoofing** | Changing a device's apparent MAC address |
| **MAC flooding** | Overwhelming a switch's MAC address table |
| **ARP spoofing** | Sending false IP-to-MAC mappings |
| **VLAN hopping** | Attempting to access traffic across VLAN boundaries |
| **Cable tapping** | Unauthorized physical interception |
| **Rogue device** | Unauthorized device connected to LAN |

### Defensive Measures

- Use **port security** where appropriate.
- Disable unused switch ports.
- Implement **VLAN segmentation**.
- Use **802.1X** network access control.
- Secure network cabinets and cable routes.
- Monitor suspicious MAC address changes.

---

## 10. Quick Revision Sheet

### Ethernet Standards — Cheat Sheet

- **Standards:** **Ethernet** = `IEEE 802.3` $\cdot$ **Wi-Fi** = `IEEE 802.11`
- **Speeds:** `10BASE-T` = `10 Mbps` $\cdot$ `100BASE-TX` = `100 Mbps` $\cdot$ `1000BASE-T` = `1 Gbps` $\cdot$ `10GBASE-T` = `10 Gbps`
- **Cables:** `Cat5e` = `1 Gbps` (`100 m`) $\cdot$ `Cat6` = `1 Gbps` (`100 m`) $\cdot$ `Cat6a` = `10 Gbps` (`100 m`) $\cdot$ `Cat8` = `25/40 Gbps` (`30 m`)
- **Communication:**
  - **Half-duplex** = One direction at a time
  - **Full-duplex** = Both directions simultaneously
  - **CSMA/CD** = Traditional shared Ethernet collision detection
  - **CSMA/CA** = Wireless collision avoidance
- **Frame fields:** `Destination MAC`, `Source MAC`, `Type/Length`, `Data`, `FCS`

---

## 11. Active Learning — Test Yourself

**Q1. Which IEEE standard defines Ethernet?**
- [ ] `802.11`
- [ ] `802.3`
- [ ] `802.1X`
- [ ] `802.15`

**Q2. What is the speed of `1000BASE-T`?**
- [ ] `10 Mbps`
- [ ] `100 Mbps`
- [ ] `1 Gbps`
- [ ] `10 Gbps`

**Q3. Which duplex mode allows simultaneous transmission and reception?**
- [ ] Half-duplex
- [ ] Simplex
- [ ] Full-duplex
- [ ] Broadcast

**Q4. Which mechanism was used by traditional shared Ethernet to detect collisions?**
- [ ] `CSMA/CA`
- [ ] `CSMA/CD`
- [ ] `ARP`
- [ ] `NAT`

**Q5. Practical scenario**  
A company wants to upgrade its office LAN with these requirements:
- `10 Gbps` Ethernet speed
- Maximum cable distance of `100 metres`
- Wired connections between computers and switches

Answer:
1. Which cable category would you recommend?
2. Which Ethernet standard supports this requirement?
3. Would you choose half-duplex or full-duplex?
4. Why is CSMA/CD generally unnecessary in modern full-duplex switched Ethernet?

---

*Next topic: **Topic 12 — Optical Fiber** (fiber-optic communication, single-mode vs. multimode fiber, light transmission, advantages, disadvantages, and fiber-related security considerations).*
