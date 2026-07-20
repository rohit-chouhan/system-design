# AI Integration Gateway

## Problem Statement
What are we designing and why? What's the scale (users, requests/sec, data volume)?
We need to design a gateway that allows multiple internal applications (clients) to securely call external LLM APIs (like OpenAI, Anthropic) without hitting global rate limits, incurring unexpected massive costs, or experiencing cascading failures. Scale involves thousands of internal requests per minute, varying prompt lengths, and strict cost limits.

## Requirements
- **Functional requirements:**
  - Forward requests to LLM providers and stream responses back to clients.
  - Implement request queuing to handle traffic spikes.
  - Apply token and cost budgeting per client/application.
  - Cache repeated prompts to save costs and reduce latency.
- **Non-functional requirements:**
  - High availability: The gateway shouldn't be a single point of failure for internal apps.
  - Low added latency: The overhead of the gateway should be minimal (since LLM calls are already slow).
  - Observability: Detailed metrics on token usage, latency, and costs per application.

## High-Level Architecture
```text
[Internal Apps] -> [Azure Load Balancer] -> [Node.js/Express API Gateway] -> [OpenAI API]
                                                  |
                                         +--------+---------+
                                         |                  |
                                 [Redis: Rate Limits/  [MongoDB: Configs/
                                  Cache/Queue]          Budgeting]
```
1. **Client Apps** send requests with an internal API key.
2. **API Gateway Nodes (Express.js)** authenticate the request, check Redis for rate limits and available budget.
3. If valid, check **Cache (Redis)** for an identical prompt.
4. If a cache miss occurs, the request is forwarded to the **OpenAI API**. Large bursts are placed in a **Queue**.
5. Responses are streamed back via Server-Sent Events (SSE).

## Key Design Decisions & Tradeoffs
- **Decision 1: Centralized Gateway vs Client-Side Libraries**
  - *Why Centralized:* Easier to enforce global rate limits and aggregate token usage across the entire organization. Client-side libraries can't easily prevent global rate-limit breaches when multiple distinct apps call the same provider.
  - *Tradeoff:* Adds a network hop and a potential single point of failure (mitigated by deploying multiple gateway instances).
- **Decision 2: Redis for Token Budgeting vs MongoDB**
  - *Why Redis:* Token checking must be incredibly fast. We use Redis to keep running totals of tokens per app per minute/day.
  - *Tradeoff:* Redis data is volatile. We periodically flush usage data to a persistent DB (**MongoDB**) for long-term billing analysis and auditing.
- **Decision 3: Handling Rate Limits (Queueing vs 429s)**
  - *Why Queueing:* LLM APIs often have strict RPM (Requests Per Minute) limits. Instead of immediately failing client requests, we queue them (up to a timeout) to smooth out traffic bursts and maximize utilization of our tier limits.
  - *Tradeoff:* Requires maintaining open connections longer, increasing memory usage and concurrent connection limits on the gateway nodes.

## Scaling Considerations
- As the number of applications grows, the Redis instance might become a bottleneck for rate-limiting checks. We would need to shard Redis based on the client ID.
- Handling long-lived streaming connections (SSE) requires gateway nodes configured for high concurrency (e.g., non-blocking I/O in Node.js or Go) to avoid running out of file descriptors or thread pools.

## What I'd Do Differently
In the initial design, caching was based on exact prompt string matching, which is brittle. I would implement semantic caching (using lightweight embeddings and a vector DB like pgvector or RedisVL) to match semantically similar prompts, significantly improving the cache hit rate and further reducing costs.
