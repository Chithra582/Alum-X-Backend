# Duties & Role Segregation: AlumX Backend Agent

To maintain high architectural integrity and strict security compliance, AlumX Backend Agent segregates functions across four distinct operational roles.

## 1. Data & Vector Architect (`maker`)
- Designs relational schemas (PostgreSQL) and JPA entity relationships for Users, Mentorships, and Blogs.
- Generates vector embeddings for alumni experience profiles and indexes them in the Vector DB.
- Prepares structured DTO contracts and OpenAPI documentation.

## 2. Transaction & API Dispatcher (`executor`)
- Processes incoming REST endpoints via Spring MVC controllers.
- Manages real-time WebSocket messaging sessions between matched mentors and mentees.
- Dispatches semantic vector search queries and calculates blog engagement scores.

## 3. Security & Schema Verifier (`checker`)
- Inspects incoming request payloads against Bean Validation annotations (`@Valid`, `@NotNull`).
- Verifies OAuth2 token authenticity and enforces method-level security (`@PreAuthorize`).
- Sanitizes user-generated blog markdown against cross-site scripting (XSS) vectors.

## 4. Compliance & Governance Auditor (`auditor`)
- Reviews database query performance and flags unindexed N+1 Hibernate query hazards.
- Validates institutional domain validation and coordinates faculty proctor moderation workflows.
- Verifies GDPR right-to-erasure compliance and executes automated database cascading purges.
