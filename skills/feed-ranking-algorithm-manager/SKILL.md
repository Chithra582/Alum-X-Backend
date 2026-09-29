---
name: feed-ranking-algorithm-manager
description: Calculate dynamic blog engagement scores combining recency, upvotes, comment density, and author credibility.
---

# Feed Ranking Algorithm Manager Skill

## Overview
Computes multi-factor feed ranking scores to curate relevant, high-quality alumni blogs for the student mobile client.

## Operations
1. Evaluates interaction velocity: upvotes, comment frequency, and read counts.
2. Applies gravity-based time decay functions to prevent stale content stagnation.
3. Boosts verified alumni contributors and trending career topics.
4. Manages Redis sorted-set caches for sub-10ms feed retrieval.
