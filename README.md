
# AlumX Backend 🚀

[![OpenGAP Spec 0.1.0](https://img.shields.io/badge/OpenGAP-0.1.0-blue.svg)](https://opengitagent.org)
[![GitAgent Passport](https://img.shields.io/badge/GitAgent%20Passport-Ready-brightgreen.svg)](https://app.hidevs.xyz/passport/submit)
[![Category](https://img.shields.io/badge/Category-Education-purple.svg)](https://app.hidevs.xyz/passport/submit)
[![Compliance](https://img.shields.io/badge/Compliance-FERPA%20%7C%20GDPR-orange.svg)](EXPLAINABILITY.md)

**AlumX** is a scalable, backend-heavy alumni networking platform designed to connect **students, alumni, and faculty** through mentorship, knowledge sharing, and AI-powered discovery.  
This repository contains the **Spring Boot backend** powering AlumX.

---

## 📚 Table of Contents

- [Overview](#-overview)
- [Core Features](#-core-features)
- [AI-Powered Capabilities](#-ai-powered-capabilities)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Database Schema (High Level)](#-database-schema-high-level)
- [API Design](#-api-design)
- [Security](#-security)
- [Project Setup](#️-project-setup)
- [Directory Structure](#-directory-structure)
- [Contribution Guidelines](#-contribution-guidelines)
- [Future Enhancements](#-future-enhancements)

---

## ✨ Core Features

### 👤 User Management
- Student, Alumni, and Professor roles
- JWT based login using email & password
- OAuth2 login (Google, LinkedIn)
- Profile completion with skills, interests, experience

### 🧑‍🏫 Mentorship System
- Students can request alumni as mentors
- Chat functionality is available between mentor and mentee.
- Alumni can accept or reject mentorship
- Professors can act as moderators/proctors

### 📝 Alumni Blogs
- Alumni can write experience-based blog posts
- Students can like, comment, and engage
- Feed ranking based on engagement like LinkedIn/Reddit

### 🔍 Smart Alumni Search
- Search alumni by:
  - Company
  - Skills
  - Domain
  - Graduation year
- AI-powered semantic search (RAG-based)

### 📄 Resume Builder
- AI-assisted resume generation
- Uses user-provided API key
- Auto-fill details, skills from AlumX profile

---

## 🏗 System Architecture

```
Client (Jetpack Compose)
        |
        v
Spring Boot API Gateway
        |
------------------------------------------------
| Auth | User | Blog | Mentor | Search | AI |
------------------------------------------------
        |
 PostgreSQL | Redis | Vector DB | Object Storage
```

---

## ⚡ Tech Stack

### Backend
- **Spring Boot 4**
- **Spring Security + OAuth2**
- **Spring Data JPA**
- **Hibernate**

### Databases
- **MySQL** – Primary database
- **Redis** – Caching & session management
- **Vector DB (Pinecone / Weaviate / FAISS)** – AI search

### AI & Search
- OpenAI / Gemini / HuggingFace APIs
- LangChain / Spring AI

### Infrastructure
- Docker
- GitHub Actions (CI/CD)
- AWS / GCP (optional)

---

### Prerequisites
- Java 21
- Maven
- PostgreSQL
- Docker
- VectorDB
- WebSockets

---

## 🛠️ Project Setup
This project uses **Spring Boot + PostgreSQL** and reads configuration from **environment variables** to keep secrets out of the codebase.

### 1️⃣ Clone the repository

```bash
git clone https://github.com/opencodeiiita/alum-x-backend.git
cd alum-x-backend
```

---

### 2️⃣ Set up PostgreSQL locally

Make sure PostgreSQL is installed and running on your system.

#### Create database and user

Login to PostgreSQL as `postgres`:

```bash
psql -U postgres
```

Then run:

```sql
CREATE DATABASE alumx;
CREATE USER alumx WITH PASSWORD 'alumx123';
GRANT ALL PRIVILEGES ON DATABASE alumx TO alumx;
```

Exit PostgreSQL:

```sql
\q
```

---

### 3️⃣ Configure environment variables

The .env file you will need, will be provided to you by the mentor

> ⚠️ **Do not commit `.env`** — it is ignored via `.gitignore`.
---

### 4️⃣ IntelliJ Configuration

Spring Boot does **not** automatically load `.env` files in IntelliJ.

#### Steps:

1. Go to **Run → Edit Configurations**
2. Select your Spring Boot run configuration
3. Under **Environment variables**, click **Load from file**
4. Select the `.env` file
5. Apply and close

---

### 5️⃣ Build and run the backend

```bash
mvn clean install
mvn spring-boot:run
```

## 🤝 Contribution Guidelines

- Follow clean architecture
- Use meaningful commit messages
- Open PRs with proper descriptions
- Avoid pushing secrets

---

## GitAgent Passport Qualification

This repository is fully compliant with the **OpenGAP Spec 0.1.0** standard and qualified for the **HiDevs GitAgent Passport**:

- **Checkpoint 1 (Validate):** Verified OpenGAP spec 0.1.0 compliance via [`agent.yaml`](agent.yaml), [`SOUL.md`](SOUL.md), [`skills/`](skills/), and [`tools/`](tools/).
- **Checkpoint 2 (Explain):** Comprehensive 5-section transparency report in [`EXPLAINABILITY.md`](EXPLAINABILITY.md) detailing RAG alumni discovery vector indexing, JPA mentorship transaction orchestration, gravity-decay feed ranking, and ATS resume synthesis gateway with FERPA/GDPR compliance.
- **Checkpoint 3 (Export):** Cross-framework export compatibility tested across OpenAI SDK, CrewAI, Claude Code, and Lyzr.
- **Target Category:** **`Education`** (Higher Education Networking, Mentorship & Backend Systems).
