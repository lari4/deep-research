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

## Research Planning

### 2. SERP Query Generation Prompt

**Purpose:** Generates optimized search engine queries based on the user's research question. This prompt creates multiple unique search queries designed to explore different aspects of the research topic. It can optionally incorporate previous learnings to generate more targeted queries for deeper research iterations.

**Location:** `src/deep-research.ts:40-79` (function `generateSerpQueries`)

**Key Features:**
- Generates multiple unique search queries (default: 3)
- Creates research goals for each query
- Provides guidance for additional research directions
- Supports iterative refinement based on previous learnings
- Ensures query diversity to avoid redundant searches

**Input Parameters:**
- `query`: User's research question
- `numQueries`: Maximum number of queries to generate (default: 3)
- `learnings`: Optional array of previous research findings for iterative deepening

**Output Schema:**
```typescript
{
  queries: Array<{
    query: string,              // The SERP query
    researchGoal: string        // Research goal and additional directions
  }>
}
```

**Prompt Template:**

```typescript
`Given the following prompt from the user, generate a list of SERP queries to research the topic. Return a maximum of ${numQueries} queries, but feel free to return less if the original prompt is clear. Make sure each query is unique and not similar to each other: <prompt>${query}</prompt>

${learnings ? `Here are some learnings from previous research, use them to generate more specific queries: ${learnings.join('\n')}` : ''}`
```

**Schema Instructions:**
- `researchGoal`: "First talk about the goal of the research that this query is meant to accomplish, then go deeper into how to advance the research once the results are found, mention additional research directions. Be as specific as possible, especially for additional research directions."

---

### 3. Feedback Generation Prompt

**Purpose:** Generates clarifying follow-up questions when the user's initial query is unclear or could benefit from more specific direction. This helps narrow down the research scope and understand user intent before beginning the full research process.

**Location:** `src/feedback.ts:7-28` (function `generateFeedback`)

**Key Features:**
- Asks clarifying questions to refine research direction
- Adapts number of questions based on query clarity
- Helps prevent wasted research on unclear topics
- Improves research relevance

**Input Parameters:**
- `query`: User's initial research question
- `numQuestions`: Maximum number of clarifying questions (default: 3)

**Output Schema:**
```typescript
{
  questions: Array<string>  // Follow-up questions to clarify direction
}
```

**Prompt Template:**

```typescript
`Given the following query from the user, ask some follow up questions to clarify the research direction. Return a maximum of ${numQuestions} questions, but feel free to return less if the original query is clear: <query>${query}</query>`
```

---

## Research Processing

### 4. Learning Extraction Prompt

**Purpose:** Analyzes search results and extracts key learnings and insights. This is the core processing prompt that transforms raw search content into structured, information-dense learnings. It also generates follow-up questions to guide deeper research iterations.

**Location:** `src/deep-research.ts:81-118` (function `processSerpResult`)

**Key Features:**
- Extracts concise, information-dense learnings from search results
- Identifies key entities (people, places, companies, products, etc.)
- Captures specific metrics, numbers, and dates
- Generates follow-up questions for deeper research
- Ensures uniqueness and avoids redundancy
- Processes multiple search results simultaneously
- Includes 60-second timeout for reliability

**Input Parameters:**
- `query`: The original search query
- `result`: Search results from Firecrawl (markdown format)
- `numLearnings`: Maximum number of learnings to extract (default: 3)
- `numFollowUpQuestions`: Maximum number of follow-up questions (default: 3)

**Pre-processing:**
- Extracts markdown content from each search result
- Trims each content piece to 25,000 tokens using `trimPrompt()`
- Filters out null/empty results

**Output Schema:**
```typescript
{
  learnings: Array<string>,           // List of concise learnings
  followUpQuestions: Array<string>    // Follow-up research questions
}
```

**Prompt Template:**

