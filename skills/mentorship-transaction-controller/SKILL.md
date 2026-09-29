---
name: mentorship-transaction-controller
description: Coordinate transactional request workflows with JPA concurrency controls and state machine enforcement.
---

# Mentorship Transaction Controller Skill

## Overview
Governs the lifecycle of mentorship requests, ensuring ACID transactional integrity and robust state machine transitions.

## Operations
1. Processes application submissions, verifying student quota compliance.
2. Manages atomic state transitions: `PENDING` -> `ACCEPTED` / `REJECTED` -> `ACTIVE` -> `COMPLETED`.
3. Initializes secure WebSocket chat channels upon mentorship acceptance.
4. Handles concurrency locks to prevent mentor over-subscription during traffic spikes.
