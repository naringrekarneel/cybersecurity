# Topic 14 — Network Transceivers

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.5: Transmission Media & Physical Layer** $\cdot$ **Focus:** Physical Layer — Layer 1

We've studied copper and fiber-optic cables. Now let's answer a key hardware question: **How does a network switch actually send and receive signals through these cables?** That's where **network transceivers** come in.

---

## 1. ELI5 — What Is a Network Transceiver?

A **transceiver** performs two jobs:
- **Transmitter:** Sends signals.
- **Receiver:** Receives signals.

The word *transceiver* combines **trans**mitter + re**ceiver**. For example, a switch may have a slot where you insert an optical transceiver, and you then connect a fiber cable to that module.

![Inserting an Optical Transceiver into a Switch SFP Port](./images/14_sfp_switch_port.jpg)

*Source: [Understanding SFP Ports on SFP Switch (Sylvie Liu, Medium)](https://medium.com/%40sylvieliu66/understanding-sfp-ports-on-sfp-switch-b5ea58c122eb)*

> **Definition:**  
> A **network transceiver** is a hardware component that transmits and receives data signals over a communication medium. When using optical fiber, it converts electrical signals into optical signals and vice versa.

---

## 2. How Does a Transceiver Work?

Consider a switch communicating with another switch over fiber:

![Optical-Electrical Signal Conversion Across Transceivers](./images/14_optical_electrical_conversion.jpg)

*Source: [1000BASE-LX SFP Guide (L-P)](https://www.l-p.com/blog/1000base-lx-sfp-a-complete-guide-for-gigabit-fiber-networks.htm)*

1. Switch produces electrical signals.
2. Transceiver converts electrical signals into optical signals.
3. Optical signals travel through fiber.
4. Receiving transceiver detects the light.
5. It converts optical signals back into electrical signals.
6. The receiving switch processes the data.

This process is called **optical-electrical conversion**.

> **Important:** A transceiver does **not** decide where packets should go—that is the job of networking equipment such as switches and routers.

---

## 3. Common Transceiver Form Factors

> **Exam Note:** This is one of the most important sections for networking exams. A **form factor** describes the physical design and interface of a transceiver module.

| **GBIC** *(1 Gbps Legacy)* | **SFP** *(1 Gbps)* | **SFP+** *(10 Gbps)* | **QSFP28** *(100 Gbps)* |
| :---: | :---: | :---: | :---: |
| ![GBIC Transceiver Module](./images/14_gbic.jpg) | ![SFP Transceiver Module](./images/14_sfp.jpg) | ![SFP+ 10G Transceiver Module](./images/14_sfp_plus.jpg) | ![QSFP28 100G Transceiver Module](./images/14_qsfp28.jpg) |

### A. GBIC — Gigabit Interface Converter
- Older, relatively large transceiver module
- Commonly used for Gigabit Ethernet (`1 Gbps` applications)
- Largely replaced by smaller SFP modules

### B. SFP — Small Form-factor Pluggable
- Compact, hot-swappable transceiver
- Commonly used for **`1 Gbps`** connections
- Supports different media depending on the module

### C. SFP+ — Enhanced Small Form-factor Pluggable
- Similar physical size to SFP
- Commonly supports **`10 Gbps`**
- Used in enterprise networks and data centers

### D. SFP28
- Commonly supports **`25 Gbps`**
- Used in modern data-center networks

### E. QSFP+ — Quad Small Form-factor Pluggable Plus
- Commonly supports **`40 Gbps`**
- Uses multiple high-speed electrical lanes

### F. QSFP28
- Commonly supports **`100 Gbps`**
- Widely used in high-speed data centers

### Comparison Table

| Form Factor | Common Data Rate |
| :--- | :---: |
| **`GBIC`** | `1 Gbps` |
| **`SFP`** | `1 Gbps` |
| **`SFP+`** | `10 Gbps` |
| **`SFP28`** | `25 Gbps` |
| **`QSFP+`** | `40 Gbps` |
| **`QSFP28`** | `100 Gbps` |

> **Must Remember:**  
> `SFP = 1G` $\cdot$ `SFP+ = 10G` $\cdot$ `SFP28 = 25G` $\cdot$ `QSFP+ = 40G` $\cdot$ `QSFP28 = 100G`  
> *(These are common supported rates, not universal limits for every implementation.)*

---

## 4. Types of Optical Transceivers

Transceivers are also classified by the type of optical signal and distance they support:

![10GBASE-SR, 10GBASE-LR, and 10GBASE-ER Optical Transceivers](./images/14_optical_types_pmd.jpg)

*Source: [PMD Practical Guide for Optical Links (L-P)](https://resources.l-p.com/glossary/what-is-physical-medium-dependent-pmd)*

- **A. `SR` — Short Reach:** Short-distance connections; commonly uses multimode fiber (`850 nm`), often inside data centers.
- **B. `LR` — Long Reach:** Longer distances; commonly uses single-mode fiber (`1310 nm`), for building-to-building and campus links.
- **C. `ER` — Extended Reach:** Longer distances than typical LR applications; commonly uses single-mode fiber, often at `1550 nm`.
- **D. `ZX` — Extended-Distance Optics:** Very long-distance optical connections, usually single-mode fiber *(exact distance depends on equipment and link budget)*.

| Type | Fiber Commonly Used | Typical Wavelength |
| :---: | :--- | :---: |
| **`SR`** | Multimode | `850 nm` |
| **`LR`** | Single-mode | `1310 nm` |
| **`ER`** | Single-mode | `1550 nm` |
| **`ZX`** | Single-mode | Varies |

> **Memory Trick:** `SR = Short Reach` $\cdot$ `LR = Long Reach` $\cdot$ `ER = Extended Reach`

---

## 5. Copper vs. Optical Transceivers

Not every transceiver uses fiber—some modules support copper Ethernet connections (for example, a **`1000BASE-T` SFP** module provides a Gigabit Ethernet copper RJ45 interface).

| Optical Transceiver | Copper Transceiver |
| :---: | :---: |
| ![Optical SFP Transceiver with LC Port](./images/14_optical_sfp.jpg) | ![Copper SFP Transceiver with RJ45 Port](./images/14_copper_sfp.jpg) |
| Uses **fiber** | Uses **twisted-pair copper** |
| Transmits **light** | Transmits **electrical signals** |
| Suitable for long distances | Often has an **RJ45** interface |

| Feature | **Optical** | **Copper** |
| :--- | :--- | :--- |
| **Signal** | Light | Electrical |
| **Medium** | Fiber | Twisted pair |
| **EMI immunity** | Yes | No |
| **Typical application** | Long-distance links | Shorter Ethernet links |
| **Connector** | Often `LC` | `RJ45` |

---

## 6. Hot-Swappable Transceivers

**Hot-swappable** means a component can be inserted or removed while the equipment remains powered on, subject to device and module support.

![Hot-Swapping an SFP Transceiver in a Powered Switch](./images/14_hot_swappable.jpg)

*Source: [What Is a Third-Party Transceiver? (AddOn Networks)](https://www.addonnetworks.com/solutions/insights/what-is-a-third-party-transceiver)*

### Advantages
- Less downtime
- Easier maintenance
- Faster hardware replacement
- Flexible network upgrades

> **Important:** Hot-swappable does **not** mean every module can be safely removed under every condition—always follow the manufacturer's compatibility and handling instructions.

---

## 7. Compatibility Considerations

Before installing a transceiver, check:

1. **Form factor:** Does the switch support `SFP`, `SFP+`, or `QSFP`?
2. **Data rate:** Does the module support the required speed?
3. **Fiber type:** Single-mode or multimode?
4. **Wavelength:** Do both ends use compatible wavelengths?
5. **Connector:** `LC`, `MPO`, or another supported connector?
6. **Distance:** Is the transceiver rated for the link distance?
7. **Vendor compatibility:** Does the device accept that module?

### Real-World Example
To connect two switches **`5 km` apart**, consider:
- Single-mode fiber
- Compatible long-reach transceivers
- Matching wavelengths and data rates
- Compatible connectors
- A suitable optical power budget

*(Choosing an `SFP+` module alone does not guarantee that the connection will work.)*

---

## 8. Cybersecurity and Transceivers

Transceivers are physical network components and introduce hardware security risks:

### Potential Threats
- Unauthorized module installation
- Malicious or compromised hardware
- Physical interception of fiber links
- Disruption by removing or damaging a module
- Unsupported modules causing network instability

### Defenses
- Restrict physical access to switches.
- Maintain an inventory of installed modules.
- Monitor interface status and link changes.
- Use approved hardware.
- Secure network racks and cabinets.

### Useful Linux Commands

```bash
# Display network interface information
ip link

# Display detailed Ethernet information
ethtool eth0

# Show transceiver information (if supported)
ethtool -m eth0
```

---

## 9. Quick Revision Sheet

### Network Transceivers — Cheat Sheet

- **Definition:** `Transceiver = Transmitter + Receiver` *(converts signals depending on the medium)*
- **Form factors:** `GBIC` = Older `1G` $\cdot$ `SFP` = `1G` $\cdot$ `SFP+` = `10G` $\cdot$ `SFP28` = `25G` $\cdot$ `QSFP+` = `40G` $\cdot$ `QSFP28` = `100G`
- **Optical types:** `SR` = Short Reach $\cdot$ `LR` = Long Reach $\cdot$ `ER` = Extended Reach $\cdot$ `ZX` = Extended-distance optics
- **Other concepts:**
  - **Hot-swappable** = Replace without powering down, if supported
  - **Optical** = Light signals (`LC`) $\cdot$ **Copper** = Electrical signals (`RJ45`)
  - Compatibility depends on speed, fiber, wavelength, distance, and hardware

---

## 10. Active Learning — Test Yourself

**Q1. What does the term *transceiver* combine?**
- [ ] Transformer + Receiver
- [ ] Transmitter + Receiver
- [ ] Transmission + Conversion
- [ ] Transfer + Router

**Q2. Which module commonly supports `10 Gbps`?**
- [ ] `SFP`
- [ ] `SFP+`
- [ ] `SFP28`
- [ ] `QSFP+`

**Q3. Which optical type is commonly associated with short-reach multimode links?**
- [ ] `LR`
- [ ] `ER`
- [ ] `SR`
- [ ] `ZX`

**Q4. What does *hot-swappable* mean?**
- [ ] The device never needs power
- [ ] A component can be replaced while equipment remains powered, if supported
- [ ] The module automatically increases speed
- [ ] The cable becomes wireless

**Q5. Practical scenario**  
You are designing a data-center connection between two switches with:
- `10 Gbps` speed
- `300 metres` distance
- Existing multimode fiber infrastructure

Answer:
1. Which transceiver form factor would you consider?
2. Would you choose `SR` or `LR` optics, assuming the multimode infrastructure supports the required link?
3. What does the transceiver do?
4. Mention two compatibility checks before installation.

---

*Next topic: **Topic 15 — Fiber Connectors** (`LC`, `SC`, `ST`, `FC`, `MPO/MTP`, connector polishing types, and how to select the correct fiber connector).*
