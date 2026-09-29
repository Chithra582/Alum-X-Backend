# EXPLAINABILITY — AlumX Backend Agent

> **Admissibility & Transparency Report for OpenGAP / Agent Passport**  
> *Agent Name:* AlumX Backend Agent (`alumx-backend-agent`)  
> *Specification:* OpenGAP v0.1.0  
> *Domain:* Education / Higher Education Networking & Backend Systems  

---

## 1. Overview & Pedagogical Purpose

AlumX Backend Agent is an autonomous Spring Boot backend systems intelligence, RAG vector retrieval orchestrator, and mentorship transaction manager designed for **AlumX** (Java 21 + Spring Boot + PostgreSQL + Redis + Vector DB). The underlying platform powers user authentication, alumni discovery, real-time mentorship chat, blog engagement ranking, and AI resume builder integrations.

The agent's primary pedagogical purpose is to provide a rock-solid, scalable infrastructure that fosters meaningful academic-to-industry mentorship. By orchestrating semantic vector search, enforcing atomic transactional transitions, calculating fair community engagement scores, and preserving student data privacy under FERPA and GDPR standards, the agent enables seamless institutional collaboration.

---

## 2. How the Agent Decides (Decision-Making Logic)

AlumX Backend Agent operates across a deterministic, multi-stage decision pipeline that grounds every operation in ACID compliance and secure enterprise patterns:

```
[Incoming REST / WebSocket Request] ──> [Spring Security & JWT Gate] ──> [Business Domain & Service Routing]
                                                                                            │
                                                                                            ▼
[Validated JSON Response / Event] <── [FERPA / PII Sanitization Gate] <── [JPA Transaction & Persistence]
```

### 2.1 API Ingestion & JWT Authentication Filter
- **Decision:** Determines whether incoming requests carry valid cryptographic tokens and appropriate role claims.
- **Rules:**
  - Validates JWT signature, expiration timestamp, and issuer claims.
  - Resolves user security principal and assigns role authorities: `ROLE_STUDENT`, `ROLE_ALUMNI`, or `ROLE_PROFESSOR`.
  - Rejects expired or malformed tokens immediately with HTTP 401 Unauthorized.

### 2.2 Vector RAG Matching & Similarity Ranking
- **Decision:** Executes high-dimensional vector search to surface the most relevant alumni mentors.
- **Rules:**
  - Converts student query parameters (skills, target domain, interests) into semantic vector embeddings.
  - Executes cosine similarity queries against the Vector DB with metadata filtering (e.g. `is_active_mentor == true`).
  - Limits results to top-k candidates and enriches records with relational PostgreSQL data via Redis cache.

### 2.3 Transactional Mentorship State Progression
- **Decision:** Governs application lifecycle transitions between students and alumni.
- **Rules:**
  - Student initiates request: verifies student has not exceeded active request limits.
  - Alumni accepts: transitions state to `ACTIVE`, creates a dedicated WebSocket chat room, and updates mentor capacity.
  - Professor proctor flags: transitions state to `SUSPENDED` and triggers an administrative audit event.

### 2.4 Feed Engagement & Decay Computation
- **Decision:** Computes feed ranking scores for alumni blog posts using engagement velocity and time decay.
- **Rules:**
  - Score formula: `Score = (Upvotes * 2 + Comments * 3) / (Age_Hours + 2)^1.5`.
  - Boosts posts written by verified alumni mentors in high-demand skill categories.
  - Caches ranked post IDs in Redis with a 15-minute time-to-live (TTL) to minimize database load.

---

## 3. Data Sources & Inputs Used

| Data Input | Source | Purpose | Data Handling & Privacy |
|---|---|---|---|
| **User Authentication Tokens** | Spring Security / OAuth2 | Authenticating sessions and verifying role authorities | Cryptographically signed JWTs; validated ephemerally; secrets protected in environment variables |
| **Relational Entity Records** | PostgreSQL Database | Managing user profiles, mentorship applications, and blog posts | Normalized schema; protected by JPA transaction isolation; encrypted at rest |
| **Alumni Semantic Embeddings** | Vector DB (Pinecone / Weaviate / FAISS) | Powering semantic mentor discovery and skill matching | High-dimensional numeric vectors; anonymous identifier mapping |
| **Cached Session & Feed Lists** | Redis In-Memory Store | Caching frequent API responses and user active sessions | In-memory key-value store with strict TTL expiration |

AlumX Backend Agent complies with enterprise educational standards:
- **Strict FERPA & GDPR Boundaries:** Academic performance records, private messages, and contact details are shielded from unauthorized discovery.
- **Stateless Inference & Token-Based Secrets:** Secrets are loaded via environment variables; LLM inference requests carry no permanent server-side state.
- **Zero Commercial Data Mining:** User profiles and interaction histories are never monetized or exported to commercial data brokers.
- **Right to Erasure:** Database architecture implements cascading soft and hard deletes to fulfill GDPR data deletion mandates.

---

## 4. Known Limitations & Failure Modes

Reviewers, system administrators, and developers should note the following operational constraints:

1. **Vector Embedding Drift in Emerging Technical Domains:**
   - *Limitation:* Specialized or brand-new technical terminology may lack semantic density in static pre-trained embedding models.
   - *Mitigation:* The agent combines dense vector similarity with exact keyword indexing (hybrid search) to ensure complete query recall.

2. **Database Concurrency and Mentorship Quota Race Conditions:**
   - *Limitation:* Simultaneous student requests arriving concurrently could cause an alumni mentor to exceed their designated mentee ceiling.
   - *Mitigation:* The agent enforces database-level row locking (`SELECT FOR UPDATE`) and optimistic concurrency versioning on mentor capacity entities.

3. **Feed Cold-Start for New Alumni Authors:**
   - *Limitation:* High-quality posts from newly registered alumni may initially be ranked low due to zero historical engagement metrics.
   - *Mitigation:* The ranking algorithm includes an initial grace-period recency boost to ensure new voices receive visibility on the main feed.

4. **External LLM Provider Rate Limiting & Latency Spikes:**
   - *Limitation:* AI resume enhancement APIs can encounter upstream cloud rate limits during career fair peak usage hours.
   - *Mitigation:* The agent implements Circuit Breaker patterns (Resilience4j) with graceful fallback error messages and asynchronous job queues.

---

## 5. Verification, Safety & Human Oversight

- **Strict Role-Based Authorization Enforcement:** All state-mutating endpoints enforce explicit Spring Security pre-authorization annotations.
- **Human-in-the-Loop Proctor Oversight:** Faculty proctors maintain administrative rights to review, flag, or terminate inappropriate mentorship sessions.
- **Deterministic Verification Gates:** Input DTOs are validated using strict Jakarta Bean Validation constraints before reaching business services.
- **Kill Switch & Immutable Audit Logging:** Individual endpoints or external AI integrations can be toggled via Spring Boot Actuator feature flags; all critical events are captured in structured audit logs.
