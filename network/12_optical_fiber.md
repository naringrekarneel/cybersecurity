# Topic 12 — Optical Fiber

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.5: Transmission Media & Physical Layer** $\cdot$ **Focus:** Physical Layer — Layer 1

We've studied Ethernet over copper cables. Now let's explore a technology that carries data using **light** instead of electrical signals. Optical fiber is widely used in internet backbones, telecom networks, data centers, and high-speed enterprise networks.

---

## 1. ELI5 — What Is Optical Fiber?

Imagine sending information through a copper wire using electricity. Now imagine sending the same information using **pulses of light** through a very thin glass strand. That's optical fiber!

![Optical Fiber Cable Core and Layers](./images/12_fiber_core.jpg)

*Source: [Fiber Optic Cable Core (Feiboer)](https://www.feiboer.com.cn/news/fiber-optic-cable-core-key-types-and-applications/)*

> **Simple Definition:**  
> **Optical fiber** is a transmission medium that uses light to carry data over long distances at high speeds. It operates at the **Physical layer (Layer 1)** of the OSI model.

---

## 2. How Does Optical Fiber Work?

Optical fiber uses a principle called **Total Internal Reflection (TIR)**.

- **ELI5:** Imagine light entering a specially designed glass tube. Instead of escaping through the sides, the light keeps reflecting inside the tube and travels forward.

![Basic Operation of an Optical Fiber (Total Internal Reflection)](./images/12_total_internal_reflection.jpg)

*Source: [Optical Fiber Operation (EET China)](https://www.eet-china.com/mp/a442786.html)*

### The Signal Process

1. A **transmitter** converts electrical data into light pulses.
2. Light travels through the **fiber core**.
3. The **cladding** helps confine light inside the core through total internal reflection.
4. A **receiver** detects the light.
5. The receiver converts it back into electrical signals.

### Main Components of Fiber

![Optical Fiber Cable Layers (Core, Cladding, Coating, Strength Member, Outer Jacket)](./images/12_fiber_components.jpg)

*Source: [What Is an Optical Fiber Cable Harness? (Hardware Article)](https://www.hardwarearticle.com/what-is-an-optical-fiber-cable-harness.html)*

| Component | Function |
| :--- | :--- |
| **Core** | Carries light signals |
| **Cladding** | Keeps light confined in the core |
| **Coating** | Protects the glass fiber |
| **Strength member** | Provides mechanical support |
| **Outer jacket** | Protects the cable externally |

> **Must Remember:** `Core carries light; cladding confines it`

---

## 3. Types of Optical Fiber

There are two major types: **Single-Mode Fiber (SMF)** and **Multimode Fiber (MMF)**.

### A. Single-Mode Fiber (SMF)

![Single-Mode Fiber Structure and Straight Light Path](./images/12_single_mode_fiber.jpg)

*Source: [How Much Light Can Travel Through a Fiber Optic Cable? (Rollball)](https://www.szrollball.com/blog/how-much-light-can-travel-through-a-fiber-optic-cable-132)*

Single-mode fiber allows light to travel primarily in **one propagation mode**.

- **Characteristics:**
  - Very small core, typically around **`8–10` micrometres**
  - Uses a **laser** light source
  - Suitable for **long-distance** communication
  - Supports high bandwidth over long distances
  - Lower modal dispersion
- **Applications:** Long-distance telecom networks, internet backbone, intercity communication, long-distance ISP links.

### B. Multimode Fiber (MMF)

![Multimode Fiber Light Paths](./images/12_multimode_fiber.jpg)

*Source: [Optical Fibers and Cables (Laser Components)](https://www.lasercomponents.com/nordics/products/fiber-optics/optical-fibers-and-cables/)*

Multimode fiber supports **multiple propagation modes**.

- **Characteristics:**
  - Larger core, commonly **`50` or `62.5` micrometres**
  - Commonly uses **LED** or **VCSEL** light sources, depending on the system
  - Suitable for **shorter distances**
  - Generally cheaper optical components
  - More modal dispersion than single-mode fiber
- **Applications:** Data centers, server rooms, short-distance building networks.

### Single-Mode vs. Multimode *(Exam Favourite)*

| Feature | **Single-Mode (SMF)** | **Multimode (MMF)** |
| :--- | :--- | :--- |
| **Core size** | Smaller (~`8–10` µm) | Larger (`50` or `62.5` µm) |
| **Light paths** | One propagation mode | Multiple modes |
| **Distance** | Longer | Shorter |
| **Bandwidth-distance capability** | Higher | Lower over long distances |
| **Light source** | Laser | LED / VCSEL |
| **Common applications** | Telecom / backbone | Data centers / LANs |

> **Memory Trick:**  
> - **Single-mode** = **Long distance**  
> - **Multimode** = **Short distance**

---

## 4. Fiber-Optic Connectors

A connector joins a fiber-optic cable to network equipment or another fiber link.

### Visual Reference Gallery

| **LC** *(Small Form Factor)* | **SC** *(Square Push-Pull)* | **ST** *(Bayonet-Style)* | **MPO / MTP** *(Multi-Fiber)* |
| :---: | :---: | :---: | :---: |
| ![LC Duplex Fiber Connector](./images/12_connector_lc.jpg) | ![SC Fiber Optic Connector](./images/12_connector_sc.jpg) | ![ST Bayonet Fiber Connector](./images/12_connector_st.jpg) | ![MPO and MTP Multi-Fiber Connectors](./images/12_connector_mpo_mtp.jpg) |

| **ST Bayonet Locking Mechanism** | **MPO/MTP Pin Alignment & Fiber Density** |
| :---: | :---: |
| ![How ST Bayonet Connector Locks](./images/12_connector_st_diagram.jpg) | ![MPO Male vs Female Pins and 12/24 Fiber Views](./images/12_connector_mpo_pins.jpg) |

### Important Connector Types

| Connector | Characteristics |
| :--- | :--- |
| **`LC`** | Small form factor, commonly used in modern networks |
| **`SC`** | Square push-pull connector |
| **`ST`** | Round bayonet-style connector |
| **`FC`** | Threaded connector |
| **`MPO / MTP`** | Multi-fiber connector, used in high-density installations |

> **Remember:** `LC` and `SC` are especially common exam terms.  
> - **LC** = Small connector  
> - **SC** = Square connector  
> - **ST** = Twist / bayonet connector  
> - **MPO / MTP** = Multiple fibers in one connector

---

## 5. Fiber Transmission Types

Fiber-optic communication commonly uses specific wavelengths of light:

| Wavelength | Common Usage |
| :---: | :--- |
| **`850 nm`** | Multimode systems |
| **`1310 nm`** | Common single-mode systems |
| **`1550 nm`** | Long-distance single-mode systems |

*(These are common examples, not exclusive restrictions.)*

> **Exam Tip:** Remember `850`, `1310`, and `1550 nm`.

---

## 6. Advantages and Disadvantages of Optical Fiber

### Advantages
- High bandwidth
- Long-distance communication
- Immunity to **electromagnetic interference (EMI)**
- Lower signal attenuation over suitable distances
- Difficult to tap without causing detectable signal disturbance, though not impossible

### Disadvantages
- Higher installation cost in some environments
- Requires specialized equipment and skills
- More delicate than many copper cables
- Fiber connectors and splicing require care
- Cannot directly power typical network devices like **Power over Ethernet (PoE)** copper cabling can

### Optical Fiber vs. Copper Cable

| Feature | **Optical Fiber** | **Copper Cable** |
| :--- | :--- | :--- |
| **Transmission medium** | Uses light | Uses electrical signals |
| **EMI resistance** | EMI resistant | Can be affected by EMI |
| **Distance** | Longer-distance capability | Generally shorter-distance capability |
| **Bandwidth** | Higher bandwidth potential | More limited over distance |
| **Power delivery** | Cannot carry PoE | Can carry PoE when supported |

---

## 7. Fiber-Optic Security Considerations

You might think fiber is completely secure because it uses light—not quite. Fiber can still be intercepted or damaged:

- **A. Fiber Tapping:** An attacker attempts to extract light from a fiber cable to monitor transmitted information.
- **B. Cable Cutting:** An attacker physically damages the cable, causing communication disruption (an **availability attack**).
- **C. Physical Infrastructure Attacks:** An attacker gains access to network cabinets, fiber distribution panels, data center cabling, or telecom infrastructure.

### Defensive Measures
- Restrict physical access.
- Monitor fiber links.
- Use secure cable routes.
- Implement redundant communication paths.
- Encrypt sensitive data even when using fiber.

> **Important:** Fiber provides resistance to electromagnetic interference—**not** automatic encryption or complete protection against interception.

---

## 8. Real-World Example

Imagine an ISP providing internet connectivity to a residential building:

![Detailed FTTH Network Signal Path Diagram](./images/12_ftth_architecture.jpg)

*Source: [FTTx vs FTTH Architecture (Hengtong Global)](https://www.hengtongglobal.com/info/fttx-vs-ftth-types-architecture-key-difference-103427819.html)*

### Simplified FTTH (Fiber to the Home) Setup

1. ISP sends optical signals through fiber.
2. Fiber travels through the distribution network.
3. A fiber connection reaches your building or home.
4. An **ONT (Optical Network Terminal)** converts optical signals into electrical/network interfaces.
5. Your router distributes internet connectivity through Wi-Fi or Ethernet.

---

## 9. Quick Revision Sheet

### Optical Fiber — Cheat Sheet

- **Fundamentals:** Data transmitted using **light** $\cdot$ OSI **Layer 1** (Physical) $\cdot$ Principle: **Total Internal Reflection**
- **Components:** **Core** = Carries light $\cdot$ **Cladding** = Confines light $\cdot$ **Coating** = Protects fiber
- **Types:** **SMF** = Single-mode, long distance $\cdot$ **MMF** = Multimode, shorter distance
- **Connectors:** **LC** = Small form factor $\cdot$ **SC** = Square push-pull $\cdot$ **ST** = Bayonet-style $\cdot$ **MPO/MTP** = Multi-fiber
- **Wavelengths:** `850 nm` (multimode) $\cdot$ `1310 nm` (single-mode) $\cdot$ `1550 nm` (long-distance single-mode)
- **Security:** Fiber tapping, cable cutting, physical access attacks

---

## 10. Active Learning — Test Yourself

**Q1. Which principle allows light to remain confined inside optical fiber?**
- [ ] Electromagnetic induction
- [ ] Total Internal Reflection
- [ ] Electrostatic attraction
- [ ] Diffraction only

**Q2. Which fiber type is commonly used for long-distance communication?**
- [ ] Multimode
- [ ] Single-mode
- [ ] Coaxial
- [ ] Twisted pair

**Q3. Which component carries the light signal?**
- [ ] Outer jacket
- [ ] Strength member
- [ ] Core
- [ ] Connector boot

**Q4. Which connector is commonly associated with a small form factor?**
- [ ] `LC`
- [ ] `ST`
- [ ] `FC`
- [ ] `BNC`

**Q5. Practical scenario**  
A company wants to connect two data centers located `40 km` apart with:
- High-speed communication
- Long-distance transmission
- Minimal electromagnetic interference

Answer:
1. Would you recommend single-mode or multimode fiber?
2. Why is fiber preferable to ordinary copper Ethernet cabling for this connection?
3. What is the function of cladding?
4. Mention two physical security measures to protect the fiber link.

---

*Next topic: **Topic 13 — Copper Cabling** (UTP, STP, coaxial cable, cable categories, T568A/T568B wiring, straight-through vs. crossover cables, and common cable faults).*
