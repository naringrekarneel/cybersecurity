# Topic 03 — Networking Functions

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.2: Network Appliances & Applications** $\cdot$ **Priority:** High Exam Importance

---

## 1. ELI5 — What Are Networking Functions?

Imagine connecting your laptop to college Wi-Fi. Several things happen behind the scenes:

- Your laptop receives an **IP address**.
- It discovers the **network gateway**.
- It translates **website names into IP addresses**.
- It communicates with websites.
- **Security systems** monitor the traffic.

All these tasks are performed by different networking services and functions.

---

## 2. Important Networking Functions

### 1. DHCP — Dynamic Host Configuration Protocol

![DHCP DORA Process Diagram](./images/03_dhcp.jpg)

- **Purpose:** Automatically assigns IP configuration to devices.
- **Typically provides:**
  - IP address
  - Subnet mask
  - Default gateway
  - DNS server
- **ELI5:** Imagine entering a college classroom. The teacher automatically assigns you a seat. DHCP does something similar by assigning network configuration to your device.

#### How DHCP Works — The DORA Process

| Step | Stage | Description |
| :---: | :--- | :--- |
| **D** | **Discover** | Client searches for a DHCP server |
| **O** | **Offer** | DHCP server offers an IP address |
| **R** | **Request** | Client requests the offered IP address |
| **A** | **Acknowledge** | Server confirms the IP assignment |

#### Important Exam Facts

- **Protocol:** DHCP
- **Transport:** UDP
- **Server port:** `67`
- **Client port:** `68`
- **Allocation:** Automatic
- **Remember:** `DHCP = Automatically gives IP addresses`

---

### 2. DNS — Domain Name System

![DNS Resolution Process Diagram](./images/03_dns.jpg)

- **Purpose:** Converts domain names into IP addresses (e.g., `google.com` $\to$ IP address).
- **ELI5:** Imagine saving someone's name in your phone instead of memorizing their phone number. Humans remember domain names; computers communicate using IP addresses.

#### How DNS Works

1. You enter `google.com`.
2. Your device checks its local **DNS cache**.
3. If necessary, it asks a **DNS resolver**.
4. The resolver finds the corresponding IP address (querying root, TLD, and authoritative nameservers as needed).
5. Your browser connects to that IP address.

#### Important Exam Facts

- **Default DNS port:** `53`
- Uses **UDP** for many ordinary queries.
- Uses **TCP** for some queries, including **zone transfers** and responses requiring TCP.
- **Remember:** `DNS = Name to IP address`

---

### 3. NAT — Network Address Translation

![NAT Translation Between Private IPs and Public IP](./images/03_nat.jpg)

