# Real-Time Collaborative Dashboard

## Problem Statement
Design a real-time analytics dashboard (similar to SAP Analytics Cloud or a live DataBricks UI) where multiple users can view financial and operational metrics. If one user updates a shared global filter (e.g., changes the region from "NA" to "EMEA") or adds a comment, all other users currently viewing the same session should see the UI update instantly without refreshing the page.

## Requirements
- **Functional requirements:**
  - Serve complex analytical widgets and charts.
  - Maintain persistent WebSocket connections for active users.
  - Broadcast state changes (filter updates, annotations) to all users in a specific "room" or "dashboard session."
- **Non-functional requirements:**
  - Low latency for state synchronization (< 100ms).
  - Scalable to handle thousands of concurrent WebSocket connections.
  - Resilient to network drops (automatic reconnection and state reconciliation).

## High-Level Architecture
```text
[Next.js 14 Clients] <== WebSockets ==> [Node.js/Express WebSocket Servers]
                                                      |
                                          [Redis Pub/Sub (Message Broker)]
                                                      |
                                          [PostgreSQL (Primary State)]
```
1. **Connection:** When a user opens a dashboard, the **Next.js** frontend establishes a WebSocket connection to one of the **Node.js/Express** WebSocket servers and joins a specific "dashboard room."
2. **Action:** User A changes a filter. The client sends an event (`UPDATE_FILTER`) via the WebSocket.
3. **Broadcasting:** The WebSocket server receives the event, validates it, and publishes it to a Redis Pub/Sub channel associated with that dashboard.
4. **Fan-out:** All other WebSocket servers subscribe to this Redis channel. When they receive the message, they push the update to all connected clients (User B, User C) in that room.
5. **Persistence:** Asynchronously, the state change is saved to the **PostgreSQL** database so that future sessions load the correct state.

## Key Design Decisions & Tradeoffs
- **Decision 1: Transport Protocol (WebSockets vs Server-Sent Events (SSE) vs Polling)**
  - *Why WebSockets:* We need true bi-directional, low-latency communication. Polling is too slow and wastes bandwidth. SSE is good for one-way server-to-client updates, but users also push changes frequently.
  - *Tradeoff:* WebSockets are stateful. Load balancers must be configured for long-lived connections, and deploying server updates requires gracefully draining connections.
- **Decision 2: Scaling WebSockets (Redis Pub/Sub)**
  - *Why Redis Pub/Sub:* A single Node.js instance can only hold a finite number of connections (e.g., 10k-50k). When we scale out to multiple servers, User A and User B might be connected to different servers. Redis Pub/Sub acts as the central backplane so Server 1 can broadcast User A's action to Server 2.
  - *Tradeoff:* Redis Pub/Sub offers no delivery guarantees (fire and forget). If a server temporarily drops its Redis connection, it misses messages.
- **Decision 3: Handling Concurrent Edits (Last-Write-Wins vs OT/CRDT)**
  - *Why Last-Write-Wins (LWW):* For a dashboard (updating a filter or a layout widget), strict Operational Transformation is overkill. We use simple LWW with a server-side timestamp to resolve conflicts if two users edit the same widget simultaneously.
  - *Tradeoff:* In rare cases, a user's action might be overwritten if they had high latency and their "older" action arrives at the server after someone else's "newer" action.

## Scaling Considerations
- Node.js is single-threaded. To maximize a multi-core server, we run multiple Node processes (using cluster module or Docker containers) and route traffic via an Nginx/HAProxy load balancer using IP Hash to maintain sticky sessions if necessary (though Redis makes strict stickiness optional).
- Heavy analytical queries triggered by filter changes shouldn't block the WebSocket event loop. The WebSocket server should offload data fetching to a separate REST API or worker queue, then push the result back when ready.

## What I'd Do Differently
To solve the issue of missed messages if a client briefly disconnects, I would replace standard Redis Pub/Sub with Redis Streams or a lightweight Kafka topic. This allows the client to pass a "last seen message ID" upon reconnecting, and the server can replay any events they missed during the micro-outage, ensuring perfect eventual consistency.
