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

## Pipeline 2: CLI Interactive Pipeline

**Function:** `run()`
**Location:** `src/run.ts:32-120`
**Purpose:** Interactive command-line interface for user-driven research with optional feedback loop

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CLI INTERACTIVE PIPELINE                         │
└─────────────────────────────────────────────────────────────────────┘

┌────────────────────┐
│ Start CLI          │
│ Display model info │
└─────────┬──────────┘
          │
          ▼
┌──────────────────────────────────────────────────────────────────────┐
│ USER INPUT: Collect Parameters                                      │
│ ├─ "What would you like to research?"                               │
│ ├─ Breadth (default: 4, recommended: 2-10)                          │
│ ├─ Depth (default: 2, recommended: 1-5)                             │
│ └─ Output type: "report" or "answer" (default: report)              │
└─────────┬────────────────────────────────────────────────────────────┘
          │
          ├────────────── Output type decision ──────────────┐
          │                                                   │
      [REPORT]                                           [ANSWER]
          │                                                   │
          ▼                                                   │
┌───────────────────────────────────────────────────────┐    │
│ PROMPT: Feedback Generation (generateFeedback)        │    │
│ ├─ Input: initialQuery, numQuestions=3               │    │
│ └─ Output: followUpQuestions[]                       │    │
└─────────┬─────────────────────────────────────────────┘    │
          │                                                   │
          ▼                                                   │
┌───────────────────────────────────────────────────────┐    │
│ USER INPUT: Answer Feedback Questions                │    │
│ For each question:                                    │    │
│   ├─ Display question                                │    │
│   └─ Collect answer                                  │    │
└─────────┬─────────────────────────────────────────────┘    │
          │                                                   │
          ▼                                                   │
┌───────────────────────────────────────────────────────┐    │
│ Combine Query with Feedback                          │    │
│                                                       │    │
│ combinedQuery = `                                     │    │
│   Initial Query: ${initialQuery}                     │    │
│   Follow-up Questions and Answers:                   │    │
│   Q: ${question1}                                     │    │
│   A: ${answer1}                                       │    │
│   ...                                                 │    │
│ `                                                     │    │
└─────────┬─────────────────────────────────────────────┘    │
          │                                                   │
          └───────────────────┬───────────────────────────────┘
                              │
                              ▼
                    ┌──────────────────────┐
                    │ Execute Main Pipeline│
                    │ deepResearch()       │
                    └──────────┬───────────┘
                              │
                              ▼
                ┌──────────────────────────────────┐
                │ Main Recursive Research Pipeline │
                │ (See Pipeline 1)                 │
                │ ├─ Input: combinedQuery          │
                │ ├─ breadth, depth                │
                │ └─ Returns: learnings, URLs      │
                └──────────┬───────────────────────┘
                          │
                          ▼
                ┌──────────────────────────────────┐
                │ Display Intermediate Results     │
                │ ├─ All learnings                 │
                │ └─ All visited URLs (count)      │
                └──────────┬───────────────────────┘
                          │
                          ├─────── Output type ──────┐
                          │                          │
                      [REPORT]                   [ANSWER]
                          │                          │
                          ▼                          ▼
        ┌──────────────────────────────┐  ┌─────────────────────────────┐
        │ PROMPT: Report Generation    │  │ PROMPT: Answer Generation   │
        │ writeFinalReport()           │  │ writeFinalAnswer()          │
        │ ├─ Input: combinedQuery,     │  │ ├─ Input: combinedQuery,    │
        │ │         learnings,          │  │ │         learnings          │
        │ │         visitedUrls         │  │ └─ Output: exactAnswer      │
        │ └─ Output: reportMarkdown    │  └──────────┬──────────────────┘
        │            + sources          │             │
        └──────────┬───────────────────┘             │
                   │                                  │
                   ▼                                  ▼
        ┌──────────────────────┐        ┌─────────────────────────┐
        │ Save to report.md    │        │ Save to answer.md       │
        │ Display to console   │        │ Display to console      │
        └──────────────────────┘        └─────────────────────────┘
