# Topic 08 — Other Useful Protocols

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.4: Ports, Protocols & Traffic Types** $\cdot$ **Focus:** Networking + Cybersecurity

In the previous topic, we learned *where* network services communicate using port numbers. Now we'll learn *how* devices communicate using different network protocols.

---

## 1. ELI5 — What Is a Network Protocol?

Imagine two people communicating. They need common rules:

- What language should they use?
- How should they start a conversation?
- How should they respond?
- How should they end the conversation?

Computers also need communication rules.

> **Definition:**  
> A **network protocol** is a set of rules that defines how devices communicate and exchange data.

**Examples:**
- **HTTP** — Web communication
- **DNS** — Domain name resolution
- **ARP** — IP-to-MAC address resolution
- **ICMP** — Network diagnostics
- **TCP** — Reliable data delivery
- **UDP** — Connectionless data delivery

---

## 2. Important Network Protocols

### A. ARP — Address Resolution Protocol

![What Is ARP (Address Resolution Protocol) Diagram](./images/08_arp.jpg)

*Source: [What Is ARP? (WhatIsMyIP.com)](https://www.whatismyip.com/arp-address-resolution-protocol/)*

- **Purpose:** Maps an **IPv4 address** to a **MAC address** within a local network.
- **ELI5:** Your computer knows the destination's IP address, but Ethernet communication on the local network needs a destination MAC address. ARP helps discover it.
- **Example:** Computer A wants to communicate with `192.168.1.20` but doesn't know its MAC address. It broadcasts an ARP request: *"Who has 192.168.1.20?"* The device with that IP responds with its MAC address.
- **Important points:**
  - Works with **IPv4**.
  - Operates between the Network and Data Link layers.
  - **ARP requests** are generally **broadcast**.
  - **ARP replies** are generally **unicast**.
  - **IPv6** uses **Neighbor Discovery Protocol (NDP)**, not ARP.
- **Cybersecurity connection — ARP Spoofing:** An attacker sends fake ARP messages to associate their MAC address with another device's IP address, which can enable a **Man-in-the-Middle (MITM)** attack.

---

### B. ICMP — Internet Control Message Protocol

![Ping Command Using ICMP Echo Request and Reply](./images/08_icmp_ping.jpg)

*Source: [What Is Ping Command? (Squadcast, Medium)](https://medium.com/%40squadcast/what-is-ping-command-a-deep-dive-into-network-diagnostics-squadcast-9536d5525e4a)*

- **Purpose:** Sends network error reports and diagnostic messages.
- **Example:** Running `ping` commonly uses ICMP:

```bash
ping google.com
```

It typically sends **ICMP Echo Requests** and receives **ICMP Echo Replies**.

- **Important points:**
  - Used for diagnostics and reporting certain network errors.
  - Does **not** use TCP or UDP ports.
  - Works with IPv4 and IPv6 (**ICMPv6**).
- **Cybersecurity connection:**
  - **Ping sweeps** can discover active hosts.
  - ICMP traffic may be restricted by firewalls.
  - **ICMP tunneling** can be abused to carry hidden data.
- **Remember:** Blocking all ICMP is not always a good security practice because some ICMP messages are important for network operation.

---

### C. TCP — Transmission Control Protocol

- **Purpose:** Provides reliable, connection-oriented data delivery.
- **Key characteristics:**
  - Connection-oriented
  - Reliable delivery
  - Sequence numbers
  - Acknowledgements
  - Retransmission of lost data
  - Maintains data order
- **Example:** Downloading a file—if some data is lost during transmission, TCP can retransmit it.
- **Remember:** `TCP prioritizes reliable and ordered delivery`

---

### D. UDP — User Datagram Protocol

- **Purpose:** Provides connectionless communication with low protocol overhead.
- **Key characteristics:**
  - Connectionless
  - No built-in delivery guarantee
  - No built-in retransmission
  - No built-in ordering guarantee
  - Lower overhead than TCP
- **Examples:** DNS queries, DHCP, real-time voice and video applications.
- **Remember:** `UDP prioritizes simplicity and low overhead`

#### TCP vs. UDP Quick Comparison

| Feature | **TCP** | **UDP** |
| :--- | :--- | :--- |
| **Connection model** | Connection-oriented | Connectionless |
| **Delivery** | Reliable delivery | No delivery guarantee |
| **Acknowledgements** | Yes | No built-in acknowledgements |
| **Retransmission** | Yes | No built-in retransmission |
| **Overhead** | More overhead | Less overhead |

---

### E. SNMP — Simple Network Management Protocol

![SNMP Architecture Diagram (Manager, Agent, MIB, Polling, Traps)](./images/08_snmp.jpg)

*Source: [What Is SNMP? (Galactis)](https://www.galactis.ai/resources/blog/what-is-snmp-simple-network-management-protocol)*

- **Purpose:** Monitors and manages network devices (routers, switches, printers, servers).
- **SNMP architecture:**
  - **SNMP Manager** — Monitors network devices
  - **SNMP Agent** — Runs on the managed device
  - **MIB (Management Information Base)** — Contains managed device information

| Port | Purpose |
| :---: | :--- |
| **UDP `161`** | SNMP queries |
| **UDP `162`** | SNMP traps / notifications |

- **Cybersecurity connection:** Older SNMP versions, especially **SNMPv1** and **v2c**, may expose community strings and management information. **SNMPv3** supports authentication and encryption.

---

### F. SSH — Secure Shell

- **Purpose:** Provides secure remote command-line access.
- **Example:**

```bash
ssh user@192.168.1.10
```

- **Important points:**
  - Default port: **TCP `22`**
  - Encrypts communication
  - Supports password and key-based authentication
  - Commonly used for Linux server administration
- **Cybersecurity connection:** Attackers may attempt brute-force attacks against exposed SSH services.

---

### G. TLS — Transport Layer Security

- **Purpose:** Protects data exchanged between applications over a network (for example, HTTPS websites).
- **TLS provides:**
  - **Confidentiality** — Encryption prevents unauthorized reading.
  - **Integrity** — Helps detect unauthorized modification.
  - **Authentication** — Certificates help verify server identity.
- **Important distinction:**
  - `HTTP` = Application-layer protocol
  - `TLS` = Security protocol
  - `HTTPS` = HTTP protected using TLS

---

### H. Other Useful Protocols

| Protocol | Purpose | Important Detail |
| :--- | :--- | :--- |
| **FTP** | File transfer | Standard FTP is unencrypted |
| **SFTP** | Secure file transfer | Runs over SSH |
| **TFTP** | Simple file transfer | Uses **UDP `69`** |
| **NTP** | Time synchronization | **UDP `123`** |
| **LDAP** | Directory services | **TCP/UDP `389`** |
| **SMB** | File and printer sharing | **TCP `445`** |
| **RTP** | Real-time audio/video | Commonly uses UDP |
| **SIP** | Initiates/manages voice/video sessions | Common ports `5060`/`5061` |
| **GRE** | Tunneling protocol | IP protocol number `47` |
| **IPsec** | Network-layer security | Includes **AH** and **ESP** |

> **Note:** Protocol numbers such as GRE's `47` are **IP protocol identifiers**, not TCP/UDP port numbers.

---

## 3. Protocols Compared — Exam Revision

| Protocol | Main Purpose | Key Association |
| :--- | :--- | :--- |
| **ARP** | IP-to-MAC resolution | ARP spoofing |
| **ICMP** | Diagnostics / errors | Ping |
| **TCP** | Reliable delivery | Three-way handshake |
| **UDP** | Connectionless delivery | Low overhead |
| **SNMP** | Device monitoring | Ports `161`/`162` |
| **SSH** | Secure remote access | Port `22` |
| **TLS** | Secure communication | HTTPS |
| **NTP** | Time synchronization | Port `123` |
| **SFTP** | Secure file transfer | Over SSH |
| **SMB** | File sharing | Port `445` |

---

## 4. Real-World Cybersecurity Scenario

Imagine you are a junior SOC analyst investigating suspicious network activity. You notice:
- Multiple ARP messages associating one MAC address with different IP addresses.
- Repeated ICMP requests to several internal IP addresses.
- Numerous failed SSH login attempts.
- Unexpected SNMP queries.

| Observation | Possible Security Concern |
| :--- | :--- |
| **Suspicious ARP replies** | ARP spoofing |
| **ICMP requests to many hosts** | Host discovery / ping sweep |
| **Failed SSH logins** | Brute-force attempts |
| **Unexpected SNMP queries** | Network information gathering |

> **SOC Mindset:** A SOC analyst doesn't immediately assume an attack—they correlate events with firewall logs, endpoint telemetry, source addresses, and normal network behavior.

---

## 5. Quick Revision Sheet

### Must-Remember Points

- **ARP:** IPv4 address $\to$ MAC address *(IPv6 uses **NDP** instead of ARP)*
- **ICMP:** Network diagnostics and errors
- **TCP:** Reliable, connection-oriented
- **UDP:** Connectionless, lower overhead
- **SNMP:** Network monitoring (`UDP 161/162`)
- **SSH:** Secure remote access (`TCP 22`)
- **TLS:** Encryption, integrity, and authentication
- **NTP:** Time synchronization (`UDP 123`)
- **SFTP:** Secure file transfer over SSH
- **SMB:** File sharing (`TCP 445`)

---

## 6. Active Learning — Test Yourself

**Q1. Which protocol maps an IPv4 address to a MAC address?**
- [ ] DNS
- [ ] ARP
- [ ] ICMP
- [ ] SNMP

**Q2. Which protocol is commonly used by the `ping` command?**
- [ ] FTP
- [ ] TCP
- [ ] ICMP
- [ ] SSH

**Q3. Which protocol provides reliable, connection-oriented delivery?**
- [ ] UDP
- [ ] TCP
- [ ] ARP
- [ ] ICMP

**Q4. Which SNMP port is normally used for queries?**
- [ ] 53
- [ ] 123
- [ ] 161
- [ ] 443

**Q5. Practical scenario**  
A security analyst observes the following:
1. A device sends fake ARP replies.
2. A machine sends ICMP requests to many internal IP addresses.
3. A server receives repeated failed SSH login attempts.

Identify the possible attack or activity in each case and explain **one defensive measure** for each.

---

*Next topic: **Topic 09 — Network Communication** (how data travels between devices, encapsulation, packets, frames, MAC addresses, routing, and switching).*
