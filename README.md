<h1 align="center">Islavath Praveen Naik</h1>
<p align="center"><strong>Java Backend Engineer</strong> · Spring Boot · Microservices · Distributed Systems · Event-Driven Architecture</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Immediate%20Joiner-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Location-Hyderabad%2C%20India-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Relocation-Open-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/B.Tech-2026%20(8.01%20CGPA)-teal?style=for-the-badge" />
</p>

<p align="center">
  <a href="mailto:naikp3256@gmail.com"><img src="https://img.shields.io/badge/Email-naikp3256@gmail.com-red?style=flat-square&logo=gmail" /></a>
  <a href="https://www.linkedin.com/in/islavath-praveen-naik/"><img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin" /></a>
  <a href="https://leetcode.com/u/naik3256"><img src="https://img.shields.io/badge/LeetCode-500%2B%20DSA-FFA116?style=flat-square&logo=leetcode&logoColor=black" /></a>
  <a href="https://github.com/praveennaik94"><img src="https://img.shields.io/badge/GitHub-praveennaik94-181717?style=flat-square&logo=github" /></a>
</p>

---

### Summary
Backend-focused **Java Software Engineer** experienced in building production-grade REST APIs, transactional workflows, and event-driven microservices with **Spring Boot, PostgreSQL, Redis, and Apache Kafka**. Recently delivered **40+ REST endpoints** in a Modular Monolith e-commerce backend at RayMedis. Strong problem-solving foundation with **500+ DSA problems** solved across LeetCode, GeeksforGeeks, and CodeChef.

---

### Impact at a Glance

| **40+** | **500+** | **~40%** | **Immediate** |
|:---:|:---:|:---:|:---:|
| REST APIs Shipped in Production | DSA Problems Solved | API Latency Reduced (JPQL Tuning) | Availability / Notice Period |

---

### Core Technical Stack

| Domain | Technologies |
|---|---|
| **Backend & APIs** | Java, Spring Boot, Spring Data JPA, Hibernate, REST APIs, OpenFeign |
| **Architecture** | Microservices, Modular Monolith, Saga Pattern, Event-Driven Systems |
| **Data & Caching** | PostgreSQL, MySQL, Redis (TTL Caching, OTP Verification) |
| **Messaging & Security** | Apache Kafka, Spring Security, RBAC |
| **AI Integration** | LangChain4j, Ollama (`llama3.2:1b`), OpenAI |
| **Engineering & Tools** | Git, GitHub, Maven, Gradle, Docker, Postman, IntelliJ IDEA |
| **CS Fundamentals** | Data Structures & Algorithms, OOP, DBMS, SOLID, ACID |

---

### Experience

**Software Trainee Associate — RayMedis**  
*Visakhapatnam · Oct 2026 – Dec 2026*

* Architected and delivered backend modules for an **E-Commerce Store Management Application** using Spring Boot and a **Modular Monolith** architecture.
* Shipped **40+ REST endpoints** covering Store Management, Product Catalog, SKU Management, Order Processing, and partial shipment workflows.
* Designed normalized **PostgreSQL** schemas with transactional business logic using Spring Data JPA and Hibernate.
* Standardized request validation, centralized exception handling, and end-to-end API verification via Postman.

---

### Featured Engineering Projects

#### **Digital Banking System with Real-Time Fraud Detection**
`Java` · `Spring Boot` · `Apache Kafka` · `Redis` · `PostgreSQL` · `OpenFeign` · `Spring Security`
* **Distributed Transactions (Saga Pattern):** Orchestrated inter-service transfers between `TransactionService` and `AccountService` via OpenFeign (`AccountServiceClient`), with automated compensating refunds on failed or flagged transfers.
* **Event-Driven Fraud Pipeline:** Decoupled transfer execution from risk evaluation using **Apache Kafka** (`KafkaTemplate`) to publish transaction events, consume fraud verdicts, block compromised accounts, and finalize valid transfers (`processCleanResult`).
* **Secure OTP Verification:** Built time-bound OTP verification backed by **Redis** (`verification:otp:<key>`) with TTL expiration and null-safe lookup guards prior to executing debits.

#### **AI-Powered Conversational Assistant (ChatHelper)**
`Java` · `Spring Boot` · `LangChain4j` · `Ollama (llama3.2:1b)` · `OpenAI`
* Built a provider-agnostic `ChatHelper` orchestration layer supporting both local (**Ollama**) and cloud (**OpenAI**) LLMs.
* Implemented isolated per-user conversational state using `MessageWindowChatMemory` to preserve context across turns without cross-user leakage.
* Enabled progressive, low-latency responses using `StreamingChatModel`.

#### **Healthcare Appointment Management System**
`Java` · `Spring Boot` · `PostgreSQL` · `Apache Kafka` · `Spring Security`
* Built an event-driven notification workflow using Kafka producers and consumers for asynchronous appointment alerts.
* Implemented role-based access control (RBAC) via Spring Security and designed normalized PostgreSQL schemas.

#### **Multi-Canteen Management System**
`Java` · `Spring Boot` · `MySQL` · `REST APIs`
* Developed **15+ REST APIs** with DTO patterns, RBAC (Admin, Canteen, Student), and centralized `@ControllerAdvice` exception handling.
* Prevented race conditions on concurrent orders using **optimistic locking**.
* Reduced API response time by **~40%** through JPQL query tuning, indexing, and schema optimization.

---

### Education & Credentials
* **B.Tech in Electronics & Communication Engineering** — Vidya Jyothi Institute of Technology, Hyderabad *(May 2026 · CGPA: 8.01/10)*
* **Certifications:** Java Full Stack Developer *(Wipro)* · DSA in Java *(Great Learning)* · AI Foundations *(Oracle)* · Networking Basics *(Cisco)*
* **Leadership:** Program Coordinator, **HOPE NGO** — Led cross-team coordination and stakeholder communication.

### Coding Profiles
[LeetCode](https://leetcode.com/u/naik3256) · [GeeksforGeeks](https://www.geeksforgeeks.org/profile/praveen000) · [CodeChef](https://www.codechef.com/users/naik1234)