```

### Prompt Sequence (Report Mode)

1. **System Prompt** → Applied to all AI calls
2. **Feedback Generation Prompt** → Generate clarifying questions
3. **[Main Pipeline]** → Full recursive research with combined query
   - Query Generation Prompt (multiple times)
   - Learning Extraction Prompt (multiple times, parallel)
4. **Report Generation Prompt** → Synthesize final report

### Prompt Sequence (Answer Mode)

1. **System Prompt** → Applied to all AI calls
2. **[Main Pipeline]** → Full recursive research with original query
   - Query Generation Prompt (multiple times)
   - Learning Extraction Prompt (multiple times, parallel)
3. **Answer Generation Prompt** → Generate concise answer

### Key Differences: Report vs Answer Mode

| Aspect | Report Mode | Answer Mode |
|--------|-------------|-------------|
| Feedback Loop | ✅ Yes - asks follow-up questions | ❌ No feedback |
| Query Enhancement | Combined with Q&A pairs | Original query only |
| Output Prompt | `writeFinalReport()` | `writeFinalAnswer()` |
| Output Length | 3+ pages, comprehensive | Few words to one sentence |
| Sources | Included in output | Not included |
| File Saved | `report.md` | `answer.md` |

### User Interaction Points

```
1. Initial query input
2. Breadth parameter (numeric)
3. Depth parameter (numeric)
4. Output type selection (report/answer)
5. [If report] Answer N feedback questions
6. [Wait for research completion]
7. View results in console + saved file
```

### Configuration Defaults

```typescript
{
  breadth: 4,           // Default if user presses enter
  depth: 2,             // Default if user presses enter
  outputType: 'report', // Default if user input !== 'answer'
  numQuestions: 3       // Fixed for feedback generation
}
```

---

## Pipeline 3: API Research Pipeline

**Endpoint:** `POST /api/research`
**Location:** `src/api.ts:19-59`
**Purpose:** HTTP API endpoint for programmatic research with concise answers

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                      API RESEARCH PIPELINE                          │
│                    POST /api/research                               │
└─────────────────────────────────────────────────────────────────────┘

HTTP Request:
POST http://localhost:3051/api/research
Content-Type: application/json

{
  "query": "string",      // Required
  "breadth": number,      // Optional, default: 3
  "depth": number         // Optional, default: 3
}

┌────────────────────┐
│ Receive Request    │
│ Validate Input     │
└─────────┬──────────┘
          │
          ├─── Validation ────┐
          │                   │
       [VALID]            [INVALID]
          │                   │
          │                   ▼
          │         ┌──────────────────┐
          │         │ Return 400 Error │
          │         │ "Query required" │
          │         └──────────────────┘
          │
          ▼
┌──────────────────────────────────────┐
│ Execute Main Pipeline                │
│ deepResearch()                       │
│ ├─ Input: query, breadth, depth     │
│ └─ Returns: learnings[], URLs[]     │
└──────────┬───────────────────────────┘
          │
          ├─── See Pipeline 1 for details ───┐
          │                                   │
          │ [Recursive research process with │
          │  query generation, search, and   │
          │  learning extraction]            │
          │                                   │
          ▼◄──────────────────────────────────┘
┌──────────────────────────────────────┐
│ Log Intermediate Results             │
│ ├─ All learnings (console)           │
│ └─ Visited URLs count (console)      │
└──────────┬───────────────────────────┘
          │
          ▼
┌───────────────────────────────────────────────────┐
│ PROMPT: Answer Generation (writeFinalAnswer)     │
│ ├─ Input: query, learnings                       │
│ └─ Output: exactAnswer (concise)                 │
└──────────┬────────────────────────────────────────┘
          │
          ▼
┌────────────────────────────────────┐
│ Build JSON Response                │
│ {                                  │
│   "success": true,                 │
│   "answer": string,                │
│   "learnings": string[],           │
│   "visitedUrls": string[]          │
│ }                                  │
└──────────┬─────────────────────────┘
          │
          ▼
┌────────────────────┐
│ Return HTTP 200    │
│ + JSON Response    │
└────────────────────┘

Error Handling:
┌────────────────────────────┐
│ Catch Any Error            │
│ ├─ Log to console          │
│ └─ Return HTTP 500         │
│    {                       │
│      "error": "...",       │
│      "message": "..."      │
│    }                       │
└────────────────────────────┘
```

### Prompt Sequence

1. **System Prompt** → Applied to all AI calls
2. **[Main Pipeline]** → Full recursive research
   - Query Generation Prompt (depth × breadth calls)
   - Learning Extraction Prompt (parallel, multiple)
3. **Answer Generation Prompt** → Create concise answer from learnings

### Request/Response Schema

**Request:**
```typescript
{
  query: string,          // Required - research question
  breadth?: number,       // Optional - default: 3
  depth?: number          // Optional - default: 3
}
```

