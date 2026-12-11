# Hi, I'm Priyanka 👋

💻 **Software Engineer** — Backend & Distributed Systems · AI Integration
🏢 **Currently at JMA Wireless** — building enterprise product features and internal platform tooling
📱 **Previously at Paytm Money** (One97 Communications) — production fintech systems on a large-scale B2C platform
🎓 **M.S. Computer Science** — Syracuse University (GPA 3.6/4.0)

I like backend systems that stay correct when things go wrong: retries, crashes, and thousands of users at once.

---

## 🧠 About Me

- **~3 years of engineering experience** across backend and full-stack development in fintech and enterprise environments
- Built customer-facing investment workflows and APIs at **Paytm Money** (React, Svelte), and backend REST APIs at **Syracuse University** (Node.js, PostgreSQL, RBAC, audit logging)
- Built a **high-concurrency ticket-booking platform** (Spring Boot, Redis, PostgreSQL), a **distributed job queue** (Redis, FastAPI, PostgreSQL) and an **AI-powered security log analyzer** (Gemma 3 via Ollama), all live on GitHub
- Strong in **API design**, **distributed systems**, and integrating **locally hosted LLMs** into production-style architectures

---

## 🚀 Featured Project

### [TicketRush](https://github.com/PriyaJ31/ticketrush) — zero double bookings under heavy load

A ticket-booking platform built around one promise: **no seat is sold twice and no customer is charged twice**, even when thousands of people click at the same moment.

- **Two-layer seat safety:** Redis holds (`SET NX EX`) for fairness; PostgreSQL optimistic locking plus a unique constraint for correctness
- **Idempotent payments:** safe retries with idempotency keys, a timeout treated as "unknown" rather than "failed", and automatic refunds when a seat is lost after paying
- **Reliable events:** transactional outbox → Redis Streams, with deduplication and a dead-letter stream
- **Proven, not claimed:** 5000 concurrent users competing for 500 seats → exactly **500 sold, 0 double bookings**, verified by ten SQL consistency checks; 167 automated tests; GitHub Actions CI
- **Stack:** Java 21 · Spring Boot · PostgreSQL · Redis · React · k6 · Prometheus · Grafana · Docker

### More projects

| Project | What it does | Key Engineering | Stack |
|---|---|---|---|
| [Distributed Job Processing System](https://github.com/PriyaJ31/distributed-job-processing-system) | Async job queue with full lifecycle management | Redis `BLPOP`-based queue consumption, retry-limit handling, job cancellation, PostgreSQL state persistence | FastAPI · Redis · PostgreSQL · Docker |
| [AI Security Log Analyzer](https://github.com/PriyaJ31/ai-security-log-analyzer) | Linux log ingestion → LLM-powered threat analysis | Multi-stage detection pipeline, persisted AI analysis with reuse to avoid redundant LLM calls | FastAPI · Gemma 3 (Ollama) · PostgreSQL · Docker |

---

## ⚙️ Tech Stack

**Languages:**
`Python` `Java` `JavaScript` `TypeScript` `SQL` `C++`

**Backend & Systems:**
`Spring Boot` `FastAPI` `Node.js` `Flask` `REST APIs` `JWT` `RBAC` `System Design` `Distributed Systems`

**Databases & Messaging:**
`PostgreSQL` `MySQL` `MongoDB` `Redis` `Redis Streams`

**Frontend:**
`React` `Svelte` `Tailwind` `HTML` `CSS`

**DevOps & Observability:**
`Docker` `Docker Compose` `GitHub Actions` `CI/CD` `Prometheus` `Grafana` `Linux` `Git`

**AI / ML:**
`LLMs` `Ollama (Gemma 3)` `Prompt Engineering` `scikit-learn` `NumPy` `Pandas` `NLP`

**Testing:**
`JUnit` `Testcontainers` `k6` `Pytest` `Jest` `Vitest` `Cypress` `Unit Testing` `Integration Testing`

---

## 📰 IEEE Publications

- 📄 [Smart Surveillance System Using Face Detection for Residentials](https://ieeexplore.ieee.org/document/9825346) — *IEEE Xplore, 2022*
- 📄 [A Survey Paper on Food Sensor Technologies and Their Process](https://ieeexplore.ieee.org/document/9388523) — *IEEE Xplore, 2021*

---

## 🎓 Certifications

- 🏅 **Deep Learning Specialization** (5 courses: Neural Networks and Deep Learning; Improving Deep Neural Networks; Structuring Machine Learning Projects; Convolutional Neural Networks; Sequence Models) — deeplearning.ai / Andrew Ng
- 🏅 **Machine Learning** — Stanford University / Andrew Ng

---

## 📬 Connect With Me

[![LinkedIn](https://img.shields.io/badge/LinkedIn-priyanka--jawalkar20-blue)](https://www.linkedin.com/in/priyanka-jawalkar20)
[![Email](https://img.shields.io/badge/Email-priyankajawalka%40gmail.com-red)](mailto:priyankajawalka@gmail.com)
