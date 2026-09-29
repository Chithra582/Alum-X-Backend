---
name: rag-alumni-discovery-engine
description: Orchestrate vector database indexing and semantic cosine retrieval for student-to-alumni matching.
---

# RAG Alumni Discovery Engine Skill

## Overview
Manages the semantic search pipeline, transforming user profiles into dense vectors and querying Vector DBs for mentor matching.

## Operations
1. Generates text embeddings for alumni profiles incorporating skills, industry experience, and company tags.
2. Performs cosine similarity queries against the Vector DB with metadata filtering.
3. Implements hybrid search combining semantic vectors with exact relational attribute matches.
4. Caches top-ranked recommendation lists in Redis for rapid client delivery.
