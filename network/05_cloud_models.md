# Topic 05 — Cloud Models

> **Domain 1.0: Networking Concepts** $\cdot$ **Section 1.3: Cloud Concepts** $\cdot$ **Priority:** High Exam Importance

This topic is particularly important because cloud models are frequently tested in networking and cybersecurity interviews.

There are two major classifications:

1. **Cloud Service Models** — What services does the provider offer?
2. **Cloud Deployment Models** — Where and how is the cloud infrastructure deployed?

---

## 1. Cloud Service Models

There are three main service models: **IaaS**, **PaaS**, and **SaaS**.

### A. IaaS — Infrastructure as a Service

![IaaS (Infrastructure as a Service) Overview](./images/05_iaas.jpg)

*Source: [Infrastructure as a Service (GlassHouse)](https://www.glasshouse.com.tr/en/cloud-services/infrastructure-as-a-service/)*

- **ELI5:** Imagine renting an empty apartment. The landlord provides the building, but you arrange your furniture and manage your belongings. Similarly, IaaS provides virtual infrastructure, while you manage much of the software environment.

| **Provider Manages** | **Customer Manages** |
| :--- | :--- |
| Physical servers | Operating system |
| Storage hardware | Applications |
| Networking hardware | Data |
| Virtualization layer | Middleware |
| — | Runtime |

- **Examples:** Amazon EC2, Azure Virtual Machines, Google Compute Engine
- **Real-world example:** You rent an Ubuntu virtual machine from AWS and install Apache, Python, PostgreSQL, and your application—controlling the operating system and software configuration.
- **Remember:** `IaaS = Rent infrastructure`

---

### B. PaaS — Platform as a Service

![PaaS Architecture Layers](./images/05_paas.jpg)

*Source: [What Is PaaS? (Emergent Software)](https://www.emergentsoftware.net/blog/what-is-paas-platform-as-a-service-explained/)*

- **ELI5:** Imagine renting a fully furnished apartment. You don't worry about the furniture or basic facilities; you simply use the space. PaaS provides a managed environment for developing and deploying applications.

| **Provider Manages** | **Customer Manages** |
| :--- | :--- |
| Servers | Application code |
| Storage | Application data |
| Networking | Application configuration |
| Operating systems | — |
| Runtime | — |
| Middleware | — |

- **Examples:** Google App Engine, Azure App Service, Heroku
- **Real-world example:** You develop a Python application and deploy it on a managed platform without configuring the underlying operating system.
- **Remember:** `PaaS = Rent a development platform`

---

### C. SaaS — Software as a Service

![SaaS Architecture Explained](./images/05_saas.jpg)

*Source: [SaaS Architecture Explained in Simple Terms (GammaTek Solutions)](https://www.gammateksolutions.com/post/saas-architecture-explained-in-simple-terms)*

- **ELI5:** Imagine staying in a hotel. Everything is already prepared; you simply use the services. SaaS provides ready-to-use software over a network.

| **Provider Manages** | **Customer Manages** |
| :--- | :--- |
| Infrastructure | User settings |
| Operating system | Access permissions |
| Runtime | Their data and usage |
| Application | — |
| Software maintenance | — |

- **Examples:** Gmail, Microsoft 365, Salesforce
- **Real-world example:** You open Gmail in your browser and send an email. You don't install or maintain the underlying email server.
- **Remember:** `SaaS = Ready-to-use software`

---

## 2. IaaS vs. PaaS vs. SaaS — Important Comparison

### The Responsibility Ladder

![Shared Responsibility Model Across On-Premise, IaaS, PaaS, and SaaS](./images/05_responsibility_ladder.jpg)

*Source: [Cloud Computing Flashcards (Quizlet)](https://quizlet.com/788834789/cloud-computing-flashcards/)*

| Feature | **IaaS** | **PaaS** | **SaaS** |
| :--- | :--- | :--- | :--- |
| **Full name** | Infrastructure as a Service | Platform as a Service | Software as a Service |
| **Virtual servers** | Yes | Managed | Managed |
| **OS management** | Customer | Provider | Provider |
| **Application** | Customer | Customer | Provider |
| **Ready-to-use software** | No | No | Yes |
| **Customer control** | Highest | Medium | Lowest |

> **Golden Rule:**  
> - **IaaS** $\to$ Most control.  
> - **PaaS** $\to$ Focus on development.  
> - **SaaS** $\to$ Just use the software.

> **Memory Trick:**  
> `IaaS = Infrastructure` $\cdot$ `PaaS = Platform` $\cdot$ `SaaS = Software`  
> Think: **Build infrastructure** $\to$ **Build applications** $\to$ **Use applications**.

---

## 3. Cloud Deployment Models

Now we look at where cloud infrastructure is deployed and who can access it. There are four major models.

### A. Public Cloud

![Cloud Deployment Models Overview (Public, Private, Hybrid, Community)](./images/05_public_cloud.jpg)

*Source: [Cloud Concepts & Connectivity Options (Hassen Hannachi, Medium)](https://hassen-hannachi.medium.com/day-3-network-n10-009-cloud-concepts-connectivity-options-aa8785463e49)*

- **ELI5:** Like a public shopping mall. Many customers use the same facility, but their individual activities and spaces are logically separated.
- A **public cloud** is operated by a cloud provider and offers services to multiple customers.
- **Characteristics:**
  - Provider-owned infrastructure
  - Shared underlying infrastructure
  - Internet or private connectivity
  - Flexible resource allocation
  - Pay-as-you-go pricing is common
- **Examples:** AWS, Microsoft Azure, and Google Cloud
- **Remember:** `Public Cloud = Provider-operated shared infrastructure`

---

### B. Private Cloud

![Types of Private Cloud (On-Premise, Hosted, VPC)](./images/05_private_cloud.jpg)

*Source: [4 Main Types of Cloud Computing (Stackscale)](https://www.stackscale.com/blog/types-of-cloud/)*

- **ELI5:** Like owning your own private house.
- A **private cloud** is dedicated to a single organization.
- **Characteristics:**
  - Dedicated organizational environment
  - Greater control over configuration
  - Can be hosted on-premises or by a third party
  - Greater responsibility for management
- **Example:** A bank operates a private cloud for its internal systems.
- **Remember:** `Private Cloud = Dedicated to one organization`

---

### C. Hybrid Cloud

![Hybrid Cloud Architecture Overview](./images/05_hybrid_cloud.jpg)

*Source: [What Is a Hybrid Cloud Deployment? (Northflank)](https://northflank.com/blog/what-is-hybrid-cloud-deployment)*

- **ELI5:** Imagine having your own house but also renting a hotel room when you need extra space.
- A **hybrid cloud** combines private cloud infrastructure with public cloud infrastructure.
- **Characteristics:**
  - Combines public and private environments
  - Allows workloads or data to be integrated across environments
  - Offers flexibility
  - Helps manage sensitive workloads separately
- **Example:** A bank keeps certain sensitive workloads in its private cloud while using public cloud resources for less sensitive applications.
- **Remember:** `Hybrid Cloud = Public + Private`

---

### D. Community Cloud

![Community Cloud Shared by Multiple Organizations](./images/05_community_cloud.jpg)

*Source: [4 Types of Cloud Computing (HostAdvice)](https://hostadvice.com/blog/web-hosting/cloud/types-of-cloud-computing/)*

- **ELI5:** Imagine several colleges sharing one library because they have similar needs.
- A **community cloud** is shared by multiple organizations with common requirements.
- **Characteristics:**
  - Shared by specific organizations
  - Common security or compliance requirements
  - Shared infrastructure costs
  - Can be managed internally or by a third party
- **Example:** Several government departments sharing a cloud environment designed for their common requirements.
- **Remember:** `Community Cloud = Shared by organizations with common interests`

---

## 4. Deployment Models Comparison

| Model | Access | Example |
| :--- | :--- | :--- |
| **Public** | Multiple customers | AWS |
| **Private** | One organization | Bank's private cloud |
| **Hybrid** | Integrated public + private | Bank using both |
| **Community** | Specific group of organizations | Government departments |

> **Easy Memory Trick:**  
> - **Public** $\to$ Everyone *(eligible customers)*  
> - **Private** $\to$ One organization  
> - **Hybrid** $\to$ Combination  
> - **Community** $\to$ Group of organizations

---

## 5. Important Cloud Security Concepts

1. **Multi-tenancy:** Multiple customers share the same underlying cloud infrastructure while remaining logically isolated.
   - *Security concern:* A failure in isolation could expose another customer's resources.
2. **Data residency:** Refers to the geographical location where data is stored.
   - *Example:* An organization may require its data to remain within India.
3. **Data sovereignty:** Refers to the laws and regulations governing data based on its location or applicable jurisdiction.
4. **Vendor lock-in:** When moving from one cloud provider to another becomes difficult because of proprietary services, technologies, or dependencies.
5. **Cloud misconfiguration:** Incorrectly configured cloud resources can expose sensitive data or services.
   - *Example:* A storage bucket accidentally configured for public access.

---

## 6. Real-World Scenario

Imagine you're developing a college attendance application called **AttendWise**. Which cloud model would you choose for each requirement?

| Requirement | Suitable Model |
| :--- | :--- |
| Rent a Linux server and configure everything | **IaaS** |
| Deploy application code without managing servers | **PaaS** |
| Use an existing online attendance application | **SaaS** |
| Host everything on a provider's shared infrastructure | **Public Cloud** |
| Maintain a dedicated cloud for your institution | **Private Cloud** |
| Use private infrastructure plus public cloud resources | **Hybrid Cloud** |
| Several colleges share a common cloud | **Community Cloud** |

> **Key Insight:**  
> `IaaS / PaaS / SaaS` describe **service models**, while `Public / Private / Hybrid / Community` describe **deployment models**—they answer different questions.

---

## 7. Quick Revision Sheet

### Cloud Models Cheat Sheet

#### Service Models
- **IaaS** $\to$ Infrastructure $\to$ Highest control
- **PaaS** $\to$ Development platform
- **SaaS** $\to$ Ready-to-use software

#### Deployment Models
- **Public** $\to$ Multiple customers
- **Private** $\to$ Single organization
- **Hybrid** $\to$ Public + Private
- **Community** $\to$ Shared by organizations with common requirements

#### Cybersecurity Terms
- **Multi-tenancy** $\to$ Shared infrastructure, logical isolation
- **Data residency** $\to$ Where data is stored
- **Data sovereignty** $\to$ Which laws govern data
- **Vendor lock-in** $\to$ Difficult provider migration
- **Misconfiguration** $\to$ Incorrect security settings

---

## 8. Active Learning — Test Yourself

**Q1. Which cloud service model provides the highest customer control over the operating system?**
- [ ] SaaS
- [ ] PaaS
- [ ] IaaS
- [ ] Community Cloud

**Q2. Which model combines public and private cloud environments?**
- [ ] Public
- [ ] Hybrid
- [ ] Community
- [ ] Private

**Q3. Gmail is an example of which service model?**
- [ ] IaaS
- [ ] PaaS
- [ ] SaaS
- [ ] Private Cloud

**Q4. Practical scenario**  
A hospital wants to:
- Keep sensitive patient records on dedicated infrastructure.
- Use public cloud resources for its website.
- Allow both environments to work together.

Answer:
1. Which deployment model should it use?
2. Which service model would it choose if it wants to rent virtual machines and manage its own OS?
3. What cloud security risk exists if its storage is accidentally made publicly accessible?

---

*Next topic: **Topic 06 — Introduction to IP** (IPv4, IPv6, public vs. private IPs, static vs. dynamic IPs, and how devices identify each other across networks).*
