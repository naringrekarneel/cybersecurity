# Topic 04 — Designing the Cloud

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.3: Cloud Concepts** $\cdot$ **Focus:** Exam + Interview Prep

---

## 1. ELI5 — What Is Cloud Computing?

Imagine you want to store **100 GB** of files. You have two choices:

| Option A: Traditional Computing | Option B: Cloud Computing |
| :--- | :--- |
| Buy a physical server | Rent storage from a cloud provider |
| Purchase storage | Access it through the internet |
| Install software | Increase or decrease storage whenever required |
| Maintain hardware | Pay according to the service and usage |
| Pay for electricity and maintenance | Offload physical hardware management |

That's cloud computing!

> **Definition:**  
> **Cloud computing** is the delivery of computing resources—such as servers, storage, databases, networking, and software—over a network, usually the internet.

### Examples of Cloud Providers

| Amazon Web Services (AWS) | Microsoft Azure | Google Cloud | Oracle Cloud Infrastructure |
| :---: | :---: | :---: | :---: |
| ![Amazon Web Services (AWS)](./images/04_aws.jpg) | ![Microsoft Azure](./images/04_azure.jpg) | ![Google Cloud](./images/04_gcp.jpg) | ![Oracle Cloud Infrastructure](./images/04_oracle_cloud.jpg) |

---

## 2. How Cloud Computing Works

![What Is the Cloud Diagram](./images/04_cloud_vs_dedicated.jpg)

