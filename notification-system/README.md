# Notification System

## Problem Statement
Design a scalable notification system capable of sending millions of messages across various channels (Email, SMS, Push Notifications) reliably and with low latency.

## Requirements
- **Functional requirements:**
  - Expose an API for internal services to trigger notifications.
  - Support multiple channels (Email, SMS, Push).
  - Respect user preferences (opt-outs, channel preferences).
- **Non-functional requirements:**
  - High availability and horizontal scalability.
  - Reliable delivery (at-least-once guarantee).
  - Handling third-party rate limits and outages gracefully.

## High-Level Architecture
```text
[Internal Services] -> [Express.js Notification API] -> [Kafka (Event Bus)]
                                                             |
                                      +----------------------+----------------------+
                                      |                      |                      |
                              [Node.js Email]         [Node.js SMS]        [Node.js Push]
                                      |                      |                      |
                               [SendGrid/SES]             [Twilio]         [Firebase (FCM)]
```
1. **Trigger:** Services call the **Express.js API** with a user ID and message payload.
2. **Routing & Fan-out:** The API checks user preferences (in **MongoDB**), resolves contact info, and publishes tasks to channel-specific Kafka topics.
3. **Processing:** **Node.js microservices** consume from their respective topics and call third-party APIs (like **Firebase** for push).
4. **Retry/DLQ:** Failed sends are routed to a retry queue with exponential backoff.

## Key Design Decisions & Tradeoffs
- **Decision 1: Pub/Sub Architecture (Kafka vs RabbitMQ)**
  - *Why Kafka:* For high throughput fan-out and replayability. If a worker goes down, Kafka retains the messages safely until it recovers.
  - *Tradeoff:* Kafka is operationally complex compared to a simpler queueing system like RabbitMQ or SQS.
- **Decision 2: Delivery Guarantees (At-Least-Once vs Exactly-Once)**
  - *Why At-Least-Once:* Exactly-once is notoriously difficult in distributed systems, especially when interfacing with external APIs (e.g., Twilio might receive the request, send the SMS, but timeout on the response). We aim for at-least-once and build idempotency into our workers where possible, though duplicate SMS messages in rare failure modes are deemed acceptable over dropped messages.
  - *Tradeoff:* Users might occasionally receive duplicate notifications during system retries.
- **Decision 3: Retry mechanism and Dead Letter Queues (DLQ)**
  - *Why Retry Topics:* Third-party APIs (like SendGrid) can go down or rate-limit us. We implement delayed retry topics using exponential backoff. If a message fails after N retries, it moves to a DLQ for manual inspection.
  - *Tradeoff:* Adds complexity to the worker logic and requires monitoring the DLQ to ensure it doesn't grow unbounded.

## Scaling Considerations
- During massive events (e.g., breaking news push to all users), the fan-out process from one event to millions of Kafka messages can bottleneck the API. This requires a dedicated fan-out worker cluster that reads high-level events and generates the individual user tasks asynchronously.
- Worker clusters must auto-scale based on Kafka consumer lag to handle sudden spikes in notification volume.

## What I'd Do Differently
Managing user preferences and opt-outs synchronously during the API call can slow down ingestion. I would move preference checking downstream into the worker processing phase. Additionally, implementing an aggressive deduplication cache (e.g., Redis with a 5-minute TTL) would help prevent spamming users if upstream services accidentally fire the same trigger multiple times.