**Success Response (200):**
```typescript
{
  success: true,
  answer: string,         // Concise answer to the query
  learnings: string[],    // All extracted learnings
  visitedUrls: string[]   // All sources consulted
}
```

**Error Response (400):**
```typescript
{
  error: "Query is required"
}
```

**Error Response (500):**
```typescript
{
  error: "An error occurred during research",
  message: string         // Detailed error message
}
```

### Key Characteristics

- **No feedback loop** - Uses query as-is without clarification
- **Always generates answers** - Never generates reports
- **Stateless** - Each request is independent
- **Async processing** - Client waits for entire research pipeline
- **Full transparency** - Returns learnings and sources with answer
- **Default parameters** - breadth=3, depth=3 (different from CLI defaults)

### Server Configuration

```typescript
Port: process.env.PORT || 3051
CORS: Enabled for all origins
Body Parser: JSON
```

---

## Pipeline 4: API Report Generation Pipeline

**Endpoint:** `POST /api/generate-report`
**Location:** `src/api.ts:62-93`
**Purpose:** HTTP API endpoint for generating comprehensive research reports

### Pipeline Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                  API REPORT GENERATION PIPELINE                     │
│                  POST /api/generate-report                          │
└─────────────────────────────────────────────────────────────────────┘

HTTP Request:
POST http://localhost:3051/api/generate-report
Content-Type: application/json

{
  "query": "string",      // Required
  "breadth": number,      // Optional, default: 3
  "depth": number         // Optional, default: 3
}

┌────────────────────┐
│ Receive Request    │
│ Validate Input     │
└─────────┬──────────┘
          │
          ├─── Validation ────┐
          │                   │
       [VALID]            [INVALID]
          │                   │
          │                   ▼
          │         ┌──────────────────┐
          │         │ Return 400 Error │
          │         │ "Query required" │
          │         └──────────────────┘
          │
          ▼
┌──────────────────────────────────────┐
│ Execute Main Pipeline                │
│ deepResearch()                       │
│ ├─ Input: query, breadth, depth     │
│ └─ Returns: learnings[], URLs[]     │
└──────────┬───────────────────────────┘
          │
          ├─── See Pipeline 1 for details ───┐
          │                                   │
          │ [Recursive research process with │
          │  query generation, search, and   │
          │  learning extraction]            │
          │                                   │
          ▼◄──────────────────────────────────┘
┌──────────────────────────────────────┐
│ Log Intermediate Results             │
│ ├─ All learnings (console)           │
│ └─ Visited URLs count (console)      │
└──────────┬───────────────────────────┘
          │
          ▼
┌──────────────────────────────────────────────────────┐
│ PROMPT: Report Generation (writeFinalReport)        │
│ ├─ Input: query, learnings, visitedUrls            │
│ └─ Output: reportMarkdown (3+ pages) + sources     │
└──────────┬───────────────────────────────────────────┘
          │
          ▼
┌────────────────────┐
│ Return Report      │
│ (plain text/md)    │
└────────────────────┘

Error Handling:
┌────────────────────────────┐
│ Catch Any Error            │
│ ├─ Log to console          │
│ └─ Return HTTP 500         │
│    {                       │
│      "error": "...",       │
│      "message": "..."      │
│    }                       │
└────────────────────────────┘
```

### Prompt Sequence

1. **System Prompt** → Applied to all AI calls
2. **[Main Pipeline]** → Full recursive research
   - Query Generation Prompt (depth × breadth calls)
   - Learning Extraction Prompt (parallel, multiple)
3. **Report Generation Prompt** → Synthesize comprehensive report

### Request/Response Schema

**Request:**
```typescript
{
  query: string,          // Required - research question
  breadth?: number,       // Optional - default: 3
  depth?: number          // Optional - default: 3
}
```

**Success Response (200):**
```typescript
// Returns markdown report as plain text
// Format:
// [Comprehensive report content...]
//
// ## Sources
// - url1
// - url2
// - ...
```

**Error Response (400):**
```typescript
{
  error: "Query is required"
}
```

**Error Response (500):**
```typescript
{
  error: "An error occurred during research",
  message: string         // Detailed error message
}
```

### Key Characteristics

- **No feedback loop** - Uses query as-is
- **Always generates reports** - Never generates short answers
- **Returns markdown** - Plain text response (not JSON)
- **Includes sources** - Automatically appended to report
- **Stateless** - Each request is independent
- **Same defaults as /api/research** - breadth=3, depth=3

### Comparison: /api/research vs /api/generate-report

| Aspect | /api/research | /api/generate-report |
|--------|---------------|----------------------|
| Output Format | JSON with answer | Plain text markdown |
| Output Length | Concise (few words) | Comprehensive (3+ pages) |
| Output Prompt | `writeFinalAnswer()` | `writeFinalReport()` |
| Response Includes | answer, learnings, URLs | Markdown report + sources |
| Sources | Separate array in JSON | Appended to markdown |
| Content-Type | application/json | text/plain (implied) |

---

## Summary

### Pipeline Comparison Matrix

| Feature | Main Pipeline | CLI Pipeline | API Research | API Report |
|---------|---------------|--------------|--------------|------------|
| **Entry Point** | `deepResearch()` | `run()` | `POST /api/research` | `POST /api/generate-report` |
| **Interface** | Programmatic | Interactive CLI | HTTP API | HTTP API |
| **Feedback Loop** | No | Yes (report mode) | No | No |
| **Output Type** | Learnings array | Report or Answer | Answer | Report |
| **User Interaction** | None | High | None | None |
| **Default Breadth** | No default | 4 | 3 | 3 |
| **Default Depth** | No default | 2 | 3 | 3 |
| **Saves to File** | No | Yes | No | No |
| **Response Format** | JS Object | File + Console | JSON | Markdown |

### Prompt Orchestration Across Pipelines

#### Complete Prompt Call Sequence

**CLI Pipeline (Report Mode) - Most Comprehensive:**
```
1. System Prompt (initialization)
   ↓