```typescript
trimPrompt(
  `Given the following contents from a SERP search for the query <query>${query}</query>, generate a list of learnings from the contents. Return a maximum of ${numLearnings} learnings, but feel free to return less if the contents are clear. Make sure each learning is unique and not similar to each other. The learnings should be concise and to the point, as detailed and information dense as possible. Make sure to include any entities like people, places, companies, products, things, etc in the learnings, as well as any exact metrics, numbers, or dates. The learnings will be used to research the topic further.

<contents>${contents.map(content => `<content>\n${content}\n</content>`).join('\n')}</contents>`
)
```

**Schema Instructions:**
- `learnings`: "List of learnings, max of ${numLearnings}"
- `followUpQuestions`: "List of follow-up questions to research the topic further, max of ${numFollowUpQuestions}"

**Context Management:**
- The entire prompt is wrapped in `trimPrompt()` to ensure it fits within the model's context window (default: 128,000 tokens)
- Each individual content piece is pre-trimmed to 25,000 tokens

---

## Output Generation

### 5. Final Report Generation Prompt

**Purpose:** Synthesizes all accumulated learnings into a comprehensive, detailed markdown report. This prompt creates the final research output in long-form format, typically 3+ pages, incorporating all findings from the research process.

**Location:** `src/deep-research.ts:120-147` (function `writeFinalReport`)

**Key Features:**
- Generates comprehensive, multi-page reports
- Includes ALL learnings from the research process
- Outputs in markdown format for readability
- Automatically appends sources/citations section
- Designed for maximum detail and thoroughness

**Input Parameters:**
- `prompt`: Original user research question
- `learnings`: Array of all learnings accumulated during research
- `visitedUrls`: Array of all URLs visited during research

**Output Schema:**
```typescript
{
  reportMarkdown: string  // Final report in Markdown format
}
```

**Post-processing:**
- Automatically appends a "## Sources" section with all visited URLs

**Prompt Template:**

```typescript
trimPrompt(
  `Given the following prompt from the user, write a final report on the topic using the learnings from research. Make it as as detailed as possible, aim for 3 or more pages, include ALL the learnings from research:

<prompt>${prompt}</prompt>

Here are all the learnings from previous research:

<learnings>
${learnings.map(learning => `<learning>\n${learning}\n</learning>`).join('\n')}
</learnings>`
)
```

**Context Management:**
- The entire prompt is wrapped in `trimPrompt()` to fit within context limits
- All learnings are included in XML-style tags for clarity

---

### 6. Final Answer Generation Prompt

**Purpose:** Generates a concise, direct answer to the user's question. Unlike the report format, this produces short, precise answers following the exact format specified in the user's prompt (e.g., LaTeX, multiple choice, etc.).

**Location:** `src/deep-research.ts:149-174` (function `writeFinalAnswer`)

**Key Features:**
- Produces concise, exact answers
- Follows format specified in the original prompt
- Typically just a few words or one sentence
- Avoids unnecessary elaboration ("no yap or babble")
- Supports various formats: LaTeX, multiple choice, plain text, etc.
- Uses learnings as supporting context

**Input Parameters:**
- `prompt`: Original user question (may include format specifications)
- `learnings`: Array of all learnings accumulated during research

**Output Schema:**
```typescript
{
  exactAnswer: string  // Short, concise final answer
}
```

**Prompt Template:**

```typescript
trimPrompt(
  `Given the following prompt from the user, write a final answer on the topic using the learnings from research. Follow the format specified in the prompt. Do not yap or babble or include any other text than the answer besides the format specified in the prompt. Keep the answer as concise as possible - usually it should be just a few words or maximum a sentence. Try to follow the format specified in the prompt (for example, if the prompt is using Latex, the answer should be in Latex. If the prompt gives multiple answer choices, the answer should be one of the choices).

<prompt>${prompt}</prompt>

Here are all the learnings from research on the topic that you can use to help answer the prompt:

<learnings>
${learnings.map(learning => `<learning>\n${learning}\n</learning>`).join('\n')}
</learnings>`
)
```

