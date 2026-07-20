# Rate-Limited API Gateway

## Problem Statement
Design an API gateway that sits in front of backend microservices and protects them from being overwhelmed by too many requests (either malicious DDoS attacks or noisy neighbors). We need to handle 100k+ requests per second across millions of users.

## Requirements
- **Functional requirements:**
  - Allow/deny requests based on user ID or IP address.
  - Support different rate limits based on user tiers (e.g., Free vs Premium).
  - Return clear HTTP 429 Too Many Requests headers (including `Retry-After`).
- **Non-functional requirements:**
  - Extremely low latency (rate limit check must add < 2ms).
  - High availability and fault tolerance (if the rate limiter goes down, default to allowing traffic rather than blocking).
  - Accuracy in distributed environments.

## High-Level Architecture
```text
[Clients] -> [Load Balancer] -> [API Gateway (Multiple Instances)] -> [Backend Services]
                                          |
                               [Redis Cluster (In-Memory Datastore)]
```
1. Request arrives at the API Gateway.
2. Gateway extracts the User ID or IP.
3. Gateway queries the Redis Cluster to evaluate the rate limit.
4. If allowed, counter is updated, and request is routed to the backend.
5. If denied, a 429 response is returned immediately.

## Key Design Decisions & Tradeoffs
- **Decision 1: Algorithm Choice (Token Bucket vs Sliding Window Counter)**
  - *Why Sliding Window Counter:* Token Bucket allows bursts, but Sliding Window Counter (using Redis hashes or sorted sets) provides a smoother limit without the massive memory overhead of storing every timestamp (like Sliding Window Log). We chose a Redis-backed Sliding Window approach for accuracy across distributed nodes.
  - *Tradeoff:* Sliding Window Counter can be slightly imprecise at the edges of windows, but saves massive amounts of memory compared to logging every request.
- **Decision 2: Where Rate Limiting Lives (Gateway vs Per-Service)**
  - *Why Gateway:* Centralized at the edge. It prevents unwanted traffic from ever reaching internal networks, simplifying backend service logic and preventing cascading failures deep in the stack.
  - *Tradeoff:* Internal service-to-service calls aren't rate-limited by default (would need a service mesh or local limits for that).
- **Decision 3: Handling Race Conditions in Distributed Rate Limiting**
  - *Why Redis Lua Scripts:* When multiple gateway instances check and increment the same user's counter simultaneously, race conditions occur. Using Redis Lua scripts ensures the `GET` and `INCR` operations are atomic.
  - *Tradeoff:* Lua scripts block the Redis event loop, so they must be extremely fast to avoid bottlenecking.

## Scaling Considerations
- At 100k+ RPS, a single Redis node will be overwhelmed. We must use a Redis Cluster, sharding data by User ID or IP to distribute the load across multiple masters.
- If Redis becomes unavailable, the gateway should fail open (allow requests) and log an alert, rather than failing closed and causing an entire system outage.

## What I'd Do Differently
Using a strict Redis-based rate limiter adds a network hop for every single request. In a very high-scale scenario, I would explore a hybrid approach: local in-memory token buckets on each gateway node that sync periodically with Redis, trading strict global accuracy for significantly lower latency and reduced load on Redis.
