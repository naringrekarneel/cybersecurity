# Topic 10 — Wireless Networking

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.5: Transmission Media & Physical Layer** $\cdot$ **Priority:** Important for Cybersecurity

Ever connected your laptop to Wi-Fi at college, a café, or home? That's wireless networking in action. Because communication travels through radio waves rather than physical cables, wireless networks are also attractive targets for attackers.

---

## 1. ELI5 — What Is Wireless Networking?

In a wired network, devices communicate through physical cables. In a **wireless network**, devices communicate using **electromagnetic radio waves**.

![Wired vs Wireless Network Setup](./images/10_wireless_vs_wired.jpg)

*Source: [Networking Cables & Connectivity Solutions (Comprehensive)](https://comprehensiveco.com/networking-main/)*

A wireless router or access point sends and receives radio signals, and your laptop or smartphone connects without requiring an Ethernet cable.

- **Remember:** `Wireless networking = Communication without physical network cables`

---

## 2. Wi-Fi and IEEE 802.11

Wi-Fi is based on the **IEEE 802.11** family of wireless networking standards, which define how wireless devices communicate.

### Important Wi-Fi Standards

| Standard | Wi-Fi Generation | Frequency Bands |
| :--- | :--- | :--- |
| **`802.11a`** | Legacy | `5 GHz` |
| **`802.11b`** | Legacy | `2.4 GHz` |
| **`802.11g`** | Legacy | `2.4 GHz` |
| **`802.11n`** | **Wi-Fi 4** | `2.4 / 5 GHz` |
| **`802.11ac`** | **Wi-Fi 5** | `5 GHz` |
| **`802.11ax`** | **Wi-Fi 6 / 6E** | `2.4 / 5 / 6 GHz` |
| **`802.11be`** | **Wi-Fi 7** | `2.4 / 5 / 6 GHz` |

> **Exam Tip — Memorize These Three:**  
> - `802.11n` = **Wi-Fi 4**  
> - `802.11ac` = **Wi-Fi 5**  
> - `802.11ax` = **Wi-Fi 6** *(Wi-Fi 6E extends Wi-Fi 6 operation into `6 GHz`; Wi-Fi 7 is based on `802.11be`.)*

---

## 3. Wireless Frequency Bands

Wi-Fi commonly operates in three frequency bands:

![Wi-Fi Frequency Bands Comparison (2.4 GHz, 5 GHz, 6 GHz)](./images/10_frequency_bands.jpg)

*Source: [How to Reduce WiFi Interference in Workspaces (TekDash)](https://tekdash.com/blog/how-to-reduce-wifi-interference-in-workspaces)*

| Feature | **`2.4 GHz`** | **`5 GHz`** | **`6 GHz`** |
| :--- | :--- | :--- | :--- |
| **Coverage** | Generally longer | Generally shorter | Generally shorter |
| **Speed potential** | Lower | Higher | Higher |
| **Interference** | Often more crowded | Usually less crowded | Often less crowded |
| **Wall penetration** | Generally better | Generally weaker | Generally weaker |

### Simple Real-World Example

- In another room, **`2.4 GHz`** may provide better coverage.
- Near the router, **`5 GHz`** may provide higher speeds.
- A compatible Wi-Fi 6E or Wi-Fi 7 device may use **`6 GHz`** for additional capacity.

> **Remember:** Higher frequency does **not** automatically mean faster internet—actual performance depends on signal strength, channel width, interference, device capabilities, and network configuration.

---

## 4. Wireless Network Components

![Router, Switch, and Wireless Access Point Comparison](./images/10_wireless_components.jpg)

*Source: [Network Hardware Overview (mrpoole.co.uk)](https://www.mrpoole.co.uk/Comp01/1-3-2-network-hardware.html)*

| Component | Function |
| :--- | :--- |
| **Wireless Router** | Routes traffic between networks and often provides Wi-Fi |
| **Access Point (AP)** | Allows wireless devices to connect to a network |
| **Wireless NIC** | Enables a device to communicate wirelessly |
| **Antenna** | Transmits and receives radio signals |
| **Wireless Controller** | Centrally manages multiple access points |

> **Important Distinction — Router vs. Access Point:**  
> - **Router:** Connects different networks and forwards IP packets.  
> - **Access Point:** Provides wireless connectivity to a network.  
> *(A home Wi-Fi router commonly combines routing, switching, and access-point functionality in one device.)*

---

## 5. SSID, BSSID, and Channels

### A. SSID — Service Set Identifier
- The **name** of a Wi-Fi network (for example, `College_WiFi`).
- When you open your Wi-Fi settings, the network names you see are **SSIDs**.

### B. BSSID — Basic Service Set Identifier
- Identifies a particular wireless access point or basic service set.
- Commonly represented using the AP's **MAC address** (for example, `00:1A:2B:3C:4D:5E`).

### C. Wireless Channels
A **channel** is a portion of the frequency spectrum used for wireless communication.

![2.4 GHz Non-Overlapping Wi-Fi Channels 1, 6, and 11](./images/10_wifi_channels.jpg)

*Source: [Why Use Wi-Fi Channels 1, 6, or 11? (Oscium)](https://www.oscium.com/training/why-channels-1-6-11/)*

- In the commonly used `2.4 GHz` Wi-Fi channel plan, **channels `1`, `6`, and `11`** are traditionally selected to avoid overlap in many deployments.
- Poor channel selection can cause interference and reduce performance.

> **Remember:**  
> - **SSID** = Wi-Fi network name  
> - **BSSID** = Identifier of a particular wireless access point / basic service set  
> - **Channel** = Frequency range used for communication

---

## 6. Wireless Security Standards

> **High-Priority Exam Topic:** Wireless security protects Wi-Fi communication from unauthorized access and interception.

![Decoding WiFi Security Standards (WEP, WPA/WPA2, Enterprise, WPA3)](./images/10_wireless_security.jpg)

*Source: [Access Point Security Guide (Purple)](https://www.purple.ai/en-gb/blogs/access-point-security)*

### A. WEP — Wired Equivalent Privacy *(Obsolete and Insecure)*
- Early Wi-Fi security standard using **RC4** encryption.
- Has serious cryptographic weaknesses and can be cracked relatively easily.
- **Never use WEP.**

### B. WPA — Wi-Fi Protected Access
- Introduced as an improvement over WEP, using **TKIP**.
- Better than WEP, but now **obsolete** for modern security.

### C. WPA2
- Uses **AES-based CCMP** for strong data protection.
- Commonly uses **PSK (Pre-Shared Key)** for personal networks.
- Also supports enterprise authentication using **802.1X / EAP**.

### D. WPA3
- Newer Wi-Fi security generation.
- Uses **SAE (Simultaneous Authentication of Equals)** in Personal mode, providing stronger protection against offline password-guessing attacks than WPA2-Personal.
- Supports stronger security options in Enterprise mode.

### Security Comparison

| Standard | Main Technology | Security Status |
| :--- | :--- | :--- |
| **WEP** | RC4 | **Insecure** |
| **WPA** | TKIP | **Outdated** |
| **WPA2** | AES-CCMP | Strong when configured correctly |
| **WPA3** | SAE / modern encryption | **Stronger modern option** |

> **Must Remember:** **WPA3** is the preferred modern option when supported by your devices and network.

---

## 7. Wireless Authentication Methods

### A. Personal Mode (PSK)
- **PSK = Pre-Shared Key.** Users connect using a shared Wi-Fi password (e.g., `MyHomeWifi@2026`).
- Everyone allowed to connect uses the same password.
- Commonly associated with **WPA2-Personal** and **WPA3-Personal**.

### B. Enterprise Mode

![802.1X Authentication Architecture (Supplicant, Authenticator, RADIUS Server)](./images/10_enterprise_8021x.jpg)

*Source: [Troubleshooting 802.1X RADIUS & EAP Authentication (Purple)](https://www.purple.ai/en-us/guides/troubleshooting-8021x-authentication-failures)*

- Used in organizations such as colleges and companies.
- Commonly uses **802.1X** authentication, **EAP (Extensible Authentication Protocol)**, and a **RADIUS** authentication server.
- **Example:** Connecting to college Wi-Fi using your student username and password so each user authenticates individually instead of sharing one password.

| Feature | **Personal** | **Enterprise** |
| :--- | :--- | :--- |
| **Access model** | Shared Wi-Fi password | Individual authentication |
| **Mechanism** | PSK or SAE | `802.1X` / `EAP` |
| **Typical environment** | Home networks | Organizations |
| **Administration** | Simpler management | Centralized authentication |

---

## 8. Wireless Attacks

This is where networking meets penetration testing.

### A. Evil Twin Attack

![Evil Twin Wi-Fi Man-in-the-Middle Attack Diagram](./images/10_evil_twin_mitm.jpg)

*Source: [MITM Attacks & How to Prevent Them (WorkOS)](https://workos.com/blog/mitm-attacks-prevention)*

- An attacker creates a fake Wi-Fi access point imitating a legitimate network (e.g., legitimate `College_WiFi` vs. fake `College_WiFi_Free`).
- When a user connects to the fake network, the attacker may intercept traffic, capture credentials through phishing pages, or manipulate connections.
- **Prevention:**
  - Verify the correct network name and access point.
  - Use properly configured **WPA2 / WPA3** security.
  - Avoid entering credentials into suspicious captive portals.
  - Use **HTTPS** and a trusted **VPN** when appropriate.

### B. Deauthentication Attack
- An attacker sends forged **802.11 deauthentication frames** to disconnect wireless clients.
- **Possible impact:** Users lose Wi-Fi connectivity, suffer repeated disconnections, or may be tricked into joining a fake access point.
- **Prevention:** Use **Protected Management Frames (`802.11w` / PMF)**, preferably required where compatible.

### C. Rogue Access Point
- An unauthorized access point connected to an organization's network (e.g., an employee secretly installs a personal Wi-Fi router in the office, bypassing security controls).
- **Prevention:** Wireless intrusion detection, network access controls, and regular wireless audits.

### D. Packet Sniffing
- An attacker captures wireless network traffic; unencrypted or poorly protected communication may expose sensitive information.
- **Prevention:** Use WPA2/WPA3 correctly, use HTTPS, avoid insecure protocols, and monitor suspicious wireless activity.

### E. Wi-Fi Password Attacks
- Attackers attempt password guessing or offline password cracking against captured authentication material.
- **Prevention:** Use long, unique passwords; prefer **WPA3** where supported; avoid dictionary-based passwords; and disable **WPS PIN-based access** where possible.

---

## 9. Wireless Security Tools

| Tool | Purpose |
| :--- | :--- |
| **Wireshark** | Captures and analyzes network packets |
| **Kismet** | Wireless network discovery and monitoring |
| **Aircrack-ng** | Wireless security auditing suite |
| **Nmap** | Discovers network hosts and services |
| **Acrylic Wi-Fi** | Wireless network analysis on supported Windows setups |

> **Authorization Reminder:** Only audit networks and devices you own or have explicit permission to test.

---

## 10. Quick Revision Sheet

### Wireless Networking — Cheat Sheet

- **Standards:** `802.11n` = Wi-Fi 4 $\cdot$ `802.11ac` = Wi-Fi 5 $\cdot$ `802.11ax` = Wi-Fi 6 $\cdot$ `802.11be` = Wi-Fi 7
- **Frequency bands:** `2.4 GHz` = longer coverage $\cdot$ `5 GHz` = higher speed potential $\cdot$ `6 GHz` = additional spectrum for compatible devices
- **Identification:** **SSID** = Network name $\cdot$ **BSSID** = AP / basic service set identifier $\cdot$ **Channel** = Frequency range
- **Security:** **WEP** = Insecure $\cdot$ **WPA** = Outdated $\cdot$ **WPA2** = AES-CCMP $\cdot$ **WPA3** = SAE in Personal mode
- **Authentication:** **Personal** = PSK / SAE $\cdot$ **Enterprise** = 802.1X / EAP / RADIUS
- **Common attacks:** Evil Twin, Deauthentication, Rogue AP, Packet sniffing, Password attacks

---

## 11. Active Learning — Test Yourself

**Q1. Which IEEE standard represents Wi-Fi 6?**
- [ ] `802.11n`
- [ ] `802.11ac`
- [ ] `802.11ax`
- [ ] `802.11be`

**Q2. Which Wi-Fi security standard uses SAE in Personal mode?**
- [ ] WEP
- [ ] WPA
- [ ] WPA2
- [ ] WPA3

**Q3. What does SSID represent?**
- [ ] MAC address of a router
- [ ] Wi-Fi network name
- [ ] Wireless encryption key
- [ ] Frequency channel

**Q4. Which attack uses a fake access point imitating a legitimate Wi-Fi network?**
- [ ] SYN flood
- [ ] Evil Twin
- [ ] ARP poisoning
- [ ] DNS tunneling

**Q5. Practical scenario**  
You are working as a junior cybersecurity analyst at a college. Students report that their devices repeatedly disconnect from the college Wi-Fi. You discover another access point broadcasting a network name almost identical to the official college network.

Answer:
1. Which wireless attack might be taking place?
2. What is a rogue access point?
3. Which security feature can help protect against forged deauthentication frames?
4. Mention two steps the college should take to investigate and prevent this incident.

---

*Next topic: **Topic 11 — Ethernet Standards** (Ethernet generations, speeds, IEEE standards, full-duplex vs. half-duplex, and how wired LAN communication works).*
