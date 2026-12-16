# Topic 07 — Common Ports

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.4: Ports, Protocols & Traffic Types** $\cdot$ **Priority:** High-Priority for Cybersecurity

This topic is extremely important for cybersecurity interviews, penetration testing, network scanning, and SOC analyst roles.

---

## 1. ELI5 — What Is a Port?

Imagine your computer is an **apartment building**:

- **IP address** = Building address
- **Port number** = Apartment number
- **Protocol** = Rules for communication

Your computer has one IP address, yet multiple applications need to communicate simultaneously. Ports help the operating system identify which application or service should receive incoming network traffic.

**Example:** `192.168.1.10:443`
- `192.168.1.10` = IP address
- `443` = Port number

> **Definition:**  
> A **port number** is a logical communication endpoint used by transport-layer protocols such as **TCP** and **UDP**.

---

## 2. What Are Port Numbers?

Port numbers are **16-bit numbers**, so the possible range is:

$$0\text{–}65535$$

There are three categories:

| Range | Category | Purpose |
| :--- | :--- | :--- |
| **`0–1023`** | **Well-known ports** | Common standard services |
| **`1024–49151`** | **Registered ports** | Registered applications and services |
| **`49152–65535`** | **Dynamic / private ports** | Commonly used as temporary client ports |

> **Must Remember:** Port numbers are **16-bit values** and range from **`0` to `65535`**.

---

## 3. Most Important Common Ports

Learn these first—they are particularly relevant to CompTIA-style networking and cybersecurity interviews.

### `20 / 21` — FTP (File Transfer Protocol)
- **Port 20:** Traditional FTP data channel in active mode
- **Port 21:** FTP control channel
- **Use:** Transferring files
- **Security concern:** Standard FTP does **not** encrypt credentials or data.

### `22` — SSH (Secure Shell)
- **Use:** Encrypted remote access to systems (commonly used by Linux administrators)
- **Security concern:** Weak passwords and exposed SSH services.

### `23` — Telnet
- **Use:** Remote terminal access (sends communication **without encryption**)
- **Security concern:** Credentials can be intercepted. **SSH is preferred over Telnet.**

### `25` — SMTP (Simple Mail Transfer Protocol)
- **Use:** Sending and relaying email; port `25` is commonly used for server-to-server mail transfer.
- **Security concern:** Open mail relays and email spoofing.

### `53` — DNS (Domain Name System)
- **Use:** Converts domain names into IP addresses.
- **Transport:** Uses **UDP 53** for most ordinary queries; uses **TCP 53** for cases such as **zone transfers** and some larger responses.
- **Security concern:** DNS spoofing and cache poisoning.

### `67 / 68` — DHCP (Dynamic Host Configuration Protocol)
- **Use:** Automatically assigns IP configuration.
- **Transport:** **UDP 67** (DHCP server) $\cdot$ **UDP 68** (DHCP client)
- **Security concern:** Rogue DHCP servers.

### `80` — HTTP (Hypertext Transfer Protocol)
- **Use:** Web communication (usually unencrypted).
- **Security concern:** Traffic can be intercepted or modified if not otherwise protected.

### `110` — POP3 (Post Office Protocol v3)
- **Use:** Retrieves email from a mail server.
- **Ports:** Standard port `110` (**POP3S** commonly uses port `995`).

### `143` — IMAP (Internet Message Access Protocol)
- **Use:** Accesses and manages email on a mail server.
- **Ports:** Standard port `143` (**IMAPS** commonly uses port `993`).

### `443` — HTTPS (HTTP Secure)
- **Use:** Encrypted web communication using **TLS** (standard port `443`).
- **Security concern:** Misconfigured TLS or certificate problems.

### `3389` — RDP (Remote Desktop Protocol)
- **Use:** Remote graphical access to Windows systems (commonly uses **TCP 3389**; **UDP** is also supported).
- **Security concern:** Exposed RDP services and brute-force attempts.

---

## 4. Other Useful Ports

| Port | Service | Purpose |
| :---: | :--- | :--- |
| **`123`** | **NTP** | Time synchronization |
| **`137–139`** | **NetBIOS** | Legacy Windows networking |
| **`161 / 162`** | **SNMP** | Network monitoring / traps |
| **`389`** | **LDAP** | Directory services |
| **`445`** | **SMB** | File and printer sharing |
| **`636`** | **LDAPS** | LDAP over TLS |
| **`993`** | **IMAPS** | Secure IMAP |
| **`995`** | **POP3S** | Secure POP3 |
| **`1433`** | **Microsoft SQL Server** | Database access |
| **`3306`** | **MySQL** | Database access |
| **`5432`** | **PostgreSQL** | Database access |
| **`5900`** | **VNC** | Remote desktop access |
| **`8080`** | **HTTP alternate** | Common web application port |

