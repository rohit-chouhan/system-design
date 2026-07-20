# Scalable Web Hosting Architecture

## Problem Statement
Design a highly available and scalable web hosting architecture for an enterprise-level SaaS application. The platform must serve dynamic web traffic, handle sudden spikes in user load, maintain 99.99% uptime, and support zero-downtime deployments for the engineering team.

## Requirements
- **Functional requirements:**
  - Route traffic globally to the nearest data center.
  - Serve frontend assets (React/Vue) and backend APIs (Node.js/PHP).
  - Support CI/CD pipelines (GitHub Actions) for seamless updates.
- **Non-functional requirements:**
  - Auto-scaling based on CPU/Memory utilization.
  - Fault tolerance (resilience against AZ or Server failures).
  - Secure (HTTPS termination, DDoS protection).

## High-Level Architecture
```text
                  [ Users ]
                      |
        [ Cloudflare / Azure Front Door (DNS, WAF, CDN) ]
                      |
            [ Azure Load Balancer ]
                      |
        +-------------+-------------+
        |                           |
[ App Server 1 ]            [ App Server 2 ]  <-- Auto-scaling Group
(Node.js / Express)         (Node.js / Express)
(Docker Containers)         (Docker Containers)
        |                           |
        +-------------+-------------+
                      |
           [ Primary PostgreSQL DB ]
                      |
           [ Read-Replica PostgreSQL ]
```
1. **Edge Routing:** Traffic hits Cloudflare/Azure Front Door, which handles SSL termination, blocks malicious bots (WAF), and serves static assets.
2. **Load Balancing:** Dynamic API requests are forwarded to a regional Load Balancer.
3. **Compute:** The LB distributes requests in a Round-Robin fashion to an auto-scaling cluster of **Node.js** servers running in **Docker** containers.
4. **Data:** Servers read/write to a highly available **PostgreSQL** cluster.

## Key Design Decisions & Tradeoffs
- **Decision 1: Containerization (Docker) vs Bare Metal/VMs**
  - *Why Docker:* Containers ensure environmental parity between local development and production. They boot in seconds, allowing the auto-scaling group to react instantly to traffic spikes compared to provisioning full VMs.
  - *Tradeoff:* Requires infrastructure orchestration (Kubernetes or Azure App Service/AWS ECS), adding operational complexity.
- **Decision 2: Auto-scaling Triggers (CPU vs Custom Metrics)**
  - *Why CPU & Memory:* We scale the Node.js tier based on CPU utilization crossing 70%. Because Node is single-threaded, high CPU directly correlates to event-loop lag. 
  - *Tradeoff:* CPU scaling is reactive. A sudden, massive spike might cause dropped requests before the new containers fully boot. Predictive scaling or queue-based scaling might be needed later.
- **Decision 3: Zero-Downtime Deployments (Rolling vs Blue-Green)**
  - *Why Rolling Updates:* In our CI/CD pipeline (GitHub Actions), we update 20% of the containers at a time. The Load Balancer drains traffic from old containers, they shut down gracefully, and new ones spin up.
  - *Tradeoff:* Rolling updates mean two versions of the code are running simultaneously for a brief period, requiring strict backward compatibility in API contracts and database schemas.

## Scaling Considerations
- As the application grows, the single primary database becomes the bottleneck. We must implement read-replicas. The Node.js application is configured to route all `SELECT` queries to the replicas, and all `INSERT/UPDATE` queries to the primary writer node.

## What I'd Do Differently
Managing infrastructure manually via cloud dashboards leads to configuration drift. I would implement Infrastructure as Code (IaC) using Terraform or Azure Bicep from day one, allowing the entire hosting environment to be spun up, audited, or replicated to another region with a single command.
