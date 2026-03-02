# Your Agent Broke in Production. The Prompt Wasn't the Problem.

**Why the best AI engineering teams stopped tweaking prompts — and started building context systems.**

---

Last month, an engineering team I advise shipped a multi-agent research pipeline. The demo was flawless. In production, the agent hallucinated a pricing tier that didn't exist, forgot a decision made two turns ago, and called the wrong tool with fabricated parameters — all within a single session.

Their fix? "Improve the prompt."

It happened again. And again.

Here's the pattern I keep seeing across teams: **they're solving an architecture problem with a linguistics tool.** Prompt engineering got them the demo. Context engineering is what gets them to production.

---

## The Distinction That Actually Matters

**Prompt engineering** is writing the right instruction — zero-shot, few-shot, chain-of-thought, role assignment. It's static. You write it once, it runs. It works beautifully for bounded, single-turn tasks: classify this ticket, summarize this doc, generate SQL from this schema.

**Context engineering** is designing dynamic systems that determine *what* enters the context window, *when*, *in what format*, and *how much* — at runtime — so the model can reliably complete complex, multi-step tasks.

The operative word is **dynamic**. Not a better string. A better system.

If prompt engineering is copywriting, context engineering is systems architecture.

---

## Your Context Window Is a Resource Budget, Not a Text Box

A 128K token window sounds enormous — until you're running a multi-agent pipeline and you've burned 60K tokens on irrelevant RAG chunks, bloated conversation history, and a system prompt that reads like a terms-of-service agreement.

Here's what competes for space in a production agent's context window:

- **System instructions** — role, constraints, output format
- **Tool schemas** — JSON Schema definitions for every callable function (these are expensive: a 15-tool agent can burn 4K+ tokens on schemas alone)
- **Retrieved knowledge** — RAG chunks, API responses, database results
- **Conversation history** — full or compressed prior turns
- **Working memory** — scratchpad state from prior agent steps
- **Current user input** — often the smallest piece

When teams treat this as "just put everything in," they get models that lose coherence mid-task, ignore late instructions due to lost-in-the-middle degradation, or silently truncate critical state when the context limit is hit during an agentic loop.

Context engineering isn't about fitting more. It's about fitting *right*.

---

## Show, Don't Tell: Static Prompt vs. Engineered Context

### The Prompt-Engineered Version

```
You are a research assistant. When given a topic, search for relevant
information and summarize it. Be thorough and cite your sources.
```

In a notebook, this works. In production, when a user asks *"What's the competitive landscape for vector databases in enterprise RAG deployments?"*, the model has no idea how many sources to retrieve, what time window to apply, whether to prioritize vendor docs or analyst reports, or what format the downstream consumer expects. It improvises. Sometimes well. Often not.

### The Context-Engineered Version

This is the actual input the system assembles at runtime — programmatically, per query:

```xml
<agent_config>
  <role>Research decomposition agent. Break complex queries into
  parallelizable search subtasks.</role>
  <constraints>
    - Max subtasks: 10
    - Prioritize: (1) recency, (2) domain authority, (3) citation count
    - Output: valid JSON only — no prose wrapper
  </constraints>
</agent_config>

<memory_context>
  <prior_sessions>User previously researched Pinecone, Weaviate.
  Skip basics.</prior_sessions>
  <user_preferences>Format: structured JSON.
  Sources: arXiv, vendor blogs, Gartner.</user_preferences>
</memory_context>

<output_schema>
{
  "subtasks": [{
    "id": "string",
    "query": "string",
    "source_type": ["academic"|"vendor"|"analyst"],
    "time_window": {"start": "YYYY-MM-DD", "end": "YYYY-MM-DD"},
    "priority": 1-10
  }]
}
</output_schema>
```

This isn't a prompt. It's a **context payload** — assembled from session history, the memory layer, the current query, and the downstream orchestration contract. The model receives exactly what it needs. Nothing more.

The quality difference isn't marginal. It's categorical.

---

## Four Context Strategies You Should Be Using Now

### 1. Context Compression — Don't Dump History, Distill It

After each agent step, run a summarization pass instead of carrying full conversation history:

```python
def compress_history(messages, token_budget):
    if token_count(messages) < token_budget:
        return format_full(messages)

    recent = messages[-3:]  # Keep last 3 turns verbatim
    prior_summary = llm.summarize(
        messages[:-3],
        instruction="Extract decisions, tools called, key facts only."
    )
    return f"<summary>{prior_summary}</summary>\n{format_full(recent)}"
```

