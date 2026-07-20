# URL Shortener

## Problem Statement
Design a highly scalable URL shortening service (like bit.ly) that takes a long URL and generates a short, unique alias. The system must handle massive read volume (redirects) and moderate write volume (URL creation).

## Requirements
- **Functional requirements:**
  - Given a long URL, generate a short URL (e.g., `short.ly/xyz123`).
  - Given a short URL, redirect the user to the original long URL (301 or 302 redirect).
  - Short links should not expire (or have a configurable expiration).
- **Non-functional requirements:**
  - Extremely low latency for redirects.
  - High availability (reads are critical).
  - Read-heavy workload (e.g., 100:1 read-to-write ratio).

## High-Level Architecture
```text
[Clients] -> [Load Balancer] -> [Web Servers (App Tier)]
                                   |                 |
                          [Redis (Cache)]     [Database (PostgreSQL/Cassandra)]
```
1. **Write (Shortening):** User submits a long URL. App tier generates a unique ID, converts it to Base62, stores the mapping in the DB, and returns the short URL.
2. **Read (Redirect):** User visits short URL. App tier checks Redis cache. If found, redirect immediately. If not, query DB, update cache, and redirect.

## Key Design Decisions & Tradeoffs
- **Decision 1: ID Generation (Hashing vs Key Generation Service)**
  - *Why Key Generation Service (KGS):* Using MD5/SHA to hash the long URL can lead to collisions and long strings that need to be truncated and conflict-resolved. Instead, we use a standalone KGS (or database auto-increment) to generate unique integers, which are then encoded using Base62 ([a-zA-Z0-9]).
  - *Tradeoff:* KGS introduces a new component to manage. To prevent it from being a single point of failure, it must pre-allocate blocks of IDs to app servers.
- **Decision 2: 301 vs 302 Redirects**
  - *Why 302 (Found) / Temporary:* A 301 (Moved Permanently) is cached aggressively by the browser. We use 302 so the request hits our servers every time, allowing us to track analytics (click rates, geography) accurately.
  - *Tradeoff:* 302 adds server load and slight latency for the user compared to a browser-cached 301.
- **Decision 3: Database Choice (Relational vs NoSQL)**
  - *Why NoSQL (Cassandra/DynamoDB):* The schema is incredibly simple (Key-Value essentially: `short_url -> long_url`). We need massive read scalability and easy horizontal scaling.
  - *Tradeoff:* NoSQL sacrifices complex query capabilities, but we don't need them for this specific access pattern.

## Scaling Considerations
- The read-heavy nature requires an aggressive caching layer. We use Redis or Memcached. A cache eviction policy like LRU (Least Recently Used) ensures only active links consume memory.
- If the system scales globally, deploying read replicas of the database and cache to different geographic regions (CDN for dynamic content or edge computing) will minimize redirect latency for global users.

## What I'd Do Differently
For a truly global service, centralizing the database can still cause latency due to the speed of light. I would leverage edge computing (like Cloudflare Workers) to handle redirects directly at the edge, syncing the URL mappings to a distributed edge key-value store.