**Schema Instructions:**
- `exactAnswer`: "The final answer, make it short and concise, just the answer, no other text"

**Context Management:**
- The entire prompt is wrapped in `trimPrompt()` to fit within context limits

---

## Summary

### Prompt Flow Overview

The Deep Research application uses 6 specialized prompts that work together in a coordinated research pipeline:

1. **System Prompt** - Sets the AI's role and behavior for all interactions
2. **Feedback Generation** - (Optional) Clarifies ambiguous queries before research begins
3. **Query Generation** - Creates diverse search queries from user's question
4. **Learning Extraction** - Processes search results into structured learnings
5. **Report Generation** - Synthesizes learnings into comprehensive reports
6. **Answer Generation** - Produces concise, format-specific answers

### Technical Features

**Structured Output Validation:**
- All prompts use Zod schemas to guarantee response structure
- Type-safe parsing with `generateObject()` from the AI SDK

**Context Management:**
- `trimPrompt()` function ensures prompts fit within token limits (128K default)
- Recursive text splitting using `RecursiveCharacterTextSplitter`
- Individual content pieces trimmed to 25K tokens before aggregation
- Smart chunking with configurable overlap

**Model Support:**
- Primary: OpenAI o3-mini with medium reasoning effort
- Alternative: DeepSeek R1 via Fireworks (with reasoning extraction)
- Custom: Any OpenAI-compatible API endpoint
- All models support structured outputs

**Prompt Engineering Patterns:**
- XML-style tags (`<prompt>`, `<learning>`, `<content>`) for clarity
- Explicit instructions on format, length, and uniqueness
- Dynamic parameter insertion (numQueries, numLearnings, etc.)
- Timestamp injection for time-aware research
- Iterative refinement with accumulated learnings

### Configuration

Environment variables affecting prompts:
- `CONTEXT_SIZE`: Maximum token limit for prompts (default: 128,000)
- `OPENAI_KEY`: API key for OpenAI models
- `FIREWORKS_KEY`: API key for DeepSeek R1
- `CUSTOM_MODEL`: Custom model identifier
- `OPENAI_ENDPOINT`: Custom API endpoint

---

## Appendix: Prompt Utilities

### trimPrompt Function

**Location:** `src/ai/providers.ts:65-98`

**Purpose:** Intelligently trims prompts to fit within model context windows while preserving content structure.

**Algorithm:**
1. Encode prompt using tiktoken (o200k_base encoding)
2. If within limit, return as-is
3. Calculate overflow and estimate character-based chunk size
4. Use RecursiveCharacterTextSplitter with calculated chunk size
5. Take first chunk
6. Recursively trim if still over limit (handles edge cases)
7. Hard cut as fallback if splitter produces same length

**Parameters:**
- `prompt`: String to trim
- `contextSize`: Maximum tokens (default: 128,000)

**Minimum chunk size:** 140 characters

```typescript
export function trimPrompt(
  prompt: string,
  contextSize = Number(process.env.CONTEXT_SIZE) || 128_000,
) {
  if (!prompt) return '';

  const length = encoder.encode(prompt).length;
  if (length <= contextSize) return prompt;

  const overflowTokens = length - contextSize;
  const chunkSize = prompt.length - overflowTokens * 3;
  if (chunkSize < MinChunkSize) return prompt.slice(0, MinChunkSize);

  const splitter = new RecursiveCharacterTextSplitter({
    chunkSize,
    chunkOverlap: 0,
  });
  const trimmedPrompt = splitter.splitText(prompt)[0] ?? '';

  if (trimmedPrompt.length === prompt.length) {
    return trimPrompt(prompt.slice(0, chunkSize), contextSize);
  }

  return trimPrompt(trimmedPrompt, contextSize);
}
```

---

*Document generated on 2025-11-15*
*Total Prompts Documented: 6*
*Total Functions: 7 (including trimPrompt utility)*
