# Topic 13 — Copper Cabling

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.5: Transmission Media & Physical Layer** $\cdot$ **Focus:** Physical Layer — Layer 1

In the previous topic, we studied fiber-optic cables that transmit data using light. Now let's study **copper cables**, which transmit data using **electrical signals**. Copper cabling is still everywhere: Ethernet LANs, offices, homes, data centers, CCTV systems, and telephone networks.

---

## 1. ELI5 — What Is Copper Cabling?

Imagine connecting your laptop to a router using an Ethernet cable. That cable contains copper wires, and network devices send electrical signals through those wires to communicate.

![Copper Ethernet LAN Cable Cross-Section](./images/13_copper_cable.jpg)

*Source: [PVC Jacket Ethernet LAN Cable Cat 6 (GlassFiberOpticCable)](https://www.glassfiberopticcable.com/sale-12633541-pvc-jacket-netowork-ethernet-lan-cable-utp-cat-6-24awg-2pr-4pr-305m-1000ft-0-56-utp-indoor.html)*

> **Definition:**  
> **Copper cabling** is a transmission medium that carries data using electrical signals through copper conductors. It operates at **OSI Layer 1 — Physical layer**.

---

## 2. Types of Copper Cables

There are three important types: **Twisted Pair**, **Coaxial**, and **Twinaxial (Twinax)**.

### A. Twisted Pair Cable

![Cat 5e Unshielded Twisted Pair Copper Cable](./images/13_twisted_pair.jpg)

*Source: [Cat 5e UTP Ethernet LAN Cable (BX Cable)](https://bxcable.en.made-in-china.com/product/lmeRVjEhhoci/China-Cat-5e-Unshielded-Twisted-Pair-Ethernet-LAN-Network-Cable-with-Copper-Wire-Conductor.html)*

This is the most commonly used cable in Ethernet LANs. It contains pairs of insulated copper wires twisted around each other.

**Why are wires twisted?**  
Twisting reduces:
- **Electromagnetic interference (EMI)**
- **Crosstalk** between wire pairs
- External noise

There are two main categories:

#### 1. UTP — Unshielded Twisted Pair

![UTP Cross-Section Diagram](./images/13_utp.jpg)

*Source: [Ethernet Cable Shielding Types (trueCABLE)](https://www.truecable.com/blogs/cable-academy/ethernet-cable-shielding-types)*

- No additional metallic shielding around the pairs
- Lightweight and flexible
- Cheaper and easier to install
- Common in homes, offices, and LANs

#### 2. STP — Shielded Twisted Pair

![STP Shielded Twisted-Pair Cable Diagram](./images/13_stp.jpg)

*Source: [Network Transmission: Analog and Digital Signals (SlideServe)](https://www.slideserve.com/lass/network-guide-to-networks-fourth-edition-powerpoint-ppt-presentation)*

- Includes metallic shielding around pairs or the cable
- Provides better protection against external interference when properly installed
- More expensive
- Requires appropriate grounding and installation

#### UTP vs. STP Comparison

| Feature | **UTP** | **STP** |
| :--- | :--- | :--- |
| **Full form** | Unshielded Twisted Pair | Shielded Twisted Pair |
| **Shielding** | No additional metallic shield | Metallic shielding |
| **Cost** | Lower | Higher |
| **Flexibility** | Generally more flexible | Generally less flexible |
| **EMI protection** | Lower | Better when properly installed |
| **Installation** | Easier | Requires more care |

> **Exam Tip:** **UTP** is common in normal LAN environments; **STP** is useful where electromagnetic interference is a concern.

---

### B. Coaxial Cable

![Coaxial Cable Layers Diagram](./images/13_coaxial.jpg)

*Source: [Coaxial Cable Guide (Amphenol RF)](https://www.amphenolrf.com/en-us/engineering-center/engineering-resources/coaxial-cable-guide/)*

Coaxial cable has a central copper conductor surrounded by insulation and metallic shielding.

- **Construction:**
  - **Inner conductor** — carries electrical signals
  - **Dielectric insulator** — separates conductor and shield
  - **Metallic shield** — protects against interference
  - **Outer jacket** — provides protection
- **Applications:** Cable television, broadband internet (**DOCSIS**), CCTV systems, radio-frequency applications
- **Common connectors:** `BNC`, `F-type`

---

### C. Twinaxial Cable (Twinax)

![Twinaxial Cable Structure](./images/13_twinax.jpg)

*Source: [Micro-Coaxial/Twinaxial Connectors (I-PEX)](https://www.i-pex.com/product/micro-coaxial_twinaxial)*

Twinax contains **two inner conductors** and shielding.

- **Applications:**
  - Short-distance, high-speed data-center connections
  - **Direct Attach Copper (DAC)** cables
  - Connections between switches and servers
- **Remember:** `Twinax is particularly useful for short, high-speed data-center links`

---

## 3. Ethernet Cable Categories

Labels like `Cat5e`, `Cat6`, and `Cat6a` stand for **Category**, indicating different frequency bandwidths and transmission capabilities.

![Cat5e vs Cat6 vs Cat6a Cable Construction](./images/13_cable_categories.jpg)

*Source: [Data Cable Guide: Cat5e, Cat6, Cat6a, Cat7, Cat8 (BuildWiz UK)](https://www.buildwiz.uk/knowledge/materials/electrical/cat6-data-cable)*

| Category | Bandwidth | Common Ethernet Capability |
| :---: | :---: | :--- |
| **`Cat5e`** | `100 MHz` | `1 Gbps` up to `100 m` |
| **`Cat6`** | `250 MHz` | `1 Gbps` up to `100 m`; `10 Gbps` at shorter distances |
| **`Cat6a`** | `500 MHz` | `10 Gbps` up to `100 m` |
| **`Cat8`** | `2000 MHz` | `25/40 Gbps` up to `30 m` |

> **Important Distinction:**  
> Bandwidth measured in **MHz** is **not** the same as data transmission speed measured in **Mbps** or **Gbps** (`MHz` = frequency bandwidth; `Gbps` = data rate).

- **Must Remember:** `Cat6a` supports **`10 Gbps` up to `100 metres`** under specified conditions.

---

## 4. Ethernet Cable Wiring Standards

Ethernet twisted-pair cables use two common wiring standards—**`T568A`** and **`T568B`**—which define the arrangement of eight wires inside an Ethernet connector.

![T568A vs T568B Wiring Standards Pinout](./images/13_t568a_t568b.jpg)

*Source: [Ethernet Cables 101 (VCELINK)](https://www.vcelink.com/blogs/focus/ethernet-cable-101)*

| Pin | **`T568A` Color Order** | **`T568B` Color Order** |
| :---: | :--- | :--- |
| **1** | **White-Green** | **White-Orange** |
| **2** | **Green** | **Orange** |
| **3** | **White-Orange** | **White-Green** |
| **4** | Blue | Blue |
| **5** | White-Blue | White-Blue |
| **6** | **Orange** | **Green** |
| **7** | White-Brown | White-Brown |
| **8** | Brown | Brown |

- **Main Difference:** Only the **green** and **orange** pairs exchange positions.

> **Exam Favourite — Remember:**  
> - **`T568A`** = **Green** pair comes first.  
> - **`T568B`** = **Orange** pair comes first.

---

## 5. Straight-Through vs. Crossover Cable

![Straight-Through vs Crossover LAN Cable Pinout](./images/13_crossover_cable.jpg)

*Source: [Crossover LAN Cable Pinout (FOCC Fiber)](https://www.focc-fiber.com/info/crossover-lan-cable-pinout-uses-and-when-yo-103435300.html)*

### A. Straight-Through Cable
- Both ends use the **same** wiring standard (`T568A` on both ends, or `T568B` on both ends).
- Traditionally used to connect **different** device types (`PC` $\to$ `Switch`, `Router` $\to$ `Switch`).

### B. Crossover Cable
- One end uses **`T568A`** and the other uses **`T568B`**.
- Traditionally used to connect **similar** device types (`PC` $\to$ `PC`, `Switch` $\to$ `Switch`, `Router` $\to$ `Router`).

| Feature | **Straight-Through** | **Crossover** |
| :--- | :--- | :--- |
| **Wiring** | Same standard both ends | `T568A` one end, `T568B` other |
| **Traditional use** | Different device types | Similar device types |
| **Example** | `PC` $\to$ `Switch` | `PC` $\to$ `PC` |

> **Modern Networking Note:** **Auto-MDI/MDIX** allows many modern devices to automatically adjust transmit and receive pairs, so crossover cables are much less commonly needed today.

---

## 6. Ethernet & Copper Connectors

| **RJ45 (`8P8C`)** | **BNC** *(Coaxial)* | **F-Type** *(Coaxial)* |
| :---: | :---: | :---: |
| ![RJ45 8P8C Ethernet Connector](./images/13_connector_rj45.jpg) | ![BNC Coaxial Connector](./images/13_connector_bnc.jpg) | ![F-Type Coaxial Connector](./images/13_connector_f_type.jpg) |

| Connector | Common Use |
| :--- | :--- |
| **RJ45** *(commonly called RJ45)* | Ethernet twisted-pair cables |
| **BNC** | Coaxial cable, CCTV, and RF |
| **F-type** | Cable television and broadband coaxial connections |

> **Technical Note:** The common Ethernet plug is an **`8P8C`** connector (*eight positions, eight contacts*), often called **RJ45**.

---

## 7. Common Copper Cable Problems

| Problem | Meaning | Possible Result |
| :--- | :--- | :--- |
| **Crosstalk** | Signal interference between wire pairs | Errors or degraded performance |
| **EMI** | External electromagnetic interference | Signal degradation |
| **Attenuation** | Signal strength decreases over distance | Unreliable connection |
| **Damaged cable** | Physical cable damage | Connection failure |
| **Loose connector** | Poor physical connection | Intermittent connectivity |
| **Incorrect wiring** | Wrong pin arrangement | Link failure or reduced capability |

### Practical Troubleshooting

Suppose your PC shows `"Network cable unplugged"`. Possible causes include:
- Ethernet cable disconnected
- Damaged cable
- Faulty RJ45 connector
- Switch port failure
- Faulty network interface card (NIC)

#### Useful Linux Checks

```bash
# Linux: show network interfaces
ip link

# Check network connectivity
ping 8.8.8.8

# Show Ethernet link information (if ethtool is installed)
ethtool eth0
```

---

## 8. Copper Cabling and Cybersecurity

Copper cables can introduce physical security risks:

### Common Threats
- **Cable tapping:** An attacker physically connects to a cable to intercept signals.
- **Unauthorized device connection:** An attacker plugs into an unused Ethernet port.
- **Cable damage:** An attacker disrupts network availability.
- **Physical access attacks:** Unauthorized access to network cabinets or patch panels.

### Defenses
- Secure network cabinets.
- Disable unused switch ports.
- Use **IEEE 802.1X** port-based authentication.
- Monitor network connections.
- Use **VLAN segmentation**.
- Protect cables from unauthorized physical access.

> **SOC Connection:** An unauthorized device connected to a switch port could indicate a potential network intrusion.

---

## 9. Quick Revision Sheet

### Copper Cabling — Cheat Sheet

- **Types:** **UTP** = Unshielded Twisted Pair $\cdot$ **STP** = Shielded Twisted Pair $\cdot$ **Coaxial** = Central conductor + shielding $\cdot$ **Twinax** = Two inner conductors + shielding
- **Categories:** `Cat5e` = `1 Gbps / 100 m` $\cdot$ `Cat6` = `1 Gbps / 100 m` (`10 Gbps` shorter) $\cdot$ `Cat6a` = `10 Gbps / 100 m` $\cdot$ `Cat8` = `25/40 Gbps / 30 m`
- **Wiring:** `T568A` = Green pair first $\cdot$ `T568B` = Orange pair first $\cdot$ Straight-through = same both ends $\cdot$ Crossover = `A` one end, `B` the other
- **Connectors:** **RJ45** = Ethernet $\cdot$ **BNC** = Coaxial $\cdot$ **F-type** = Cable TV / broadband
- **Problems:** Crosstalk, EMI, Attenuation, Physical damage

---

## 10. Active Learning — Test Yourself

**Q1. Which copper cable type is commonly used for Ethernet LANs?**
- [ ] Coaxial
- [ ] Twisted Pair
- [ ] Fiber Optic
- [ ] Twinax only

**Q2. Which cable has metallic shielding to reduce electromagnetic interference?**
- [ ] UTP
- [ ] STP
- [ ] Unshielded coaxial
- [ ] Cat5e only

**Q3. Which wiring standard starts with the White-Orange wire?**
- [ ] `T568A`
- [ ] `T568B`
- [ ] Both
- [ ] Neither

**Q4. Which cable connects two devices using `T568A` on one end and `T568B` on the other?**
- [ ] Straight-through
- [ ] Crossover
- [ ] Coaxial
- [ ] Fiber patch cable

**Q5. Practical scenario**  
You're setting up a small office network:
- `1 Gbps` connectivity is sufficient.
- Maximum cable distance is `80 metres`.
- The environment has significant electromagnetic interference.

Answer:
1. Would you choose UTP or STP?
2. Which cable category would you consider?
3. What wiring standard would you use on both ends for a straight-through cable?
4. Mention two ways to protect the network from unauthorized physical connections.

---

*Next topic: **Topic 14 — Network Transceivers** (SFP, SFP+, QSFP, GBIC, transceiver types, and how switches use optical and copper modules).*