2. Feedback Generation Prompt
   ↓
3. [User provides answers]
   ↓
4. Main Recursive Pipeline:
   ├─ Query Generation Prompt (breadth=4, initial)
   │  ↓
   ├─ [Firecrawl Search × 4 parallel]
   │  ↓
   ├─ Learning Extraction Prompt × 4 (parallel)
   │  ↓
   ├─ Query Generation Prompt (breadth=2, depth=1)
   │  ↓
   ├─ [Firecrawl Search × 2 parallel]
   │  ↓
   ├─ Learning Extraction Prompt × 2 (parallel)
   │  ↓
   └─ Returns accumulated learnings
      ↓
5. Report Generation Prompt
   ↓
6. Save to report.md
```

**API Research Pipeline - Direct Answer:**
```
1. System Prompt (initialization)
   ↓
2. Main Recursive Pipeline:
   ├─ Query Generation Prompt (breadth=3, initial)
   │  ↓
   ├─ [Firecrawl Search × 3 parallel]
   │  ↓
   ├─ Learning Extraction Prompt × 3 (parallel)
   │  ↓
   ├─ Query Generation Prompt (breadth=1-2, recursive)
   │  ↓
   ├─ [Continues for depth iterations]
   │  ↓
   └─ Returns accumulated learnings
      ↓
3. Answer Generation Prompt
   ↓
4. Return JSON response
```

### Data Flow Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    UNIFIED DATA FLOW                            │
└─────────────────────────────────────────────────────────────────┘

User Query
    │
    ▼
┌─────────────────────────┐
│ Optional: Feedback Loop │ ← CLI Report Mode Only
│ - Generate questions    │
│ - Collect answers       │
│ - Enhance query         │
└────────┬────────────────┘
         │
         ▼
┌──────────────────────────────────────────────────────────────┐
│              MAIN RECURSIVE RESEARCH ENGINE                  │
│                                                              │
│  For each depth level (depth to 0):                         │
│    For each breadth iteration (breadth queries):            │
│      ├─ Generate search queries (AI)                        │
│      ├─ Execute searches (Firecrawl)                        │
│      ├─ Extract learnings (AI, parallel)                    │
│      └─ Accumulate: learnings[], visitedUrls[]             │
│                                                              │
│  Recursive: breadth reduces by half each depth level        │
└────────┬─────────────────────────────────────────────────────┘
         │
         │ Output: { learnings[], visitedUrls[] }
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                   OUTPUT GENERATION                         │
│                                                             │
│  Route based on mode:                                       │
│    ├─ Report Mode → Report Generation Prompt               │
│    │   └─ Returns: Markdown report (3+ pages) + sources    │
│    │                                                        │
│    └─ Answer Mode → Answer Generation Prompt               │
│        └─ Returns: Concise answer (few words)              │
└────────┬────────────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────────────────────┐
│                  DELIVERY MECHANISM                         │
│                                                             │
│  ├─ CLI: Save to file + display                            │
│  ├─ API Research: Return JSON                              │
│  └─ API Report: Return markdown text                       │
└─────────────────────────────────────────────────────────────┘
```

