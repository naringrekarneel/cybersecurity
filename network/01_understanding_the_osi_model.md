# Topic 01 — Understanding the OSI Model

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.1: The OSI Model** $\cdot$ **Status:** Starting Here $\cdot$ **Priority:** High Exam Importance

---

## 1. ELI5 — What is the OSI Model?

Imagine sending a parcel to your friend. For that parcel to reach your friend:

1. You pack the item.
2. You put it inside a box.
3. You write the destination address.
4. The courier transports it.
5. Your friend's local delivery service receives it.
6. Your friend opens the box.

Network communication works similarly. When you send a message over the internet, multiple processes work together to deliver it correctly.

> **Definition:**  
> The **OSI Model (Open Systems Interconnection Model)** is a conceptual framework that divides network communication into **7 layers**, where each layer has a specific responsibility. Think of it as seven departments working together to deliver data.

---

## 2. The Seven OSI Layers

![The 7 Layers of the OSI Model](./images/01_osi_7_layers_diagram.jpg)

*Source: [The 7 Layers of OSI Model Diagram (manuallevittiskusu)](https://manuallevittiskusu.z21.web.core.windows.net/the-7-layers-of-osi-model-diagram.html)*

Memorize the layers from **top to bottom (Layer 7 $\to$ Layer 1)**:

| Layer | Name | Main Responsibility |
| :---: | :--- | :--- |
| **7** | **Application** | Network services for applications |
| **6** | **Presentation** | Data format, encryption, compression |
| **5** | **Session** | Establishes and manages sessions |
| **4** | **Transport** | End-to-end data delivery |
| **3** | **Network** | Logical addressing and routing |
| **2** | **Data Link** | Frames and MAC addressing |
| **1** | **Physical** | Transmission of bits |

### Mnemonic (Layer 7 $\to$ Layer 1)

> **"All People Seem To Need Data Processing."**
>
> - **A**ll = **Application** (7)
> - **P**eople = **Presentation** (6)
> - **S**eem = **Session** (5)
> - **T**o = **Transport** (4)
> - **N**eed = **Network** (3)
> - **D**ata = **Data Link** (2)
> - **P**rocessing = **Physical** (1)

---

## 3. Understand Each Layer

### Layer 7 — Application

- **ELI5:** This is where applications request network services.
- **Examples:**
  - **HTTP / HTTPS** — accessing websites.
  - **DNS** — translating domain names into IP addresses.
  - **FTP** — transferring files.
  - **SMTP** — sending emails.
- **Real-world example:** You open Chrome and visit `google.com`. The browser uses application-layer protocols to communicate with Google's servers.
- **Cybersecurity connection:** Attackers can exploit application-layer vulnerabilities, such as **SQL injection** and application-level security flaws.

---

### Layer 6 — Presentation

- **ELI5:** This layer makes sure data is represented in a format the receiving system can understand.
- **Three important functions:**
  1. Encryption and decryption.
  2. Compression and decompression.
  3. Data translation and formatting.
- **Examples:**
  - Data encoding.
  - Image/media formats such as **JPEG**, **PNG**.
  - Character encoding such as **UTF-8**.
  - Encryption concepts.
- **Real-world example:** When data is encrypted before transmission, it must be decrypted by the intended recipient.
- **Remember:** `Presentation = Data format`

---

### Layer 5 — Session

- **ELI5:** This layer manages conversations between two devices.
- **Responsibilities:**
  - Establishing sessions.
  - Maintaining sessions.
  - Terminating sessions.
  - Synchronization and recovery points.
- **Real-world example:** You log into an online service. The communication session needs to be maintained while you interact with it.
- **Remember:** `Session = Managing conversations`

---

### Layer 4 — Transport

- **ELI5:** This layer makes sure data gets delivered between applications on different devices.
- **Two extremely important protocols:**

| Feature | **TCP** | **UDP** |
| :--- | :--- | :--- |
| **Connection model** | Connection-oriented | Connectionless |
| **Reliability** | Reliable delivery | No guaranteed delivery |
| **Acknowledgements** | Uses acknowledgements | No delivery acknowledgements |
| **Overhead** | Generally more overhead | Generally less overhead |
| **Common uses** | Web traffic, file transfers | Streaming, gaming, DNS queries |

- **TCP example:** You download a file. Missing data needs to be detected and retransmitted.
- **UDP example:** You play an online multiplayer game. Low latency is important, and applications may tolerate some lost packets.
- **Cybersecurity connection:** Port scanning and firewall rules frequently involve transport-layer protocols.
- **Remember:** `Transport = TCP / UDP / Port numbers`

---

### Layer 3 — Network

- **ELI5:** This layer decides where data should go across networks.
- **Main responsibilities:**
  - Logical addressing.
  - Routing.
  - Path selection.
  - Packet forwarding.
- **Important protocols:** `IPv4`, `IPv6`, `ICMP`
- **Important device:** **Router**
- **Real-world example:** Your laptop has an IP address. When you access a website hosted in another country, routers help forward your packets towards the destination.
- **Remember:** `Network = IP address + Routing`

---

### Layer 2 — Data Link

- **ELI5:** This layer handles communication between devices on the same local network link.
- **Main responsibilities:**
  - Framing.
  - MAC addressing.
  - Error detection.
  - Media access control.
- **Important concepts:** `MAC address`, `Ethernet`, `Switches`, `VLANs`
- **Real-world example:** Your laptop communicates with your local network switch using Ethernet frames and MAC addresses.
- **Remember:** `Data Link = MAC address + Frames`

---

### Layer 1 — Physical

- **ELI5:** This is the actual physical transmission of data.
- **Deals with:**
  - Electrical signals.
  - Radio waves.
  - Light signals.
  - Cables and connectors.
  - Physical transmission characteristics.
- **Examples:**
  - Ethernet cables.
  - Fiber-optic cables.
  - Wireless radio signals.
  - Hubs and repeaters.
- **Real-world example:** When you connect your laptop to a router using an Ethernet cable, electrical signals travel through the cable.
- **Remember:** `Physical = Cables + Signals + Bits`

---

## 4. The Most Important OSI Concept: Encapsulation

> **Exam Note:** This is one of the most commonly tested concepts in networking exams.

**What happens when you send data?**  
Each layer adds its own information (headers, and sometimes trailers) before passing the data down. This process is called **encapsulation**.

![OSI Encapsulation and Protocol Data Units](./images/02_osi_encapsulation_diagram.jpg)

*Source: [CompTIA — Open Systems Interconnection Reference Model](https://production-comptiawebsite.azurewebsites.net/blog/open-systems-interconnection-reference-model)*

### Step-by-Step Example (Sending `"Hello"`)

| Layer | What Happens | Data Unit (PDU) |
| :--- | :--- | :--- |
| **Application (7)** | Creates application data | **Data** |
| **Presentation (6)** | Formats or encrypts data | **Data** |
| **Session (5)** | Manages session | **Data** |
| **Transport (4)** | Adds TCP/UDP information | **Segment** (TCP) / **Datagram** (UDP) |
| **Network (3)** | Adds IP information | **Packet** |
| **Data Link (2)** | Adds MAC information and frame trailer | **Frame** |
| **Physical (1)** | Transmits signals | **Bits** |

When the receiving computer gets the information, it removes the added information layer by layer. This reverse process is called **decapsulation**.

> **Must Remember — PDU Flow:**  
> `Data` $\to$ `Segment` $\to$ `Packet` $\to$ `Frame` $\to$ `Bits`  
> *(Application/Presentation/Session $\to$ Transport $\to$ Network $\to$ Data Link $\to$ Physical)*

---

## 5. OSI Layers and Their Devices

| Layer | Common Device / Component |
| :---: | :--- |
| **Layer 7** | Application gateway, proxy |
| **Layer 6** | Encryption / translation functions |
| **Layer 5** | Session gateways |
| **Layer 4** | Stateful firewalls, L4 load balancers |
| **Layer 3** | Router, Layer 3 switch |
| **Layer 2** | Switch, bridge |
| **Layer 1** | Hub, repeater, cables |

> **Important:** Real-world devices can operate across multiple OSI layers. These are common associations, not strict limitations.

---

## 6. OSI Model in Cybersecurity

Troubleshooting and attacks can happen at different layers:

| Layer | Example Security Issue |
| :--- | :--- |
| **Application (7)** | SQL injection, XSS |
| **Presentation (6)** | Weak encryption, insecure data encoding |
| **Session (5)** | Session hijacking |
| **Transport (4)** | TCP SYN flooding |
| **Network (3)** | IP spoofing, routing attacks |
| **Data Link (2)** | MAC spoofing, ARP poisoning |
| **Physical (1)** | Cable tapping, physical network access |

*(These are illustrative associations; some attacks span multiple layers.)*

> **Interview Tip:**  
> - *"At which OSI layer does a router operate?"* $\to$ **Layer 3 — Network Layer.**  
> - *"At which layer does a switch operate?"* $\to$ **Layer 2 — Data Link Layer** *(for a traditional Layer 2 switch).*

---

## 7. Quick Revision Sheet

### OSI Model Cheat Sheet

| Layer | Name | Keyword / Important Concept |
| :---: | :--- | :--- |
| **7** | Application | HTTP, DNS, FTP |
| **6** | Presentation | Encryption, compression |
| **5** | Session | Session management |
| **4** | Transport | TCP, UDP, ports |
| **3** | Network | IP, routing |
| **2** | Data Link | MAC, frames |
| **1** | Physical | Cables, bits |

### Five Things You MUST Remember

1. The OSI model has **7 layers**.
2. **Layer 1** is Physical; **Layer 7** is Application.
3. **Router** $\to$ **Layer 3**.
4. **Traditional switch** $\to$ **Layer 2**.
5. **Encapsulation** adds information going down; **decapsulation** removes it going up.

---

## 8. Active Learning — Check Your Understanding

> Try answering from memory before looking back at the notes.

**Q1. Which OSI layer is responsible for logical addressing and routing?**
- [ ] Transport
- [ ] Network
- [ ] Data Link
- [ ] Session

**Q2. Which layer is responsible for TCP and UDP?**
- [ ] Network
- [ ] Application
- [ ] Transport
- [ ] Data Link

**Q3. Which statement correctly describes encapsulation?**
- [ ] Removing headers from received data
- [ ] Adding protocol information as data moves down the layers
- [ ] Converting IP addresses into MAC addresses
- [ ] Encrypting all network traffic

**Q4. Practical problem-solving**  
Your laptop is connected to a switch. You can see that the Ethernet cable is physically connected, but your laptop cannot communicate with another device on the local network.

Identify:
1. Which OSI layer would you check first if you suspect a cable or signal problem?
2. Which OSI layer handles MAC addresses?
3. Which device primarily operates at that layer?

---

*Next topic: **Topic 02 — Networking Devices** (after reviewing your answers).*
