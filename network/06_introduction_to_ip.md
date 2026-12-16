# Topic 06 — Introduction to IP (Internet Protocol)

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.4: Ports, Protocols & Traffic Types** $\cdot$ **Focus:** Foundation for Subnetting

This is one of the most important topics in networking. Almost everything studied later—subnetting, routing, firewalls, network scanning, and penetration testing—depends on understanding IP addresses.

---

## 1. ELI5 — What Is an IP Address?

Imagine sending a parcel to someone. You need:

- **Sender's address**
- **Receiver's address**

Similarly, when computers communicate over a network, they use **IP addresses** to identify the source and destination of packets.

> **Definition:**  
> **IP (Internet Protocol)** — An IP address is a **logical address** assigned to a network interface for communication using IP (for example, `192.168.1.10`, an IPv4 address).

- **Remember:** `IP address = Logical network address`

---

## 2. What Is an IP Address Used For?

Three important functions:

1. Identifying a **network interface**.
2. Identifying the **network** to which it belongs.
3. Helping **routers forward packets** towards their destination.

![Simple Routed Network Example](./images/06_ip_addressing.jpg)

*Source: [Network Connection Hardware (SlideServe)](https://www.slideserve.com/kirestin-livingston/network-connection-hardware-powerpoint-ppt-presentation)*

**Example:**  
Suppose:
- **Computer A:** `192.168.1.10`
- **Computer B:** `192.168.1.20`

They are on the same subnet (assuming a `/24` prefix). When Computer A sends data to Computer B, IP addressing helps identify the destination.

---

## 3. Types of IP Addresses

There are two major IP versions: **IPv4** and **IPv6**.

### A. IPv4 — Internet Protocol Version 4

![IPv4 32-Bit Dotted Decimal Structure](./images/06_ipv4_structure.jpg)

*Source: [Complete Protocols Master Part 3: Network Layer & IP (Wasil Zafar)](https://www.wasilzafar.com/pages/series/protocols-master/protocols-master-network-layer.html)*

- IPv4 uses **32 bits** and consists of **four octets** separated by dots (for example, `192.168.1.10`).
- Each octet contains **8 bits**.

| Octet | Value |
| :---: | :---: |
| **1st** | `192` |
| **2nd** | `168` |
| **3rd** | `1` |
| **4th** | `10` |

Each octet can represent a number from `0` to `255` because 8 bits can represent:

$$2^{8} = 256 \text{ possible values } (0\text{–}255)$$

Total IPv4 addresses:

$$2^{32} = 4,294,967,296 \approx 4.3 \text{ billion addresses}$$

> **Must Remember (IPv4):**  
> `32 bits` $\cdot$ `4 octets` $\cdot$ `8 bits per octet` $\cdot$ `Dotted decimal notation`

---

### B. IPv6 — Internet Protocol Version 6

![IPv6 128-Bit Address Format](./images/06_ipv6.jpg)

*Source: [IPv4 vs IPv6 (X-VPN)](https://xvpn.io/de/blog/ipv4-vs-ipv6)*

- IPv6 uses **128 bits** (for example, `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
- **Characteristics:**
  - 128-bit address
  - Written in **hexadecimal**
  - **Eight groups** separated by colons
  - Designed to provide a vastly larger address space
- Total possible IPv6 addresses:

$$2^{128} \approx 3.4 \times 10^{38}$$

> **Must Remember:** `IPv4 = 32 bits` $\cdot$ `IPv6 = 128 bits` *(IPv6 addressing is covered in detail in Topic 31).*

---

## 4. Public IP vs. Private IP

This distinction is critical for cybersecurity.

### A. Private IP Address

- **ELI5:** Your home has multiple rooms. Each room has its own internal identifier, but outsiders don't directly use those identifiers to reach your house.
- Private IP addresses are used within private networks and are **not globally routable** on the public internet.
- **Examples:** `192.168.1.10`, `10.0.0.5`, `172.16.5.10`

#### Three Private IPv4 Ranges (RFC 1918)

| Classful Range | Private IP Range |
| :---: | :--- |
| **Class A** | `10.0.0.0` – `10.255.255.255` |
| **Class B** | `172.16.0.0` – `172.31.255.255` |
| **Class C** | `192.168.0.0` – `192.168.255.255` |

- **Memory Trick:** `10` / `172.16–31` / `192.168`

### B. Public IP Address

- A **public IP address** is globally routable on the internet, subject to routing and network policies.
- **Example:** Your ISP assigns your router a public IPv4 address.

| Private IP | Public IP |
| :--- | :--- |
| Used within private networks | Globally routable |
| Not directly internet-routable | Internet-routable |
| Commonly used behind NAT | Used for internet communication |

![NAT Mapping Private IPs to Public IP](./images/03_nat.jpg)

*Source: [IPv4 Addressing and Subnetting Fundamentals — Adem Dikkaya (Medium)](https://medium.com/%40ademdikkaya/ipv4-addressing-and-subnetting-fundamentals-c0ab59ba59ce)*

- **Cybersecurity connection:** Attackers may scan publicly reachable IP addresses to discover exposed services and vulnerable systems.

---

## 5. Static IP vs. Dynamic IP

### A. Static IP

- An IP address configured to remain fixed unless an administrator changes it.
- **Example:** A company configures its internal server with `192.168.1.100`, and it continues using that address.
- **Uses:** Servers, network infrastructure, and devices requiring predictable addressing.

### B. Dynamic IP

- An IP address assigned automatically, typically using **DHCP**, and potentially changed over time.
- **Example:** Your phone connects to college Wi-Fi and receives an available IP address.

| Feature | **Static IP** | **Dynamic IP** |
| :--- | :--- | :--- |
| **Assignment** | Manually configured or reserved | Automatically assigned |
| **Stability** | Predictable | Can change |
| **Best suited for** | Servers | Client devices |
| **Management** | Requires manual management | Easier automated management |

> **Exam Trap:** A **DHCP reservation** can give a device the same IP consistently without manually configuring that IP on the device itself.

---

## 6. Special IPv4 Addresses

Frequently tested in networking exams:

| Address / Range | Purpose |
| :--- | :--- |
| `127.0.0.1` | Loopback address |
| `0.0.0.0` | Unspecified address |
| `255.255.255.255` | Limited broadcast |
| `169.254.0.0/16` | Link-local / APIPA |
| `224.0.0.0/4` | IPv4 multicast |
| `192.0.2.0/24` | Documentation and examples |

### Important: Loopback (`127.0.0.1`)

- Commonly called `localhost`—it refers to the local machine itself.
- **Example:** Running a web server on your laptop and visiting `http://127.0.0.1` connects to your own machine.

### Important: APIPA (`169.254.0.0 – 169.254.255.255`)

- **APIPA = Automatic Private IP Addressing.**
- If a Windows device cannot obtain an IPv4 address through DHCP, it may automatically assign itself an APIPA address.
- **Example:** Your laptop connects to college Wi-Fi, the DHCP server is unavailable, and your laptop receives `169.254.25.10`. This often indicates a **DHCP or network configuration problem**.

---

## 7. Network ID vs. Host ID

An IP address contains two logical portions:
1. **Network portion**
2. **Host portion**

The **subnet mask** or **prefix length** determines which bits belong to each portion.

**Example:**  
- **IP address:** `192.168.1.10/24`  
- **Subnet mask:** `255.255.255.0`

| Portion | Value |
| :--- | :--- |
| **Network ID** | `192.168.1.0` |
| **Host ID** | `10` |

The first 24 bits identify the network; the remaining 8 bits identify the host within that subnet *(we'll calculate these properly in the subnetting module)*.

- **Remember:** `Network ID identifies the network; Host ID identifies the interface within that network`

---

## 8. IPv4 Communication Types

| Unicast | Broadcast | Multicast |
| :---: | :---: | :---: |
| ![Unicasting Diagram](./images/06_unicast.jpg) | ![Broadcasting Diagram](./images/06_broadcast.jpg) | ![Multicasting Diagram](./images/06_multicast.jpg) |
| **One sender $\to$ One receiver** | **One sender $\to$ All devices** in the local broadcast domain | **One sender $\to$ Selected group** of receivers |
| *Example:* Laptop sending a request to a web server | *Example:* An IPv4 ARP request | *Example:* Multicast video distribution |

> **Memory Trick:**  
> **Unicast** = One $\cdot$ **Broadcast** = Everyone in the broadcast domain $\cdot$ **Multicast** = Selected group

---

## 9. Real-World Example

Imagine your laptop connects to your home Wi-Fi with this configuration:

| Component | Address |
| :--- | :--- |
| **Laptop IP** | `192.168.1.10` |
| **Router IP** | `192.168.1.1` |
| **Subnet Mask** | `255.255.255.0` |
| **DNS Server** | `8.8.8.8` |
| **Public IP** | Assigned by ISP |

**What happens behind the scenes:**
1. Your laptop receives its private IP through **DHCP**.
2. Your router acts as the **default gateway**.
3. Your laptop uses **DNS** to resolve website names.
4. Your router forwards traffic to the internet.
5. **NAT/PAT** may translate your private IP and port to the public IP and port.

---

## 10. Quick Revision Sheet

### Introduction to IP — Cheat Sheet

- **IP versions:** `IPv4 = 32 bits` $\cdot$ `IPv6 = 128 bits`
- **Address types:**
  - **Private** = Internal network
  - **Public** = Globally routable
  - **Static** = Fixed configuration
  - **Dynamic** = Automatically assigned
- **Private IPv4 ranges (RFC 1918):**
  - `10.0.0.0/8`
  - `172.16.0.0/12`
  - `192.168.0.0/16`
- **Special addresses:**
  - `127.0.0.1` = Loopback
  - `169.254.x.x` = APIPA
  - `255.255.255.255` = Limited broadcast
  - `224.0.0.0/4` = Multicast
- **Communication:**
  - **Unicast** = One-to-one
  - **Broadcast** = One-to-all
  - **Multicast** = One-to-group

---

## 11. Active Learning — Test Yourself

**Q1. How many bits are in an IPv4 address?**
- [ ] 16 bits
- [ ] 32 bits
- [ ] 64 bits
- [ ] 128 bits

**Q2. Which of these is a private IPv4 address?**
- [ ] `8.8.8.8`
- [ ] `1.1.1.1`
- [ ] `192.168.1.10`
- [ ] `172.40.1.5`

**Q3. What does `127.0.0.1` represent?**
- [ ] Public IP
- [ ] Default gateway
- [ ] Loopback address
- [ ] Broadcast address

**Q4. Practical problem-solving**  
Your laptop has received this configuration:
- **IP:** `169.254.10.20`
- **Subnet Mask:** `255.255.0.0`

Answer:
1. Is this a private, public, or APIPA address?
2. What might have gone wrong with the network?
3. Which protocol normally assigns IP addresses automatically?
4. What would you troubleshoot first?

---

*Next topic: **Topic 07 — Common Ports** (HTTP, HTTPS, SSH, FTP, DNS, DHCP, SMTP, RDP, SMB, LDAP, and more—including port numbers, protocols, and cybersecurity applications).*
