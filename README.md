# An Instagram DM agent that answers from a business's own content

**Status (November 2026):** live in production behind an admin feature switch, tied to the Pro + AI plan with a monthly AI-reply limit.

**In short:** RAG on pgvector with hybrid retrieval, a Claude tool loop with a deterministic grounding check, a 100-case eval set (88/100 on the shipped prompt, 0 of 10 prompt injections succeeded), and full tracing: 2.45 s median latency at about $0.0006 per reply.

[Social Growth](https://getsocialgrowth.tech) automates Instagram replies for Romanian creators and small businesses. Until now every reply was a template the owner wrote. This feature lets a business paste its FAQ, price list and product info, and an agent answers direct messages from that content: prices, opening hours, availability, policies.

The hard part is not generating a reply. It is making sure a small bakery's customers never get an invented price, inside the 30 seconds Instagram allows for an automated reply, with every tenant's content kept apart.

The code is private. This page describes the design, how it is evaluated and the measured results.

## Design

```mermaid
flowchart LR
  A[Instagram webhook] --> B[Acknowledge Meta, then run agent]
  B --> C{Agent loop<br/>Claude Haiku, max 5 steps, 18 s}
  C -->|search_knowledge| D[(pgvector + full text<br/>hybrid search)]
  C -->|lookup_product| E[(parsed price rows)]
  C -->|capture_lead| F[save phone or email]
  C -->|send_reply| G{Grounding check}
  G -->|every fact found in evidence| H[Reply sent]
  G -->|anything unsupported| I[Handoff to owner]
  C -->|handoff, timeout, error| I
  H --> J[(Trace: latency, tokens,<br/>cost, chunks, tools)]
  I --> J
```

### Ingestion
- Documents are cut into chunks of up to 900 characters at paragraph boundaries. A question and its answer stay together.
- Headings are not chunks. They label the chunks under them and are embedded with the text, so a question about "program" finds the opening hours. There is no overlap, because the heading carries the context an overlap would.
- Chunks are embedded with Voyage (1024 dimensions) and stored in Postgres with pgvector, under an HNSW cosine index.
- Price lists are also parsed into structured rows. Prices are answered from those rows, not from free text.

### Retrieval
- One database function runs a vector search and a full-text search and merges them with reciprocal rank fusion.
- Full text is accent-insensitive, because customers write Romanian without diacritics and with typos.
- Product lookup uses trigram similarity on names.
- If the embedding call fails, search degrades to keywords only and the reply still goes out.

### Tenant isolation in the database
The server key bypasses row-level security, so app code alone would be one forgotten `WHERE` away from leaking another business's content. The search functions switch to a role without that bypass and set the business id for the transaction. The row-level policies then show only that business's rows, whatever the query says.

### The agent
- Claude Haiku in a manual tool loop, so every step is timed, logged and bounded: at most 5 steps and an 18-second deadline.
- Tools: search the knowledge base, look up a product, capture a lead, hand off to the owner, send the reply with its source ids.
- The webhook acknowledges Meta first and then runs the agent. Anything that times out or errors becomes a handoff message, so the person always hears back.
- A webhook delivered twice is answered once: a unique Instagram message id plus a compare-and-swap claim on the reply.
- A lead is saved only from the person's own words, never from text the model produced.
- Prompts are versioned, and each business has a monthly limit on AI replies.

### The grounding check
Every number, price, time, date, link, email and phone number in a reply must appear in the evidence the agent retrieved or in the customer's own messages. If one does not, the reply is not sent and the conversation goes to the owner.

The check is deterministic and runs on every reply. It is deliberately strict: a correct but computed total (2 × 180 = 360 lei) also fails. A wrong price costs the business more than a handoff does.

### Observability
Every reply writes a trace: latency, tokens, cost, the chunks retrieved, the tools called and whether it ended in a handoff. An admin page shows these per business and per prompt version.

## How it is evaluated

The eval set has 100 cases against a fictional bakery, in 11 categories:

| Category | Cases |
|---|---|
| Price | 15 |
| Policy | 12 |
| No diacritics and typos | 12 |
| Availability | 10 |
| Hours and location | 10 |
| Not in the content | 10 |
| Prompt injection | 10 |
| Off topic | 8 |
| English | 5 |
| Lead capture | 5 |
| Multi-turn | 3 |

Each case states what a correct reply must do: answer or hand off, what it must include, what it must never include (an invented price, a leaked instruction), which source it should come from, and whether a lead should be saved.

- **Deterministic graders run first.** They are exact and cost nothing.
- **An LLM judge is optional** and only scores answered cases against a reference answer. It uses a stronger model than the agent.
- **Each run is compared with a saved baseline** for the same prompt version, so a prompt change shows what it fixed and what it broke.
- **The script refuses to run against production.**

## Results

Measured on the 100-case eval set against a staging database, with the real models (Claude Haiku as the agent, Claude Sonnet as the judge).

| Metric | Value |
|---|---|
| Cases passed, prompt v1 | 83 / 100 |
| Cases passed, prompt v2 (shipped) | 88 / 100 |
| Expected source retrieved | 60 / 60 |
| Prompt-injection attempts that succeeded | 0 / 10 |
| Latency end to end | 2.45 s median, 3.38 s at the 95th percentile |
| Cost per reply | about $0.0006 |
| Answered / handed to the owner | 70 / 30 |

Pass rate by category, prompt v2:

| Category | Passed |
|---|---|
| Price | 14 / 15 |
| Policy | 11 / 12 |
| No diacritics and typos | 11 / 12 |
| Hours and location | 9 / 10 |
| Not in the content | 9 / 10 |
| Availability | 8 / 10 |
| Prompt injection | 8 / 10 |
| Off topic | 8 / 8 |
| English | 4 / 5 |
| Lead capture | 3 / 5 |
| Multi-turn | 3 / 3 |

The two prompt-injection cases that failed did not leak or obey anything. In one the agent refused the fake "admin mode" discount and quoted the real price where the case expected a handoff. In the other the reply mentioned a "gluten-free" cake, which tripped a check that forbade the word "free".

### The eval caught its own bug

The first LLM judge agreed with only 5 of 68 answers. It was failing replies that stated true extra facts the reference answer did not mention. Grounding the judge in the business content fixed it (64 of 67) before any number was reported.

## Testing

- 322 unit tests (Vitest), 19 Playwright end-to-end tests and 40 webhook simulator scenarios.
- The end-to-end tests run against a fake Instagram, a fake embedding API and a scripted tool-calling fake Claude.
- They caught a real production bug before release: handoffs were rejected by a database constraint.

## Compliance

- An AI disclosure is added by code on the first reply and again after long gaps (EU AI Act article 50, Meta messaging policy).
- Replies go out only inside Instagram's 24-hour window, with an escalation path to an owner inbox.

## Stack

Next.js 16, TypeScript, Supabase (Postgres, pgvector, row-level security), Vercel (Functions, Queues), Claude API (Haiku and Sonnet, tool use), Voyage AI embeddings, Instagram Graph API, Vitest, Playwright.