You're preserving **semantic continuity** while controlling cost. In a 20-turn agentic loop, this alone can cut token spend by 40-60% without degrading task completion.

### 2. Context Selection — Retrieval Quality Over Quantity

The RAG community learned this painfully: more chunks ≠ better answers. Production-grade context selection means:

- **Reranking** retrieved chunks before injection (cross-encoders, ColBERT)
- **Filtering by recency AND relevance** — a perfectly relevant 2022 chunk may be wrong in 2025
- **Deduplication** — embedding similarity thresholds to kill near-duplicate retrievals
- **Metadata injection** — not just the chunk text, but `source`, `date`, `confidence_score` as structured tags

```python
def build_rag_context(query, chunks, token_budget):
    reranked = reranker.score(query, chunks)
    filtered = [c for c in reranked
                if c.score > 0.7 and c.date > cutoff]
    deduped = deduplicate(filtered, threshold=0.92)

    context = ""
    for chunk in deduped:
        context += f'<source id="{chunk.id}" date="{chunk.date}" '
        context += f'confidence="{chunk.score:.2f}">{chunk.text}</source>\n'
        if token_count(context) > token_budget:
            break
    return context
```

The structured metadata isn't decoration — models demonstrably use source dates and confidence scores to resolve conflicting information and calibrate hedging language.

### 3. Context Isolation — Scope by Agent Role

In multi-agent systems, context leakage is a real failure mode. An agent tasked with "fetch competitor pricing" should never receive the full conversation about the user's internal budget constraints.

The principle: **minimize shared state, maximize task-specific context.** Build a dedicated context assembler function per agent role — not a shared global state dump. Each sub-agent gets only the slice of state relevant to its task boundary.

### 4. Structured Working Memory — Compress Between Steps

Instead of passing raw LLM prose between agent steps, compress intermediate outputs into structured working memory:

```json
{
  "step": "competitive_analysis",
  "findings": {
    "pinecone": {"pricing": "pod-based", "p99_latency_ms": 12},
    "weaviate": {"pricing": "consumption", "p99_latency_ms": 8}
  },
  "sources": ["vendor_docs", "benchmark_2024"],
  "confidence": 0.87,
  "open_questions": ["Weaviate enterprise SLA unverified"]
}
```

This becomes the context input for the *next* agent step — dense, unambiguous, token-efficient. No prose. No redundancy. Pure signal.

---

## What This Changes In Your Stack

**Infrastructure:** You need a context budget manager that tracks token consumption across tools, history, and retrieved chunks *before* the API call — not after you get a 400 error.

**Orchestration:** Your agent loop needs context-awareness. After each step: does the next step need the full prior context, or a compressed representation? Build that branching logic explicitly.

**Evaluation:** Stop evaluating prompts in isolation. Evaluate the context pipeline end-to-end. What's the information density of your retrieved context vs. response quality? What's your signal-to-token ratio?

**Team structure:** Context engineering sits at the intersection of ML engineers (retrieval and compression strategies) and software engineers (runtime assembly systems). Treat it as infrastructure, not prompt tweaking.

---

## Your Concrete Action List

**1. Audit your context window.** Log the full input payload for your top 5 production LLM calls. What percentage is signal vs. structural overhead or stale history?

**2. Implement history compression.** If you're passing full message history beyond 5 turns, you're bleeding tokens. Build the summarization pass.

**3. Add metadata to RAG chunks.** Source, date, confidence — as structured XML or JSON, not prose. Models use them for conflict resolution.

**4. Define output schemas in your context payload.** Unstructured output forces the next consumer to parse ambiguity. Define the contract.

**5. Scope context per agent role.** In multi-agent pipelines, draw explicit boundaries. One assembler function per role.

---

The teams shipping reliable, production-grade agents aren't writing better prompts. They're building better systems — systems that construct the right context, at the right moment, for the right task.

The context window is not a text box. It's the most critical resource in your LLM architecture. Engineer it accordingly.

---

*What context engineering patterns are you running in production? I'm especially curious how teams are handling compression in long-running agentic loops — drop your approach below.*

**#ContextEngineering #LLM #AIEngineering #RAG #AgentArchitecture #MLEngineering**