*Source: [Cloud vs Dedicated Server (AgilityPortal)](https://agilityportal.io/blog/cloud-vs-dedicated-server)*

How a typical cloud request flows:

1. You request a service using your laptop.
2. Your request travels through the internet.
3. The cloud provider receives your request.
4. Its infrastructure processes your request.
5. You receive the result.

**Example:** When you upload a photo to Google Drive, cloud infrastructure stores that photo so you can access it later from anywhere.

---

## 3. Five Essential Characteristics of Cloud Computing

> **Exam Note:** These are the five essential characteristics defined in the **NIST cloud computing model**.

1. **On-demand self-service:** Users can provision resources whenever required without manually contacting the provider.
   - *Example:* Creating a virtual machine from the AWS console.
2. **Broad network access:** Cloud services are accessible through networks using different devices.
   - *Example:* Accessing cloud storage using a phone, laptop, or tablet.
3. **Resource pooling:** Cloud providers share underlying computing resources among multiple customers using logical isolation.
   - *Example:* Multiple companies use the same cloud provider's infrastructure.
4. **Rapid elasticity:** Resources can quickly scale up or down based on demand.
   - *Example:* An e-commerce website increases server capacity during a major sale.
5. **Measured service:** Cloud usage is monitored and measured.
   - *Example:* Paying according to storage consumed or computing resources used.

> **Memory Trick:**  
> **On-demand** $\cdot$ **Broad access** $\cdot$ **Resource pooling** $\cdot$ **Rapid elasticity** $\cdot$ **Measured service**

---

## 4. Cloud Architecture — Important Components

Cloud architecture describes how cloud infrastructure is designed and how its components interact.

![Cloud Computing Architecture (Front End and Back End)](./images/04_cloud_architecture.jpg)

*Source: [Cloud Computing Explained (UniAthena)](https://uniathena.com/cloud-computing-explained)*

There are two major sides connected by the internet or network:

| **Front End** *(User-Facing Side)* | **Back End** *(Provider Infrastructure)* |
| :--- | :--- |
| Browser | Servers |
| Mobile application | Databases |
| Client devices | Storage |
| User interface | Virtualization |

- **Front End:** What the user interacts with.
- **Back End:** Where processing, storage, and infrastructure management happen.

---

## 5. Important Cloud Infrastructure Components

### A. Virtualization

![Server Virtualization with Hypervisor and VMs](./images/04_virtualization.jpg)

*Source: [Server Virtualization (OC Cloud9)](https://www.occloud9.com/server-virtualization/)*

- **ELI5:** Imagine one physical computer behaving like several independent computers.
- Virtualization allows multiple **virtual machines (VMs)** to run on one physical machine.
- **Example:** One physical server hosts:
  - **VM 1:** Linux web server
  - **VM 2:** Windows application server
  - **VM 3:** Database server
- **Hypervisor:** Software or firmware that creates and manages virtual machines.

| Hypervisor Type | Description | Examples |
| :---: | :--- | :--- |
| **Type 1** | Runs directly on physical hardware | VMware ESXi, Microsoft Hyper-V |
| **Type 2** | Runs on top of a host operating system | VirtualBox, VMware Workstation |

- **Remember:** `Virtualization = Multiple virtual machines on physical hardware`

---

### B. Containers

![Containers vs Virtual Machines Architecture](./images/04_containers.jpg)

*Source: [What Is Docker? (Subbarami Reddy, Medium)](https://subbaramireddyk.medium.com/what-is-docker-9032e4a1c30e)*

- Containers package an application and its dependencies into isolated environments.
- Unlike traditional VMs, containers generally **share the host operating system's kernel**.
- **Example:** Docker containers running different microservices.
- **Remember:** `VM = Virtualized machine` $\cdot$ `Container = Isolated application environment`

---

### C. Scalability

Scalability means increasing or decreasing resources to handle workload changes.

| Horizontal Scaling *(Scale Out)* | Vertical Scaling *(Scale Up)* |
| :---: | :---: |
| ![Horizontal Scaling (Scale-Out)](./images/04_horizontal_scaling.jpg) | ![Vertical Scaling](./images/04_vertical_scaling.jpg) |
| Adding more servers or instances | Increasing CPU, RAM, or capacity of an existing server |
| *Example:* 2 servers $\to$ 10 servers | *Example:* 8 GB RAM $\to$ 32 GB RAM |

> **Exam Trap:** **Horizontal** = **Scale out** $\cdot$ **Vertical** = **Scale up**

---

### D. High Availability

- **High availability** means designing systems to remain operational despite failures.
- **Example:** A website uses multiple servers. If one server fails, another continues serving requests.
- **Remember:** `High availability = Minimize downtime`

---

### E. Redundancy

- **Redundancy** means having backup components or resources available.
- **Examples:**
  - Backup power supplies
  - Multiple network connections
  - Replicated servers
  - Backup storage systems
- **Remember:** `Redundancy = Backup components`

---

### F. Fault Tolerance

- **Fault tolerance** means a system can continue operating even when certain components fail.
- **Example:** A critical system uses redundant hardware and automatically continues functioning when one component fails.

#### Difference Summary

| Concept | Meaning |
| :--- | :--- |
| **Redundancy** | Extra backup resources |
| **High Availability** | Minimize service downtime |
| **Fault Tolerance** | Continue operation despite failures |

---

## 6. Cloud Security — Shared Responsibility Model

![AWS Shared Responsibility Model Diagram](./images/04_shared_responsibility.jpg)

*Source: [Security of the AWS Infrastructure (AWS Documentation)](https://docs.aws.amazon.com/whitepapers/latest/introduction-aws-security/security-of-the-aws-infrastructure.html)*

This is one of the most important cybersecurity concepts in cloud computing.

- **ELI5:** Imagine renting a house. The landlord maintains the building structure, but you are responsible for locking your doors and protecting your belongings. Cloud security works similarly—responsibilities are divided between the cloud provider and the customer.

| **Cloud Provider** | **Customer** |
| :--- | :--- |
| Physical data centers | User accounts |
| Physical hardware | Password security |
| Physical network infrastructure | Data protection |
| Infrastructure security | Access permissions |
| Hypervisor *(depending on service)* | Application configuration |

*(The exact responsibility split changes according to the cloud service model.)*

- **Example:** If you accidentally make a cloud storage bucket publicly accessible, that is generally a **customer-side** security misconfiguration. The cloud provider does not automatically guarantee that your stored data is private.

> **Must Remember:**  
> - **Security OF the cloud** $\to$ **Provider's** responsibility.  
> - **Security IN the cloud** $\to$ **Customer's** responsibility *(depending on service model)*.

---

## 7. Important Cloud Networking Concepts

| Concept | Explanation |
| :--- | :--- |
| **VPC** | Virtual Private Cloud; a logically isolated network |
| **Subnet** | Divides a network into smaller networks |
| **VPN Gateway** | Connects networks through VPN tunnels |
| **Security Group** | Controls traffic to associated cloud resources |
| **Load Balancer** | Distributes traffic across instances |
| **CDN** | Delivers content from distributed edge locations |
| **Availability Zone** | Isolated infrastructure location within a cloud region |
| **Region** | Geographical cloud infrastructure area |

**Example:** AWS VPC allows an organization to create a logically isolated virtual network in AWS.

---

## 8. Quick Revision Sheet

### Cloud Computing Cheat Sheet

- **Cloud computing** $\to$ Computing resources over a network
- **Virtualization** $\to$ Multiple VMs on physical hardware
- **Hypervisor** $\to$ Manages VMs (Type 1 bare-metal, Type 2 hosted)
- **Container** $\to$ Isolated application environment (shares host OS kernel)
- **Horizontal scaling** $\to$ Add servers (*Scale out*)
- **Vertical scaling** $\to$ Increase server resources (*Scale up*)
- **High availability** $\to$ Minimize downtime
- **Redundancy** $\to$ Backup components
- **Fault tolerance** $\to$ Continue despite failures
- **Shared responsibility** $\to$ Provider (*Security OF*) + Customer (*Security IN*)
- **Five cloud characteristics:** On-demand, Broad access, Resource pooling, Rapid elasticity, Measured service

---

## 9. Active Learning — Test Yourself

**Q1. Which cloud characteristic allows users to provision resources without contacting the provider?**
- [ ] Resource pooling
- [ ] On-demand self-service
- [ ] Measured service
- [ ] Broad network access

**Q2. Adding more servers to handle increased traffic is called:**
- [ ] Vertical scaling
- [ ] Redundancy
- [ ] Horizontal scaling
- [ ] Virtualization

**Q3. Which component manages virtual machines?**
- [ ] Firewall
- [ ] Hypervisor
- [ ] DNS
- [ ] Load balancer

**Q4. Practical scenario**  
An e-commerce website experiences massive traffic during a festival sale. The company:
- Adds 10 more servers.
- Distributes traffic across all servers.
- Keeps backup servers available if one fails.

Identify:
1. Which scaling technique is used?
2. Which networking component distributes traffic?
3. Which concept helps minimize downtime?

---

*Next topic: **Topic 05 — Cloud Models** (IaaS, PaaS, SaaS, public cloud, private cloud, hybrid cloud, and community cloud).*
