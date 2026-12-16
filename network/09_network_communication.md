# Topic 09 — Network Communication

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.4: Ports, Protocols & Traffic Types** $\cdot$ **Focus:** Core Networking Concept

So far, we've learned IP addresses, ports, and protocols. Now let's connect everything and answer the big question: **What actually happens when you send data from your laptop to another computer?**

---

## 1. ELI5 — How Does Network Communication Work?

Imagine sending a parcel to your friend:

1. You prepare the item.
2. Pack it into a box.
3. Write the destination address.
4. Send it through a delivery network.
5. Your friend receives and opens the box.

Network communication works similarly. When you send data:
- Data is divided into smaller pieces.
- Each piece gets networking information.
- Devices forward it towards its destination.
- The receiver processes the information and reconstructs the original data.

This process is called **encapsulation** and **decapsulation**.

---

## 2. Encapsulation — How Data Is Prepared

![OSI and TCP/IP Encapsulation Diagram](./images/09_encapsulation.jpg)

*Source: [How the Internet Really Works? (İclal Aca, Medium)](https://medium.com/%40iclalaca.ai/how-the-internet-really-works-6d20edd70d98)*

**Encapsulation** means adding protocol information (headers and sometimes trailers) as data moves down the network layers.

| Layer | Data Unit (PDU) | What Happens |
| :--- | :--- | :--- |
| **Application** | **Data** | Application creates information |
| **Transport** | **Segment** (TCP) / **Datagram** (UDP) | Adds port information |
| **Network** | **Packet** | Adds source and destination IP |
| **Data Link** | **Frame** | Adds source and destination MAC |
| **Physical** | **Bits** | Transmits signals |

### Example (Opening a Website)

1. **Application** layer creates an HTTP request.
2. **Transport** layer adds TCP information, including port numbers.
3. **Network** layer adds IP addresses.
4. **Data Link** layer adds MAC addresses.
5. **Physical** layer sends the bits through the medium.

> **Remember the Order:**  
> `Data` $\to$ `Segment` $\to$ `Packet` $\to$ `Frame` $\to$ `Bits`  
> *(For UDP, the transport PDU is called a **datagram**.)*

---

## 3. Decapsulation — How Data Is Received

![TCP/IP Decapsulation Process](./images/09_decapsulation.jpg)

*Source: [Bagaimana Data Ditransmisikan? (TOBI, Medium)](https://tobb.medium.com/menyelami-kedalaman-koneksi-3-bagaimana-data-ditransmisikan-478200cb20b0)*

**Decapsulation** is the reverse process when the destination receives the data:

1. **Physical** layer receives bits.
2. **Data Link** layer processes the frame and removes its header/trailer.
3. **Network** layer processes the IP packet.
4. **Transport** layer processes the TCP segment or UDP datagram.
5. **Application** layer receives the original data.

| Encapsulation | Decapsulation |
| :--- | :--- |
| **Sender side** | **Receiver side** |
| Adds headers / trailers | Processes and removes headers / trailers |
| Moves **down** the layers | Moves **up** the layers |

---

## 4. MAC Address vs. IP Address

This is a very common interview question.

![MAC and IP Addressing Across a Local Network](./images/09_mac_vs_ip.jpg)

*Source: [MAC and IP Addressing (Jatin Yadav, Medium)](https://medium.com/%40Phennixjatin_7x/mac-and-ip-addressing-eeba12efc036)*

### MAC Address
- Identifies a network interface at the **Data Link** layer.
- **Example:** `00:1A:2B:3C:4D:5E`
- Commonly **48 bits** for Ethernet MAC addresses, usually written in **hexadecimal**.
- Used for **local network frame delivery**.

### IP Address
- A logical address used for communication across IP networks.
- **Example:** `192.168.1.10`
- **IPv4** = `32 bits` $\cdot$ **IPv6** = `128 bits`
- Used for **logical addressing and routing**.

| Feature | **MAC Address** | **IP Address** |
| :--- | :--- | :--- |
| **OSI Layer** | Data Link layer (Layer 2) | Network layer (Layer 3) |
| **Type** | Physical / interface identifier | Logical address |
| **Size** | Commonly 48 bits | IPv4: 32 bits *(IPv6: 128 bits)* |
| **Scope / Purpose** | Local frame delivery | Packet routing across networks |
| **Assignment** | Usually assigned to interface | Assigned/configured for network communication |

> **Important:** MAC addresses can be changed or **spoofed**—they are not guaranteed permanent hardware identities.

---

## 5. Switch vs. Router — How They Forward Data

| Switch (Layer 2) | Router (Layer 3) |
| :---: | :---: |
| ![Switch Connecting Devices in a LAN](./images/09_switch.jpg) | ![Router Connecting Separate Networks](./images/09_router.jpg) |
| Operates primarily at **Layer 2** | Operates at **Layer 3** |
| Uses **MAC addresses** | Uses **IP addresses** |
| Connects devices in a **LAN** | Connects **different networks** |
| Maintains a **MAC address table** | Maintains a **routing table** |

### How Does a Switch Work?

Suppose **PC A** (MAC `AA`) sends a frame to **PC B** (MAC `BB`). The switch:

1. Receives the frame.
2. Learns the source MAC address (`AA`) and incoming port.
3. Checks its **MAC address table**.
4. Forwards the frame to the port associated with PC B's MAC address (`BB`).
5. If the destination MAC is unknown, the switch generally **floods** the frame out other ports in the same VLAN, except the incoming port.

### How Does a Router Work?

Suppose **PC A** (`192.168.1.10`) sends traffic to a destination server (`8.8.8.8`). The router:

1. Receives the IP packet inside an Ethernet frame.
2. Removes the incoming Layer 2 frame header/trailer.
3. Examines the **destination IP address**.
4. Checks its **routing table**.
5. Forwards the packet using a **new Layer 2 frame** for the next network link.

> **Very Important Interview Point:**  
> The IP packet's source and destination **IP addresses** normally remain the same end-to-end *(NAT can modify IP addresses and transport ports)*, while the **Layer 2 MAC addresses change at each routed hop**.

---

## 6. How Data Travels Across the Internet

![Journey of a Packet Across the Internet](./images/09_internet_journey.jpg)

*Source: [How the Internet Actually Works (Shahper Shahin, Substack)](https://shahpershahin.substack.com/p/how-the-internet-actually-works-packets)*

Let's say you visit `google.com`. Here is a simplified journey:

1. **DNS resolution:** Your device finds the IP address associated with the domain.
2. **Transport:** TCP or QUIC/UDP establishes the required transport communication.
3. **Encapsulation:** Your device prepares packets and frames.
4. **Local delivery:** Your switch or Wi-Fi access point forwards traffic towards the router.
5. **Routing:** Your router forwards packets towards the ISP.
6. **Internet routing:** Multiple routers forward packets towards the destination.
7. **Destination:** The server receives and processes the request.
8. **Response:** The server sends data back to your device.

Notice that the same communication uses multiple protocols at different layers.

---

## 7. Unicast, Broadcast, and Multicast Recap

These determine how data is delivered:

| Unicast | Broadcast | Multicast |
| :---: | :---: | :---: |
| ![Unicasting Diagram](./images/06_unicast.jpg) | ![Broadcasting Diagram](./images/06_broadcast.jpg) | ![Multicasting Diagram](./images/06_multicast.jpg) |
| **One sender $\to$ One receiver** | **One sender $\to$ All devices** in the broadcast domain | **One sender $\to$ Selected group** of receivers |
| *Example:* Laptop communicating with a web server | *Example:* ARP request in IPv4 | *Example:* Multicast streaming |

---

## 8. Collision Domain vs. Broadcast Domain

- **Collision Domain:** A network area in which simultaneous transmissions can collide.
  - **Hub:** All connected devices share **one** collision domain.
  - **Traditional full-duplex switch:** Each port is its **own** collision domain.
- **Broadcast Domain:** A network area in which Layer 2 broadcasts are propagated.
  - Devices in the same VLAN generally share a broadcast domain.
  - **Routers** separate broadcast domains by default.
  - **VLANs** divide a switched network into separate broadcast domains.

| Feature | **Collision Domain** | **Broadcast Domain** |
| :--- | :--- | :--- |
| **Focus** | Related to collisions | Related to broadcast traffic |
| **Primary separator** | Switch separates collision domains per port | Router separates broadcast domains |
| **Additional note** | Full-duplex Ethernet avoids collisions | VLANs divide broadcast domains |

---

## 9. Cybersecurity Connection

Understanding network communication helps security professionals identify suspicious traffic:

| Activity | Networking Concept Involved |
| :--- | :--- |
| **Packet sniffing** | Capturing network traffic |
| **ARP spoofing** | MAC/IP address association |
| **IP spoofing** | Forged source IP |
| **MAC flooding** | Switch MAC table exhaustion |
| **SYN flood** | TCP connection establishment |
| **MITM** | Intercepting communication |
| **Network scanning** | Discovering hosts and services |

### Useful Linux Commands

```bash
# Display network interfaces and IP addresses
ip addr

# Display routing table
ip route

# Display MAC and neighbor information
ip neigh

# Test connectivity
ping 8.8.8.8

# Trace the network path
traceroute google.com
```

*(These commands are especially useful when starting hands-on networking and cybersecurity labs.)*

---

## 10. Quick Revision Sheet

### Network Communication — Cheat Sheet

- **Encapsulation:** Adding headers/trailers going down.
- **Decapsulation:** Processing and removing headers/trailers going up.
- **PDU Order:** `Data` $\to$ `Segment / Datagram` $\to$ `Packet` $\to$ `Frame` $\to$ `Bits`.
- **MAC address:** Local Layer 2 delivery.
- **IP address:** Logical addressing and routing.
- **Switch:** Primarily MAC-based forwarding.
- **Router:** IP-based packet forwarding.
- **Unicast:** One-to-one $\cdot$ **Broadcast:** One-to-all in a broadcast domain $\cdot$ **Multicast:** One-to-selected-group.
- **Collision domain:** Where collisions can occur *(separated per switch port)*.
- **Broadcast domain:** Where broadcasts are propagated *(separated by routers / VLANs)*.

---

## 11. Active Learning — Test Yourself

**Q1. What is encapsulation?**
- [ ] Removing network headers
- [ ] Adding protocol headers and trailers
- [ ] Encrypting every packet
- [ ] Assigning IP addresses

**Q2. Which address does a traditional Layer 2 switch primarily use for forwarding?**
- [ ] IP address
- [ ] Port number
- [ ] MAC address
- [ ] Domain name

**Q3. Which device separates broadcast domains by default?**
- [ ] Hub
- [ ] Repeater
- [ ] Router
- [ ] Bridge

**Q4. What happens when a switch receives a frame with an unknown destination MAC address?**
- [ ] Drops it immediately
- [ ] Floods it within the same VLAN, except the incoming port
- [ ] Sends it to the DNS server
- [ ] Changes its IP address

**Q5. Practical scenario**  
PC A wants to communicate with a server located on a different network. Explain:
1. Which device will PC A generally send the frame to first?
2. Which address does the router inspect to determine where to forward the packet?
3. Will the Layer 2 destination MAC address remain the same across every routed hop?
4. What is the process called when headers are added at the sender and processed at the receiver?

---

*Next topic: **Topic 10 — Wireless Networking** (Wi-Fi standards, wireless security, encryption, authentication, access points, frequency bands, and common wireless attacks).*