### Concurrency and Performance

**Parallel Execution:**
- Search queries at same depth level execute in parallel
- Learning extraction for each search result runs in parallel
- Concurrency limit: `FIRECRAWL_CONCURRENCY` (default: 2)

**Timeouts:**
- Firecrawl search: 15 seconds per query
- Learning extraction: 60 seconds per prompt
- Failed operations return empty results without stopping pipeline

**Token Management:**
- All prompts wrapped in `trimPrompt()` for context management
- Search results pre-trimmed to 25,000 tokens each
- Global context limit: 128,000 tokens (configurable)

### Error Resilience

**Strategy:** Graceful degradation
- Individual search failures don't stop the pipeline
- Timeout errors logged but pipeline continues
- Empty results returned for failed operations
- Final output uses all successful results

**Error Responses:**
- CLI: Displays error and exits
- API: Returns 500 with error message
- Main pipeline: Returns partial results

### Configuration Summary

**Environment Variables:**
```bash
# Model Configuration
OPENAI_KEY=sk-...                    # OpenAI API key
OPENAI_ENDPOINT=https://...          # Custom endpoint (optional)
FIREWORKS_KEY=...                    # Fireworks AI key (for DeepSeek R1)
CUSTOM_MODEL=model-name              # Custom model identifier

# Search Configuration
FIRECRAWL_KEY=...                    # Firecrawl API key
FIRECRAWL_BASE_URL=https://...       # Custom Firecrawl endpoint
FIRECRAWL_CONCURRENCY=2              # Parallel search limit

# Context Management
CONTEXT_SIZE=128000                  # Max tokens per prompt

# Server Configuration
PORT=3051                            # API server port
```

**Recommended Parameters by Use Case:**

| Use Case | Breadth | Depth | Pipeline | Output |
|----------|---------|-------|----------|--------|
| Quick fact check | 2 | 1 | API Research | Answer |
| Comprehensive research | 8-10 | 3-4 | CLI | Report |
| Balanced research | 4 | 2 | CLI/API | Report/Answer |
| Deep dive on topic | 6 | 5 | CLI | Report |
| Multiple angles | 10 | 1 | API Report | Report |

**Cost Estimation (Queries Generated):**
- Formula: `Total Queries = breadth + (breadth/2) + (breadth/4) + ... [depth times]`
- breadth=4, depth=2: ~6 queries
- breadth=3, depth=3: ~7 queries
- breadth=8, depth=3: ~14 queries
- breadth=10, depth=4: ~19 queries

---

## Appendix: Integration Guide

### Using the Main Pipeline Programmatically

```typescript
import { deepResearch, writeFinalReport, writeFinalAnswer } from './deep-research';

// Execute research
const { learnings, visitedUrls } = await deepResearch({
  query: 'What are the latest developments in quantum computing?',
  breadth: 4,
  depth: 2,
  onProgress: (progress) => {
    console.log(`Depth: ${progress.currentDepth}, Query: ${progress.currentQuery}`);
  }
});

// Generate report
const report = await writeFinalReport({
  prompt: 'What are the latest developments in quantum computing?',
  learnings,
  visitedUrls
});

// Or generate concise answer
const answer = await writeFinalAnswer({
  prompt: 'What are the latest developments in quantum computing?',
  learnings
});
```

### API Integration Examples

**Fetch-based (JavaScript):**
```javascript
// Research with answer
const response = await fetch('http://localhost:3051/api/research', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    query: 'What is the capital of France?',
    breadth: 3,
    depth: 2
  })
});

const { answer, learnings, visitedUrls } = await response.json();

// Generate report
const reportResponse = await fetch('http://localhost:3051/api/generate-report', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    query: 'History of artificial intelligence',
    breadth: 5,
    depth: 3
  })
});

const markdownReport = await reportResponse.text();
```

**cURL:**
```bash
# Research endpoint
curl -X POST http://localhost:3051/api/research \
  -H "Content-Type: application/json" \
  -d '{"query": "What is machine learning?", "breadth": 3, "depth": 2}'

# Report endpoint
curl -X POST http://localhost:3051/api/generate-report \
  -H "Content-Type: application/json" \
  -d '{"query": "Climate change effects", "breadth": 4, "depth": 3}'
```

---

*Document generated on 2025-11-15*
*Total Pipelines Documented: 4*
*Total Prompts Used: 6*
*Architecture: Recursive depth-first with parallel breadth execution*
