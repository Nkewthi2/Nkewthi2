<p align="center">
  <img src="./assets/banner.jpg" alt="Nguyen Trong Dat — Backend Developer" width="100%" />
</p>

<p align="center">
  <a href="mailto:nguyentrongdat181003@gmail.com">
    <img src="https://img.shields.io/badge/Email-nguyentrongdat181003%40gmail.com-1F2937?style=for-the-badge&logo=gmail&logoColor=38BDF8" alt="Email" />
  </a>
  <a href="https://messaging-platform-ecru.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-Convo_App-1F2937?style=for-the-badge&logo=vercel&logoColor=38BDF8" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/Location-Ho_Chi_Minh_City-1F2937?style=for-the-badge&logo=googlemaps&logoColor=38BDF8" alt="Location" />
</p>

---

### About Me

Hi, I'm **Nguyen Trong Dat** — a final-year **Software Engineering** student at Saigon University (graduating **01/2027**) focused on **Backend Engineering**.

- Building secure, maintainable **RESTful APIs** and real-time systems with **Java (Spring Boot)**, **PostgreSQL**, **MongoDB**, and **Redis**
- Completed a 6-month **Software Development Internship at TMA Solutions** working on **Linux** with **GitLab** workflows (Branching, Merge Requests, Code Review) and **Playwright** test automation
- Strong interest in **database design (indexing, transactions)**, **authentication & security (JWT, RBAC, Audit Logging)**, **automated testing**, and **CI/CD**
- Open to full-time **Backend Developer** opportunities and ready to expand quickly into **Python (Django)** and **Angular**

---

### Tech Stack

**Backend & Languages**

![Java](https://img.shields.io/badge/Java_21-0D1117?style=for-the-badge&logo=openjdk&logoColor=F89820)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-0D1117?style=for-the-badge&logo=springboot&logoColor=6DB33F)
![Spring Security](https://img.shields.io/badge/Spring_Security-0D1117?style=for-the-badge&logo=springsecurity&logoColor=6DB33F)
![C#](https://img.shields.io/badge/C%23_%2F_ASP.NET_Core-0D1117?style=for-the-badge&logo=dotnet&logoColor=512BD4)
![Rust](https://img.shields.io/badge/Rust_%2F_Axum-0D1117?style=for-the-badge&logo=rust&logoColor=DEA584)
![Python](https://img.shields.io/badge/Python-0D1117?style=for-the-badge&logo=python&logoColor=3776AB)
![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=for-the-badge&logo=typescript&logoColor=3178C6)

**Databases & Caching**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0D1117?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![SQL Server](https://img.shields.io/badge/SQL_Server-0D1117?style=for-the-badge&logo=microsoftsqlserver&logoColor=CC2927)
![MongoDB](https://img.shields.io/badge/MongoDB-0D1117?style=for-the-badge&logo=mongodb&logoColor=47A248)
![Redis](https://img.shields.io/badge/Redis-0D1117?style=for-the-badge&logo=redis&logoColor=DC382D)
![Flyway](https://img.shields.io/badge/Flyway-0D1117?style=for-the-badge&logo=flyway&logoColor=CC0200)

**Testing, DevOps & Frontend**

![JUnit5](https://img.shields.io/badge/JUnit_5_%2F_Mockito-0D1117?style=for-the-badge&logo=junit5&logoColor=25A162)
![Docker](https://img.shields.io/badge/Docker-0D1117?style=for-the-badge&logo=docker&logoColor=2496ED)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0D1117?style=for-the-badge&logo=githubactions&logoColor=2088FF)
![Linux](https://img.shields.io/badge/Linux-0D1117?style=for-the-badge&logo=linux&logoColor=FCC624)
![GitLab](https://img.shields.io/badge/GitLab-0D1117?style=for-the-badge&logo=gitlab&logoColor=FC6D26)
![Nginx](https://img.shields.io/badge/Nginx-0D1117?style=for-the-badge&logo=nginx&logoColor=009639)
![Playwright](https://img.shields.io/badge/Playwright-0D1117?style=for-the-badge&logo=playwright&logoColor=2EAD33)
![React](https://img.shields.io/badge/React_19-0D1117?style=for-the-badge&logo=react&logoColor=61DAFB)

---

### Featured Project: Convo — Real-Time Messaging Platform

<p align="center">
  <a href="https://github.com/Nkewthi2/messaging-platform">
    <img src="./assets/convo-architecture.jpg" alt="Convo Real-Time Messaging Architecture" width="100%" />
  </a>
</p>

> **Live Demo:** [messaging-platform-ecru.vercel.app](https://messaging-platform-ecru.vercel.app) &nbsp;|&nbsp; **Source Code:** [github.com/Nkewthi2/messaging-platform](https://github.com/Nkewthi2/messaging-platform)

- **Backend Core:** Java 21, Spring Boot 3.5, Layered Architecture, RESTful APIs & Spring WebSocket (`STOMP/SockJS`) for 1-on-1/group messaging and real-time sync.
- **Polyglot Persistence:** **PostgreSQL** (`Flyway`, `@Transactional`, 1-on-1 chat deduplication via `private_key`) + **MongoDB** (Compound Index `(conversationId, createdAt)` for cursor-based pagination).
- **Security, Redis & Audit:** **JWT + Spring Security** (`USER`/`ADMIN`), **Redis** Token Blacklist (`SHA-256 + TTL`), auth caching, multi-device presence with safe fallback, and **Audit Log (`REQUIRES_NEW`)** with Admin lookup dashboard.
- **Testing & CI/CD:** **45 Unit & Integration Tests** (`JUnit 5`, `Mockito`, `MockMvc + H2`), **86.2% line coverage** on core services (`Auth 93.1%`, `Conversation 93.0%` via **JaCoCo**), Dockerized with **GitHub Actions CI**.

---

### Other Projects

| Project | Role & Highlights | Tech Stack | Repository |
| :--- | :--- | :--- | :--- |
| **URL Shortener Backend API** | Backend Developer — Layered Architecture, JWT (Access/Refresh) + RBAC, Redis Caching, Rate Limiting Middleware, OpenAPI/Swagger, Docker | Rust, Axum, SQLx, PostgreSQL, Redis, Docker | [url_shortener](https://github.com/DATCAOTAN/url_shortener) |
| **Store Management API** | Backend Developer (Auth & RBAC) — Layered Architecture, Role-Permission CRUD APIs, Async/Await, LINQ Projection to DTOs, Scoped DI | C#, ASP.NET Core Web API, EF Core, SQL Server | [dotnet-backend](https://github.com/tongthanhdat009/dotnet-backend) |

---

<p align="center">
  <sub>Open to Backend Developer roles &nbsp;•&nbsp; Reach me at <a href="mailto:nguyentrongdat181003@gmail.com">nguyentrongdat181003@gmail.com</a></sub>
</p>
