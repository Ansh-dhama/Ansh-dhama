<!--
  ANSH DHAMA | GitHub Profile README
  Theme: Black + Neon Green
  Animated, in-README banner: Capsule Render + Readme Typing SVG
-->

<div align="center">
  <!-- Animated header banner (no separate image file required) -->
  <img
    src="https://capsule-render.vercel.app/api?type=rounded&color=0:050A07,100:102A1D&height=210§ion=header&text=ANSH%20DHAMA&fontSize=52&fontColor=00FF88&fontAlignY=40&desc=SOFTWARE%20DEVELOPMENT%20ENGINEER%20%7C%20JAVA%20%7C%20SPRING%20BOOT%20%7C%20DISTRIBUTED%20SYSTEMS&descSize=13&descAlignY=64&animation=fadeIn"
    width="100%"
    alt="Ansh Dhama — Software Development Engineer"
  />
</div>

<div align="center">
  <!-- Animated typing line -->
  <img
    src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1000&color=00FF88¢er=true&vCenter=true&width=800&lines=Java+Backend+%26+Distributed+Systems;Spring+Boot+%7C+PostgreSQL+%7C+Redis+%7C+Kafka;Building+reliable+backend+systems;1100%2B+DSA+problems+solved+in+Java"
    alt="Animated introduction"
  />
</div>

<div align="center">
  <a href="https://www.linkedin.com/in/ansh-dhama-java/">
    <img src="https://img.shields.io/badge/LinkedIn-0B0F0C?style=for-the-badge&logo=linkedin&logoColor=00FF88" alt="LinkedIn" />
  </a>
  <a href="mailto:dhamaansh19@gmail.com">
    <img src="https://img.shields.io/badge/Email-0B0F0C?style=for-the-badge&logo=gmail&logoColor=00FF88" alt="Email" />
  </a>
  <a href="https://github.com/Ansh-dhama">
    <img src="https://img.shields.io/badge/GitHub-0B0F0C?style=for-the-badge&logo=github&logoColor=00FF88" alt="GitHub" />
  </a>
  <a href="https://leetcode.com/u/dev_dhama/">
    <img src="https://img.shields.io/badge/LeetCode-1900%2B-0B0F0C?style=for-the-badge&logo=leetcode&logoColor=00FF88" alt="LeetCode" />
  </a>
  <a href="https://codolio.com/profile/anshdhamaa">
    <img src="https://img.shields.io/badge/Codolio-Top%2015%20NIET-0B0F0C?style=for-the-badge&logo=codeforces&logoColor=00FF88" alt="Codolio" />
  </a>
</div>

---

## 👨‍💻 About Me

```java
public final class AnshDhama {
    String role      = "Software Development Engineer";
    String focus     = "Java Backend & Distributed Systems";
    String education = "B.Tech CSE @ NIET | Expected May 2028";
    String location  = "Greater Noida, India";

    String[] interests = {
        "Backend Engineering",
        "System Design",
        "Applied AI & LLM-powered Systems"
    };

    String currentProject = "Doctor-AI Teleconsultation Backend";
}
```

I build backend applications with **Java and Spring Boot**, focusing on secure APIs, concurrency, data consistency, and reliable distributed workflows. I also enjoy exploring systems from the fundamentals—such as TCP servers and persistence—to production-oriented backend architecture.

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%"><img src="https://img.shields.io/badge/1100%2B-00FF88?style=flat-square&labelColor=0B0F0C" alt="1100 plus" /><br/><sub><b>DSA Problems</b></sub></td>
      <td align="center" width="25%"><img src="https://img.shields.io/badge/1900%2B-00FF88?style=flat-square&labelColor=0B0F0C" alt="1900 plus" /><br/><sub><b>LeetCode Rating</b></sub></td>
      <td align="center" width="25%"><img src="https://img.shields.io/badge/TOP%2015-00FF88?style=flat-square&labelColor=0B0F0C" alt="Top 15" /><br/><sub><b>NIET · Codolio</b></sub></td>
      <td align="center" width="25%"><img src="https://img.shields.io/badge/2026-00FF88?style=flat-square&labelColor=0B0F0C" alt="2026" /><br/><sub><b>Internship</b></sub></td>
    </tr>
  </table>
</div>

## 🛠️ Technical Skills

| Category | Technologies |
|---|---|
| **Languages** | Java, SQL |
| **Backend & Frameworks** | Spring Boot, Spring Security, Spring Data JPA, Spring Modulith, REST APIs, JWT, Flyway |
| **Databases, Cache & Messaging** | PostgreSQL, MySQL, Redis, Apache Kafka, MinIO (S3-compatible) |
| **AI & Applied LLMs** | Spring AI, LLMs, RAG, LangChain, LangGraph, AI Agents |
| **Core CS & Design** | DSA, OOP, DBMS, Operating Systems, Computer Networks, Multithreading, LLD, SOLID, Design Patterns |
| **Tools & DevOps** | Git, GitHub, Maven, Docker, Docker Compose, Postman, Swagger / OpenAPI |

## 💼 Experience

### Intern Software Engineer · GoPrimeLink Technology Private Limited

<sub>June 2026 – September 2026 · Greater Noida, India</sub>

- Developed and maintained **Java and Spring Boot REST APIs** for delivery-platform user and order-management workflows using a layered backend architecture.
- Implemented business logic, DTO validation, centralized exception handling, SQL-backed persistence, and Spring Security across assigned modules.
- Wrote and executed unit and development test cases before repository commits; supported API integration, debugging, and sprint estimates.

## 🚀 Featured Projects

