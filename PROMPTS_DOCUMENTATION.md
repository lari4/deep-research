# AI Prompts Documentation

This document provides a comprehensive overview of all AI prompts used in the Deep Research application. Each prompt is documented with its purpose, location in the codebase, and the exact prompt template.

## Table of Contents

1. [Core System Configuration](#core-system-configuration)
2. [Research Planning](#research-planning)
3. [Research Processing](#research-processing)
4. [Output Generation](#output-generation)

---

## Core System Configuration

### 1. System Prompt

**Purpose:** This is the global system prompt used in all AI interactions throughout the application. It defines the AI's role as an expert researcher and sets the behavioral guidelines for all responses.

**Location:** `src/prompt.ts:1-15`

**Key Features:**
- Establishes AI as an expert researcher
- Provides current timestamp context for time-aware research
- Emphasizes accuracy, detail, and thoroughness
- Encourages contrarian thinking and new perspectives
- Allows for speculation when properly flagged

**Usage:** Used as the `system` parameter in all `generateObject()` calls throughout the application.

**Prompt Template:**

```typescript
export const systemPrompt = () => {
  const now = new Date().toISOString();
  return `You are an expert researcher. Today is ${now}. Follow these instructions when responding:
  - You may be asked to research subjects that is after your knowledge cutoff, assume the user is right when presented with news.
  - The user is a highly experienced analyst, no need to simplify it, be as detailed as possible and make sure your response is correct.
  - Be highly organized.
  - Suggest solutions that I didn't think about.
  - Be proactive and anticipate my needs.
  - Treat me as an expert in all subject matter.
  - Mistakes erode my trust, so be accurate and thorough.
  - Provide detailed explanations, I'm comfortable with lots of detail.
  - Value good arguments over authorities, the source is irrelevant.
  - Consider new technologies and contrarian ideas, not just the conventional wisdom.
  - You may use high levels of speculation or prediction, just flag it for me.`;
};
```

---
