# Enterprise RAG Knowledge Base

## Problem Statement
Design a Retrieval-Augmented Generation (RAG) system that allows employees to query internal company documents (PDFs, Confluence pages, codebases). The system must ingest thousands of documents daily, provide accurate and hallucination-free answers with citations, and strictly enforce document-level access controls (a user cannot query a document they don't have permissions for).

## Requirements
- **Functional requirements:**
  - Asynchronous pipeline to ingest, parse, and chunk documents.
  - Generate embeddings and store them in a Vector Database.
  - Expose a chat API that retrieves relevant context and streams LLM answers.
  - Filter search results based on user access control lists (ACLs).
- **Non-functional requirements:**
  - High accuracy (relevance of retrieved chunks is critical).
  - Low latency for the search and retrieval phase (< 200ms) before the LLM generation starts.
  - Scalable ingestion pipeline that doesn't block read queries.

## High-Level Architecture
```text
[Data Sources] -> [Python Ingestion Workers] -> [OpenAI Embedding API]
                               |                            |
                        [MongoDB (Docs)]              [PostgreSQL (PgVector)]
                                                            |
[Next.js 14 App] -> [Node.js/Express Chat API] -------------+
                             |
                     [OpenAI (GPT-4)]
```
1. **Ingestion:** A cron job or webhook triggers document ingestion. **Python workers** parse text, split it into semantic chunks, and pass them to the **OpenAI Embedding API** (e.g., text-embedding-3-small).
2. **Storage:** The raw text and metadata (including ACLs) are stored in **MongoDB**. The vector embeddings are stored in **PostgreSQL** using the PgVector extension.
3. **Retrieval:** User asks a question via the **Next.js frontend**. The **Express.js Chat API** generates an embedding for the query.
4. **Search:** The API performs a similarity search on PostgreSQL, applying a metadata filter to only return chunks the user is authorized to see.
5. **Generation:** The retrieved text chunks are injected into the LLM prompt. The **OpenAI LLM** generates the answer, which is streamed back to the client.

## Key Design Decisions & Tradeoffs
- **Decision 1: Chunking Strategy (Fixed Size vs Semantic)**
  - *Why Semantic Chunking:* Splitting by strict character count can cut sentences in half, losing context. We split by logical boundaries (paragraphs, markdown headers) with some overlap between chunks to preserve context.
  - *Tradeoff:* More complex to implement and parse compared to a naive sliding window.
- **Decision 2: Search Strategy (Vector Only vs Hybrid Search)**
  - *Why Hybrid Search:* Pure vector search is great for semantic meaning but struggles with exact keyword matches (e.g., specific error codes or product IDs). We use a hybrid approach combining Dense Vectors (Embeddings) with Sparse Vectors (BM25/Keyword search) to get the best of both worlds.
  - *Tradeoff:* Requires a Vector DB that supports hybrid search, and increases the index size.
- **Decision 3: Handling Access Control (Pre-filtering vs Post-filtering)**
  - *Why Pre-filtering:* We store user role/access tags as metadata alongside the vectors. During the similarity search, the DB filters out unauthorized chunks *before* calculating nearest neighbors. 
  - *Tradeoff:* Post-filtering (finding top 10, then removing unauthorized ones) can result in returning 0 chunks if all top 10 were restricted. Pre-filtering avoids this but requires careful metadata syncing.

## Scaling Considerations
- **Ingestion Bottlenecks:** Document parsing (especially PDFs) and embedding generation are CPU-heavy. The ingestion pipeline should be decoupled using a message queue (RabbitMQ/Kafka) so worker nodes can scale horizontally during large bulk uploads.
- **LLM Rate Limits:** Since the generation step relies on external APIs (OpenAI), we must implement rate limiting and retry logic with exponential backoff (potentially integrating with an internal AI API Gateway).

## What I'd Do Differently
Currently, standard RAG struggles with cross-document reasoning (e.g., "Summarize the differences between Doc A and Doc B"). I would explore incorporating a Graph Database (Knowledge Graph RAG) to explicitly map relationships between entities, providing much richer context to the LLM than pure vector similarity.
