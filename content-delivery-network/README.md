# Content Delivery Network (CDN) Design

## Problem Statement
Design a globally distributed Content Delivery Network (CDN) to serve static assets (images, CSS, JavaScript built via Webpack/Esbuild) and cacheable dynamic API responses to users with the lowest possible latency, regardless of their geographic location.

## Requirements
- **Functional requirements:**
  - Route users to the geographically closest edge server.
  - Cache content effectively and provide mechanisms for cache invalidation (purging).
  - Fallback to the origin server upon cache misses.
- **Non-functional requirements:**
  - Ultra-low latency (Time to First Byte < 50ms).
  - Massive bandwidth throughput.
  - Highly resilient to DDoS attacks.

## High-Level Architecture
```text
      [ User in Tokyo ]                   [ User in London ]
             |                                     |
    (Anycast DNS Routing)                 (Anycast DNS Routing)
             |                                     |
  [ Edge PoP - Tokyo ]                  [ Edge PoP - London ]
  (Nginx / Redis Cache)                 (Nginx / Redis Cache)
             \                                     /
              \                                   /
               +-----[ Origin Server (US-East) ]-+
                     (Next.js / Express API)
```
1. **Anycast Routing:** A user requests `cdn.example.com`. BGP Anycast routes their network request to the physically closest Point of Presence (PoP).
2. **Edge Cache:** The edge server (running optimized Nginx or Varnish) checks its local memory/disk for the asset.
3. **Cache Hit:** If found, it serves the file instantly.
4. **Cache Miss:** If not, the edge server fetches the file from the Origin Server (e.g., an Azure Blob Storage bucket or Node.js server), stores it locally based on `Cache-Control` headers, and returns it to the user.

## Key Design Decisions & Tradeoffs
- **Decision 1: Routing Strategy (Anycast vs Geo-DNS)**
  - *Why Anycast:* Anycast uses BGP routing at the network layer to route traffic to the closest healthy server IP. It is inherently resilient—if the Tokyo data center goes completely offline, BGP routes automatically flow to the next closest center (e.g., Singapore) without waiting for DNS TTLs to expire.
  - *Tradeoff:* Harder to set up and debug than simple DNS routing, and stateful TCP connections can occasionally be broken if routes flap.
- **Decision 2: Cache Eviction Policy (LRU)**
  - *Why Least Recently Used (LRU):* Edge servers have finite SSD/RAM space. When the cache is full, we evict the assets that haven't been requested in the longest time. 
  - *Tradeoff:* Niche, rarely accessed long-tail content will frequently experience cache misses and slower load times.
- **Decision 3: Cache Invalidation (Purging)**
  - *Why Tag-based Invalidation:* Purging by exact URL is rigid. We use Surrogate Keys (Cache Tags). When the origin server updates a product, we issue a purge command for the tag `product-123`, and all edge nodes instantly invalidate any cached HTML, JSON, or images associated with that tag.
  - *Tradeoff:* Requires complex metadata management at the edge layer to track which URLs map to which tags.

## Scaling Considerations
- To protect the Origin Server from being overwhelmed during a massive cache-miss event (e.g., a viral post), we implement "Request Collapsing." If 1,000 users hit the Tokyo edge node simultaneously for an uncached file, the edge node pauses 999 of the requests, fetches the file from the origin exactly *once*, caches it, and then fulfills all 1,000 requests.

## What I'd Do Differently
Serving purely static files is becoming a commodity. To truly modernize, I would push compute to the edge (Edge Functions like Cloudflare Workers). By running lightweight V8 isolates directly at the PoPs, we could handle A/B testing, JWT authentication, and customized API responses right at the edge, drastically reducing load on the central Node.js origin servers.