### Important Security Connections

- **Port `445`:** SMB vulnerabilities and lateral movement
- **Port `3389`:** Remote access exposure
- **Port `3306`:** Exposed MySQL database
- **Port `22`:** SSH brute-force attempts
- **Port `161`:** SNMP information disclosure

> **Remember:** A port being open does **not** automatically mean a system is vulnerable.

---

## 5. TCP vs. UDP — What's the Difference?

Ports can be used with TCP or UDP (some services use both).

| Feature | **TCP** *(Connection-Oriented)* | **UDP** *(Connectionless)* |
| :--- | :--- | :--- |
| **Connection setup** | Establishes a connection | No connection setup |
| **Reliability** | Reliable delivery | No delivery guarantee |
| **Acknowledgements** | Uses acknowledgements | Lower overhead |
| **Ordering** | Maintains ordering | No built-in ordering guarantee |
| **Examples** | HTTPS, SSH | DNS queries, DHCP |

### TCP Three-Way Handshake

TCP establishes a connection through three steps:

![TCP Three-Way Handshake Diagram](./images/07_tcp_3_way_handshake.jpg)

*Source: [TCP 3-Way Handshake (jargoniseasy)](https://blog.jargoniseasy.com/tcp-3-way-handshake)*

1. **SYN** — Client requests a connection.
2. **SYN-ACK** — Server acknowledges and responds.
3. **ACK** — Client acknowledges.
4. **Connection established.**

- **Cybersecurity connection:** A **SYN flood attack** abuses TCP connection-handshake processing to exhaust server resources.

---

## 6. How to Identify Open Ports Using Nmap

**Nmap** is a network scanning tool used by security professionals to discover hosts, ports, and services.

### Example Command

```bash
nmap -sV 192.168.1.10
```

- `nmap` — Starts Nmap
- `-sV` — Attempts service/version detection
- `192.168.1.10` — Target IP address

### Example Output

```text
PORT     STATE SERVICE
22/tcp   open  ssh
80/tcp   open  http
443/tcp  open  https
3306/tcp open  mysql
```

### Interpretation

| Port | Meaning |
| :---: | :--- |
| **`22`** | SSH service detected |
| **`80`** | HTTP service detected |
| **`443`** | HTTPS service detected |
| **`3306`** | MySQL service detected |

### Three Common Port States

- **Open:** A service is listening.
- **Closed:** The host is reachable, but no service is listening.
- **Filtered:** A firewall or network filter prevents Nmap from determining the port state.

> **Ethics & Authorization:** Only scan systems you own or have explicit permission to test.

---

## 7. Quick Memory Tricks

| Port | Remember It As |
| :---: | :--- |
| **`20 / 21`** | **FTP** = File Transfer |
| **`22`** | **SSH** = Secure remote access |
| **`23`** | **Telnet** = Unencrypted remote access |
| **`25`** | **SMTP** = Send email |
| **`53`** | **DNS** = Domain names |
| **`67 / 68`** | **DHCP** = IP assignment |
| **`80`** | **HTTP** = Web |
| **`110`** | **POP3** = Retrieve email |
| **`143`** | **IMAP** = Manage email |
| **`443`** | **HTTPS** = Secure web |
| **`445`** | **SMB** = Windows file sharing |
| **`3389`** | **RDP** = Remote Windows desktop |

> **Study Tip:** Memorize ports `22`, `23`, `25`, `53`, `67/68`, `80`, `443`, `445`, and `3389` first—then learn the remaining ones.

---

## 8. Active Learning — Test Yourself

**Q1. Which port is commonly used by SSH?**
- [ ] 21
- [ ] 22
- [ ] 23
- [ ] 25

**Q2. Which port does HTTPS normally use?**
- [ ] 80
- [ ] 110
- [ ] 443
- [ ] 8080

**Q3. Which protocol automatically assigns IP addresses?**
- [ ] DNS
- [ ] SMTP
- [ ] DHCP
- [ ] FTP

**Q4. Which service is commonly associated with TCP port 445?**
- [ ] DNS
- [ ] SMB
- [ ] SSH
- [ ] RDP

**Q5. Practical scenario**  
A security analyst scans a company server and discovers:

```text
22/tcp   open ssh
80/tcp   open http
445/tcp  open microsoft-ds
3389/tcp open ms-wbt-server
```

Answer these questions:
1. Which port provides remote Linux administration?
2. Which port is associated with Windows file sharing?
3. Which port provides Windows remote desktop access?
4. Which service should the analyst investigate for unencrypted web communication?

---

*Next topic: **Topic 08 — Other Useful Protocols** (ARP, ICMP, TCP, UDP, SNMP, SSH, TLS, and other protocols—including how attackers and defenders use them).*
