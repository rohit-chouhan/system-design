# Offline-First Mobile Sync Architecture

## Problem Statement
Design an offline-first mobile application (using **React Native** or **Flutter**) for field workers who frequently lose internet connectivity. The app must allow users to read, create, and edit data entirely offline (e.g., inspection reports, inventory logs), and automatically sync those changes to the cloud when a reliable connection is restored, without losing data or causing critical conflicts.

## Requirements
- **Functional requirements:**
  - Full read/write capabilities while entirely disconnected from the network.
  - Automatic background synchronization when the network state changes.
  - Graceful conflict resolution if the same record is edited on multiple devices.
- **Non-functional requirements:**
  - Instant UI response times (Optimistic UI).
  - Battery and bandwidth efficient syncing.
  - Data consistency between local storage and the remote database.

## High-Level Architecture
```text
[ Mobile App (React Native / Flutter) ]
        |                   |
 [ Optimistic UI ]     [ Sync Engine / Background Tasks ]
        |                   |
 [ Local Database (SQLite / WatermelonDB) ]
                            |
                     (Network Boundary)
                            |
 [ Node.js / Express.js Sync API ]
                            |
 [ Primary Database (PostgreSQL / Firebase) ]
```
1. **Local Writes:** User saves an entry. The app writes immediately to the local **SQLite** database and updates the UI instantly (Optimistic UI).
2. **Action Queue:** The mutation is appended to a local sync queue table (e.g., `_sync_operations`) marking the record as `is_dirty = true`.
3. **Network Listener:** When the OS detects a stable connection, the background Sync Engine fires up.
4. **Push/Pull:** 
   - *Push:* The app sends all dirty records to the **Node.js API**.
   - *Pull:* The app requests all server changes that occurred since its last successful sync timestamp.
5. **Reconciliation:** The server and client resolve any conflicts, update the primary **PostgreSQL/Firebase** DB, and the client marks the records as synced (`is_dirty = false`).

## Key Design Decisions & Tradeoffs
- **Decision 1: Local Storage Choice (AsyncStorage vs SQLite)**
  - *Why SQLite:* Key-value stores like AsyncStorage or SharedPreferences are terrible for querying and relationships. We use SQLite (via tools like WatermelonDB or drift for Flutter) to mirror the relational structure of the backend, allowing complex offline queries.
  - *Tradeoff:* Adds complexity to the mobile app bundle and requires writing local database migrations.
- **Decision 2: Conflict Resolution Strategy (Server-Wins vs CRDTs)**
  - *Why Last-Write-Wins (LWW) with Server Truth:* For a standard enterprise app, implementing complex CRDTs (Conflict-free Replicated Data Types) is often overkill. We use a simpler LWW approach based on server-side timestamps. If User A and User B edit the same row offline, the server accepts the last one to sync, but we maintain an audit log of previous states just in case.
  - *Tradeoff:* True simultaneous edits might overwrite each other. For hyper-collaborative apps, CRDTs would be necessary.
- **Decision 3: Handling IDs (Client-Generated vs Server-Generated)**
  - *Why Client-Generated UUIDs:* If a user creates a record offline, it needs an ID immediately for foreign keys (e.g., adding photos to a new report). We generate UUIDv4 on the mobile client.
  - *Tradeoff:* UUIDs take up more space in the database and are slightly slower to index than sequential integers, but they guarantee no collisions when syncing.

## Scaling Considerations
- When thousands of devices come back online simultaneously (e.g., at the end of a shift), it causes a "thundering herd" problem. The **Node.js API** must be behind a load balancer, and sync requests should be placed into a message queue to protect the primary database from spiking CPU usage.

## What I'd Do Differently
Currently, pushing massive offline payloads (like a report with 10 high-res photos) can fail mid-upload on spotty 3G networks. I would implement chunked uploads for media files with resumable upload endpoints in Node.js, ensuring that a dropped connection doesn't force the app to restart a 50MB upload from scratch.
