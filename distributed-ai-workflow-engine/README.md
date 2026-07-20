# Distributed AI Workflow Engine

## Problem Statement
Design a highly scalable workflow automation platform (similar to Zapier or Make) that executes user-defined multi-step processes. For example: "When a new lead arrives via Webhook -> Analyze sentiment with OpenAI -> If Positive, add to MongoDB -> Send welcome email via Node.js Mailer." The system must guarantee execution, handle external API failures gracefully, and execute complex logic securely.

## Requirements
- **Functional requirements:**
  - Ingest triggers from various sources (Webhooks, Cron schedules).
  - Execute Directed Acyclic Graphs (DAGs) representing user workflows.
  - Pause execution and retry upon third-party API rate limits (e.g., OpenAI HTTP 429).
- **Non-functional requirements:**
  - At-least-once execution guarantee (no lost workflows).
  - High throughput (thousands of concurrent workflow executions).
  - Isolation (one user's heavy workflow shouldn't starve other users).

## High-Level Architecture
```text
[External Webhooks / Triggers] 
              |
[ Node.js Ingestion API (Express.js) ] -> [ MongoDB (Save raw event) ]
              |
[ Kafka (Event Bus / Queue) ]
              |
      +-------+-------+
      |               |
[ DAG Executor 1 ] [ DAG Executor 2 ] (Node.js Microservices)
      |               |
[ OpenAI API ]   [ External APIs (Stripe, Email, etc.) ]
```
1. **Trigger:** A payload hits the Ingestion API. It is instantly saved to **MongoDB** (for audit/replay) and an event is published to **Kafka**.
2. **Orchestration:** A Node.js microservice (the Executor) picks up the message. It pulls the user's workflow definition from the database.
3. **Execution:** The Executor processes the workflow step-by-step. State transitions for each step (PENDING -> RUNNING -> SUCCESS/FAILED) are committed to the database.
4. **AI Integration:** For AI steps, it calls the **OpenAI API**.
5. **Retries:** If an external API fails, the step is placed in a delayed retry queue.

## Key Design Decisions & Tradeoffs
- **Decision 1: Execution State Management (In-Memory vs Database)**
  - *Why Database-backed State:* A workflow might take minutes (or days, if waiting for human approval) to complete. Storing step-by-step state in **MongoDB** ensures that if an Executor node crashes, another node can pick up exactly where it left off.
  - *Tradeoff:* Massively increases database write I/O. Every single step transition requires a database commit.
- **Decision 2: Message Queue (Kafka vs RabbitMQ)**
  - *Why Kafka:* Kafka allows us to logically partition workloads. We can partition by `User_ID` to guarantee strict ordering of a specific user's workflows, and ensure fair resource allocation.
  - *Tradeoff:* Kafka lacks native "delayed messages" (e.g., "retry this in 5 minutes"). We have to implement separate timing wheels or use specialized delayed topics.
- **Decision 3: Handling Third-Party API Rate Limits**
  - *Why Circuit Breakers & Exponential Backoff:* When hitting APIs like OpenAI, we respect `Retry-After` headers. If an API is completely down, a Circuit Breaker trips, pausing all workflows relying on that API instead of hammering it and failing every user's task.
  - *Tradeoff:* Workflows become asynchronous and unpredictable in their completion times, requiring robust UI feedback to users (e.g., "Step paused due to OpenAI rate limits").

## Scaling Considerations
- Executing user-defined logic (like custom JavaScript snippets in a workflow) requires secure sandboxing. We would use isolated V8 isolates (like Cloudflare Workers architecture) or ephemeral Docker containers to prevent malicious code from accessing the host network or file system.

## What I'd Do Differently
Polling a database constantly to find workflows that need to be retried or resumed is inefficient. I would integrate a dedicated workflow orchestration engine like Temporal.io or Apache Airflow, which handles distributed state, retries, and timers natively, allowing the Node.js microservices to focus purely on the business logic of individual steps.