### 🩺 Doctor-AI · Teleconsultation & Clinical Triage Backend

<sub>In Progress · Java · Spring Boot · Spring AI · PostgreSQL · Redis · Apache Kafka · Spring Security · Flyway · MinIO · Docker</sub>

A modular backend for teleconsultation workflows, clinical triage support, payments, and asynchronous lab-document processing.

| Engineering Focus | Implementation |
|---|---|
| **Modular architecture & security** | Modular monolith with Spring Modulith, Flyway migrations, JWT/RBAC authentication, doctor verification checks, and immutable audit logs. |
| **Concurrency-safe scheduling** | UTC-based slot scheduling using Redis caching, distributed locks, and PostgreSQL row locking to prevent concurrent double-bookings. |
| **Payments & ledger** | Idempotent payment APIs, verified webhooks, a 7-day follow-up pass flow, and a double-entry ledger for balance correctness. |
| **AI & reliable events** | PII-redacted clinical briefs with Spring AI; asynchronous MinIO/Kafka lab-PDF processing with DLQ retries and the Transactional Outbox pattern. |

<details>
<summary><b>Doctor-AI architecture overview</b></summary>

```mermaid
flowchart LR
    A[Client / API] --> B[Spring Boot Modules]
    B --> C[Spring Security · JWT/RBAC]
    B --> D[(PostgreSQL)]
    B --> E[(Redis Cache & Locks)]
    B --> F[Transactional Outbox]
    F --> G[Apache Kafka]
    G --> H[MinIO Lab Documents]
    B --> I[Spring AI Clinical Briefs]
    D --> J[Immutable Audit Logs]
```

</details>

### ⚡ Mini Redis · Redis-like Key-Value Server

<sub>Java · TCP Sockets · RESP · RDB</sub>

A Redis-inspired server built from the ground up to explore networking, protocol parsing, in-memory data handling, key expiration, and persistence.

- Implemented a **TCP socket server** supporting persistent `redis-cli` client connections.
- Built RESP command parsing and command handling for `PING`, `ECHO`, `SET`, and `GET`.
- Added key expiration through `SET PX` and startup persistence loading from RDB snapshot files.

<div align="center">
  <a href="https://github.com/Ansh-dhama?tab=repositories">
    <img src="https://img.shields.io/badge/Explore%20All%20Repositories-0B0F0C?style=for-the-badge&logo=github&logoColor=00FF88" alt="Explore all repositories" />
  </a>
</div>

## 🏆 Achievements & Problem Solving

<div align="center">
  <a href="https://leetcode.com/u/dev_dhama/">
    <img src="https://img.shields.io/badge/LEETCODE_KNIGHT-1900%2B_RATING-0B0F0C?style=for-the-badge&logo=leetcode&logoColor=00FF88" alt="LeetCode Knight badge and 1900 plus rating" />
  </a>
  <a href="https://codolio.com/profile/anshdhamaa">
    <img src="https://img.shields.io/badge/CODOLIO-TOP_15_NIET-0B0F0C?style=for-the-badge&logo=codeberg&logoColor=00FF88" alt="Top 15 NIET on Codolio" />
  </a>
  <br/><br/>
  <img src="https://leetcard.jacoblin.cool/dev_dhama?theme=dark&font=Fira%20Code&ext=contest" alt="LeetCode statistics card" />
</div>

<div align="center">
  <table>
    <tr>
      <td>🏅 <b>LeetCode Knight</b><br/><sub>1,900+ contest rating</sub></td>
      <td>🧠 <b>1,100+ DSA problems</b><br/><sub>Java problem solving</sub></td>
    </tr>
    <tr>
      <td>📈 <b>Top 15 at NIET</b><br/><sub>Codolio competitive programming rank</sub></td>
      <td>🧩 <b>LLD practice</b><br/><sub>SOLID principles and design patterns</sub></td>
    </tr>
  </table>
</div>

## 🎯 Current Focus

```text
[01] Java & Spring       → backend internals, security, transactions, concurrency
[02] System Design       → HLD, scalability, caching, messaging, data consistency
[03] Applied AI          → Spring AI, RAG, LLM workflows, AI agents
[04] Engineering Quality → testing, Docker, observability, reliable delivery
```

## 📊 GitHub Activity

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Ansh-dhama&show_icons=true&hide_border=true&bg_color=0B0F0C&title_color=00FF88&icon_color=00FF88&text_color=C9D1D9&ring_color=00FF88" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Ansh-dhama&layout=compact&hide_border=true&bg_color=0B0F0C&title_color=00FF88&text_color=C9D1D9" alt="Most used languages" />
  <br/>
  <img width="95%" src="https://github-readme-activity-graph.vercel.app/graph?username=Ansh-dhama&bg_color=0B0F0C&color=00FF88&line=00FF88&point=FFFFFF&area=true&hide_border=true" alt="GitHub contribution activity graph" />
</div>

## 🎓 Education

**Bachelor of Technology · Computer Science and Engineering**  
Noida Institute of Engineering and Technology (NIET), Greater Noida  
<sub>Expected graduation: May 2028</sub>

---

<div align="center">
  <!-- Animated footer banner is also embedded directly in this README -->
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:103B28,100:050A07&height=120§ion=footer&animation=fadeIn"
    width="100%"
    alt="Black and neon green footer"
  />
  <img src="https://komarev.com/ghpvc/?username=Ansh-dhama&label=PROFILE%20VIEWS&color=00FF88&style=flat-square" alt="Profile views" />
  <br/><br/>
  <b>BACKEND FIRST. SYSTEMS THINKING. BUILDING WITH PURPOSE.</b>
</div>
