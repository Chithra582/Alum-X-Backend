---
name: resume-synthesis-gateway
description: Bridge student profile metadata with LLM generation pipelines for ATS-compliant resume schemas.
---

# Resume Synthesis Gateway Skill

## Overview
Coordinates backend interactions with AI models to generate structured, ATS-optimized student resumes.

## Operations
1. Aggregates student coursework, projects, and verified skills into standardized JSON payloads.
2. Ingests user-supplied AI credentials securely without persisting keys.
3. Applies rate limiting and circuit breakers to handle external AI API latency.
4. Formats generated resume bullets adhering to industry-standard action-verb patterns.