*Source: [IPv4 Addressing and Subnetting Fundamentals — Adem Dikkaya (Medium)](https://medium.com/%40ademdikkaya/ipv4-addressing-and-subnetting-fundamentals-c0ab59ba59ce)*

- **Purpose:** Translates IP addresses, commonly between private and public addressing.
- **ELI5:** Imagine an apartment building. Every apartment has an individual room number, but the entire building has one public street address.

#### Example

| Device | Private IP |
| :--- | :--- |
| **Laptop** | `192.168.1.10` |
| **Phone** | `192.168.1.11` |
| **Desktop** | `192.168.1.12` |

All three devices can share **one public IPv4 address** when accessing the internet through a router using **PAT**.

#### Types of NAT

| Type | Function |
| :--- | :--- |
| **Static NAT** | One-to-one permanent mapping |
| **Dynamic NAT** | Maps private addresses to addresses from a public pool |
| **PAT** (Port Address Translation) | Multiple private devices share a public IP using port numbers |

- **Remember:** `NAT = IP address translation`

---

### 4. VPN — Virtual Private Network

![VPN Encrypted Tunnel Diagram](./images/03_vpn.jpg)

*Source: [What Is VPN Monitoring? (Checkmk)](https://checkmk.com/guides/what-is-vpn-monitoring)*

- **Purpose:** Creates a protected connection across an untrusted network.
- **ELI5:** Imagine sending a confidential letter inside a locked box. Anyone transporting the box can see it, but cannot easily read its contents. A VPN creates an **encrypted tunnel** between endpoints.
- **Common uses:**
  - Remote employee access
  - Secure communication over public Wi-Fi
  - Connecting multiple office networks
  - Protecting data in transit
- **Important:** A VPN does **not** automatically make you anonymous or protect you from every cyberattack.
- **Remember:** `VPN = Secure encrypted tunnel`

---

### 5. Proxy Server

![Forward Proxy Server Diagram](./images/03_proxy.jpg)

*Source: [Forward Proxy vs Reverse Proxy Servers (miniOrange)](https://www.miniorange.com/blog/forward-proxy-vs-reverse-proxy/)*

- **Purpose:** Acts as an intermediary between a client and another server.
- **ELI5:** Imagine asking a friend to collect information from a shop instead of visiting the shop yourself. The proxy receives your request and forwards it.
- **Common uses:**
  - Content filtering
  - Access control
  - Caching
  - Monitoring
  - Hiding the client's IP address from the destination in some configurations
- **Types:**
  - **Forward Proxy:** Represents clients.
  - **Reverse Proxy:** Sits in front of servers and handles requests from clients.
- **Remember:** `Proxy = Intermediary`

---

### 6. Load Balancer

![Load Balancer Distributing Client Traffic Across Web Servers](./images/03_load_balancer.jpg)

*Source: [F5 BIG-IP LTM and TMOS (sFlow Blog)](https://blog.sflow.com/2013/06/f5-big-ip-ltm-and-tmos-1140.html)*

- **Purpose:** Distributes incoming traffic across multiple servers.
- **ELI5:** Imagine a restaurant with five cashiers. Instead of sending every customer to one cashier, customers are distributed among available cashiers.
- **Common uses:**
  - High availability
  - Better performance
  - Scalability
  - Fault tolerance
- **Remember:** `Load Balancer = Distributes traffic`

---

### 7. IDS and IPS

#### IDS — Intrusion Detection System

![Intrusion Detection System Workflow](./images/03_ids.jpg)

- Detects suspicious activity and generates **alerts**.

#### IPS — Intrusion Prevention System

![Intrusion Prevention System Workflow](./images/03_ips.jpg)

- Detects and can **actively block** malicious traffic.

#### IDS vs. IPS Comparison

| Feature | **IDS** | **IPS** |
| :--- | :--- | :--- |
| **Capability** | Detects threats | Detects and prevents threats |
| **Placement** | Generally passive | Generally inline |
| **Action** | Generates alerts | Can drop malicious packets |
| **Primary Focus** | Monitoring focus | Prevention focus |

- **Cybersecurity example:** An **IDS** detects suspicious network traffic and alerts the security team. An **IPS** can detect the same traffic and block it.
- **Remember:** `IDS = Detect` $\cdot$ `IPS = Detect + Prevent`

---

### 8. CDN — Content Delivery Network

![CDN Content Delivery and Caching Flow Diagram](./images/03_cdn.jpg)

*Source: [Cloud Networking & CDN Guide (Wasil Zafar)](https://www.wasilzafar.com/pages/series/cloud-computing/cloud-networking-cdn-guide.html)*

- **Purpose:** Delivers content through geographically distributed servers.
- **ELI5:** Imagine a company opening multiple warehouses in different cities so customers receive products faster. CDNs work similarly.
- **Common uses:**
  - Faster website loading
  - Reduced latency
  - Reduced load on origin servers
  - Better availability
- **Example:** A user in India may receive website images from a nearby CDN edge server instead of a distant origin server.
- **Remember:** `CDN = Faster content delivery`

---

## 3. Master Comparison Table

| Function | Main Purpose | Must-Know Keyword |
| :--- | :--- | :--- |
| **DHCP** | Assigns IP configuration | DORA |
| **DNS** | Resolves domain names | Name $\to$ IP |
| **NAT** | Translates IP addresses | Private $\to$ Public |
| **VPN** | Protected communication | Encrypted tunnel |
| **Proxy** | Intermediary | Forward requests |
| **Load Balancer** | Distributes traffic | Multiple servers |
| **IDS** | Detects threats | Alert |
| **IPS** | Blocks threats | Prevention |
| **CDN** | Delivers content faster | Edge servers |

---

## 4. Important Exam Ports

| Protocol | Port | Transport |
| :--- | :---: | :--- |
| **DHCP Server** | `67` | UDP |
| **DHCP Client** | `68` | UDP |
| **DNS** | `53` | UDP / TCP |
| **HTTP** | `80` | TCP |
| **HTTPS** | `443` | TCP *(also QUIC over UDP)* |
| **VPN — IPsec IKE** | `500` | UDP |
| **IPsec NAT-T** | `4500` | UDP |

*(The full port list will be covered in **Topic 07 — Common Ports**.)*

---

## 5. Real-World Scenario: Opening a Website

Imagine connecting your laptop to Wi-Fi and opening `youtube.com`. Behind the scenes:

1. **DHCP:** Your laptop receives an IP address and other network settings.
2. **DNS:** Your laptop resolves `youtube.com` into an IP address.
3. **Router + NAT:** Your traffic is forwarded towards the internet, with address translation if required.
4. **Firewall:** Network security rules inspect and allow or block traffic.
5. **Load Balancer / CDN:** Depending on the service architecture, requests are distributed and content may be delivered from nearby edge servers.
6. **VPN *(optional)*:** If configured, traffic may travel through an encrypted VPN tunnel.

This is how several networking functions cooperate to make a simple website request work.

---

## 6. Quick Revision Sheet

### Must Remember

- **DHCP** $\to$ Assigns IP $\to$ **DORA**
- **DNS** $\to$ Resolves names into IP addresses
- **NAT** $\to$ Translates IP addresses
- **VPN** $\to$ Encrypted tunnel
- **Proxy** $\to$ Intermediary
- **Load Balancer** $\to$ Distributes traffic
- **IDS** $\to$ Detects suspicious activity
- **IPS** $\to$ Detects and blocks
- **CDN** $\to$ Delivers content efficiently

### Three Common Exam Traps

1. **DNS is not exclusively UDP** — it also uses **TCP** (e.g., zone transfers and large responses).
2. **NAT and PAT are not exactly the same** — PAT is a specific type of NAT using port numbers so multiple private IPs share one public IP.
3. **IDS detects; IPS can actively prevent** — passive alerting vs. inline blocking.

---

## 7. Active Learning — Your Turn!

**Q1. Which protocol automatically assigns IP addresses to devices?**
- [ ] DNS
- [ ] DHCP
- [ ] NAT
- [ ] VPN

**Q2. Which service translates domain names into IP addresses?**
- [ ] Proxy
- [ ] CDN
- [ ] DNS
- [ ] IDS

**Q3. Which system detects suspicious activity and generates alerts?**
- [ ] IPS
- [ ] IDS
- [ ] NAT
- [ ] Load Balancer

**Q4. Practical problem-solving**  
A company has 100 employees. All employees access the internet using a single public IPv4 address. The company also wants to distribute incoming website traffic across three servers and block malicious network packets.

Identify:
1. Which networking function allows employees to share one public IP?
2. Which device/function distributes traffic across three servers?
3. Which security system can block malicious packets?

---

*Next topic: **Topic 04 — Designing the Cloud** (after checking your answers).*
