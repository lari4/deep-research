# Agent Pipelines Documentation

This document provides a comprehensive overview of all agent workflows and pipelines in the Deep Research application. Each pipeline is documented with ASCII flow diagrams, data flow descriptions, and prompt orchestration details.

## Table of Contents

1. [Overview](#overview)
2. [Pipeline 1: Main Recursive Research Pipeline](#pipeline-1-main-recursive-research-pipeline)
3. [Pipeline 2: CLI Interactive Pipeline](#pipeline-2-cli-interactive-pipeline)
4. [Pipeline 3: API Research Pipeline](#pipeline-3-api-research-pipeline)
5. [Pipeline 4: API Report Generation Pipeline](#pipeline-4-api-report-generation-pipeline)

---

## Overview

The Deep Research application uses several coordinated pipelines that orchestrate AI prompts to perform comprehensive research. The core architecture is based on:

- **Recursive depth-first search** through research topics
- **Parallel breadth execution** for efficiency
- **Iterative refinement** using accumulated learnings
- **Structured output validation** with Zod schemas

### Key Concepts

- **Breadth**: Number of parallel search queries generated per iteration
- **Depth**: Number of recursive research iterations
- **Learnings**: Accumulated knowledge extracted from search results
- **Visited URLs**: Collection of all sources consulted

---

## Pipeline 1: Main Recursive Research Pipeline

**Function:** `deepResearch()`
**Location:** `src/deep-research.ts:176-294`
**Purpose:** Core recursive research engine that explores topics in depth and breadth

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     MAIN RECURSIVE RESEARCH PIPELINE                │
└─────────────────────────────────────────────────────────────────────┘

Input Parameters:
  ├─ query: string
  ├─ breadth: number (default: 4)
  ├─ depth: number (default: 2)
  ├─ learnings: string[] (accumulated, default: [])
  └─ visitedUrls: string[] (accumulated, default: [])

┌──────────────────────┐
│  Initial Query       │
│  + Learnings (if any)│
└──────────┬───────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────┐
│ PROMPT: Query Generation (generateSerpQueries)                       │
│ ├─ Input: query, numQueries=breadth, learnings                      │
│ └─ Output: Array of { query, researchGoal }                         │
└──────────┬───────────────────────────────────────────────────────────┘
           │
           ├─ Generated N queries (where N = breadth)
           │
           ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    PARALLEL EXECUTION LOOP                           │
│                    (For each query in parallel)                      │
└──────────────────────────────────────────────────────────────────────┘
           │
           ├─────────────────┬─────────────────┬─────────────────┐
           │                 │                 │                 │
           ▼                 ▼                 ▼                 ▼
     ┌─────────┐       ┌─────────┐       ┌─────────┐     ... (breadth N)
     │ Query 1 │       │ Query 2 │       │ Query 3 │
     └────┬────┘       └────┬────┘       └────┬────┘
          │                 │                 │
          ▼                 ▼                 ▼
   ┌──────────────────────────────────────────────────────┐
   │ Firecrawl Search                                     │
   │ ├─ Timeout: 15 seconds                              │
   │ ├─ Limit: 5 results per query                       │
   │ └─ Format: markdown                                 │
   └──────────────┬───────────────────────────────────────┘
                  │
                  ▼
   ┌──────────────────────────────────────────────────────────────────┐
   │ PROMPT: Learning Extraction (processSerpResult)                  │
   │ ├─ Input: query, search results, numLearnings=3,                │
   │ │          numFollowUpQuestions=ceil(breadth/2)                 │
   │ ├─ Pre-processing: Extract markdown, trim to 25K tokens each    │
   │ ├─ Timeout: 60 seconds                                          │
   │ └─ Output: { learnings[], followUpQuestions[] }                 │
   └──────────────┬───────────────────────────────────────────────────┘
                  │
                  ├─ Accumulate learnings
                  ├─ Collect visited URLs
                  │
                  ▼
          ┌───────────────┐
          │ Depth Check   │
          │ depth > 0 ?   │
          └───┬───────┬───┘
              │       │
          YES │       │ NO
              │       │
              ▼       ▼
    ┌─────────────────┐  ┌──────────────────────┐
    │ RECURSIVE CALL  │  │ Return Results       │
    │                 │  │ ├─ learnings[]       │
    │ deepResearch(   │  │ └─ visitedUrls[]     │
    │   nextQuery,    │  └──────────────────────┘
    │   breadth/2,    │
    │   depth-1,      │
    │   allLearnings, │
    │   allUrls       │
    │ )               │
    └────────┬────────┘
             │
             │ (Recursion continues until depth=0)
             │
             ▼
    ┌────────────────────────┐
    │ Aggregate All Results  │
    │ ├─ Deduplicate         │
    │ └─ Flatten arrays      │
    └────────┬───────────────┘
             │
             ▼
    ┌────────────────────────┐
    │ Final Output           │
    │ ├─ learnings[]         │
    │ └─ visitedUrls[]       │
    └────────────────────────┘
```

### Data Flow Details

**Iteration Example** (breadth=4, depth=2):

```
Depth 2 (Initial):
├─ Generate 4 queries
├─ Search in parallel (4 concurrent searches)
├─ Extract learnings from each
└─ Generate follow-up questions (breadth/2 = 2 per query)

Depth 1 (Recursive):
├─ Generate 2 queries (reduced breadth)
├─ Search in parallel (2 concurrent searches)
├─ Extract learnings from each
└─ Generate follow-up questions (breadth/2 = 1 per query)

Depth 0:
└─ Return all accumulated learnings and URLs
```

### Prompt Sequence

1. **System Prompt** → Set for all AI calls
2. **Query Generation Prompt** → Create breadth N search queries
3. **Learning Extraction Prompt** × N → Process each search result (parallel)
4. **Recursive Query Generation** → Use learnings + follow-ups (if depth > 0)
5. **Recursive Learning Extraction** → Continue until depth = 0

### Concurrency Control

- **Concurrency Limit:** Configurable via `FIRECRAWL_CONCURRENCY` env variable (default: 2)
- Uses `p-limit` to control parallel Firecrawl requests
- All queries at same depth level run in parallel (up to limit)

### Error Handling

- Timeout errors are logged but don't stop pipeline
- Failed queries return empty results: `{ learnings: [], visitedUrls: [] }`
- Continues with successful queries

### Key Configuration

```typescript
Input: {
  query: string,              // Research question
  breadth: number,            // Queries per iteration
  depth: number,              // Recursive iterations
  learnings?: string[],       // Accumulated knowledge
  visitedUrls?: string[],     // Accumulated sources
  onProgress?: callback       // Progress reporting
}

Output: {
  learnings: string[],        // Deduplicated learnings
  visitedUrls: string[]       // Deduplicated URLs
}
```

---
