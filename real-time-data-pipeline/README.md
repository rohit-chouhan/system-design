# Real-Time Data Pipeline

## Problem Statement
Design a data pipeline that ingests high-volume financial or business events (e.g., transactions, user actions), transforms them, and serves aggregated metrics to real-time dashboards with sub-second latency. The system must process tens of thousands of events per second.

## Requirements
- **Functional requirements:**
  - Ingest continuous streams of data from multiple sources.
  - Validate and clean incoming data.
  - Compute real-time aggregations (e.g., sum of transactions per minute, active users).
  - Serve computed metrics to user-facing dashboards.
- **Non-functional requirements:**
  - Low latency (end-to-end processing under 1 second).
  - High throughput and scalability.
  - Fault tolerance (no data loss in case of node failures).

## High-Level Architecture
```text
[Data Sources] -> [Kafka (Message Broker)] -> [DataBricks (Spark Streaming / Python)] 
                                                      |
                                             [Redis / PostgreSQL] -> [Node.js Dashboard API]
```
1. **Ingestion:** Data sources publish events to Kafka topics.
2. **Stream Processing:** **DataBricks** (running Python/Spark Streaming) consumes events, validates schemas, and computes rolling aggregations.
3. **Storage:** Computed aggregates are pushed to a fast read-store (Redis for latest state, **PostgreSQL** for historical charting).
4. **Serving:** **Node.js Dashboard APIs** query the read-store to serve client visualizations.

## Key Design Decisions & Tradeoffs
- **Decision 1: Stream Processing (DataBricks/Spark) vs Batch Processing**
  - *Why Stream Processing:* Financial and operational dashboards require up-to-the-second accuracy. Batch processing adds too much latency (minutes to hours). DataBricks gives us a unified engine for this.
  - *Tradeoff:* Stream processing is more complex to maintain, handle late-arriving data, and manage state compared to simpler cron-based batch jobs.
- **Decision 2: Handling Schema Changes (Schema Registry)**
  - *Why Schema Registry:* Upstream data formats inevitably change. We use Confluent Schema Registry (Avro/Protobuf) to enforce contracts. If a producer sends malformed data, it's rejected at the Kafka entry point, preventing pipeline breakage downstream.
  - *Tradeoff:* Requires strict coordination with producer teams when evolving schemas.
- **Decision 3: Kappa Architecture over Lambda**
  - *Why Kappa Architecture:* We use a single stream processing path (Kappa) rather than maintaining separate batch and stream paths (Lambda). All data, historical and real-time, is processed via Kafka (using long retention or tiered storage).
  - *Tradeoff:* Re-processing historical data requires scaling up the stream processing cluster temporarily, which can be resource-intensive compared to standard Hadoop/Spark batch jobs.

## Scaling Considerations
- Kafka topics must be appropriately partitioned based on a high-cardinality key (e.g., user ID or region) to allow parallel consumption by Flink workers.
- Handling "hot keys" (e.g., a massive merchant with disproportionate transaction volume) in Flink requires local pre-aggregation before global aggregation to prevent specific worker nodes from being overwhelmed.

## What I'd Do Differently
Currently, late-arriving events (e.g., mobile offline transactions) might update older aggregates, causing dashboard values to jump unexpectedly. I would implement strict watermark strategies and perhaps maintain separate "provisional" vs "finalized" metrics in the UI to manage user expectations around late data.
