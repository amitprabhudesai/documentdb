# DocumentDB architecture reference

**Reference topology** means an illustrative deployment arrangement, not a claim that this repository provisions or supports it end to end. **Open question** identifies incomplete evidence or a design decision for maintainer review. Contribution policies live in [instructions.md](instructions.md), [postgres.instructions.md](postgres.instructions.md), and [gateway.instructions.md](gateway.instructions.md).

## Logical view

This repository supplies a document-database data plane, not a service control plane. The logical view describes client access and database execution; service provisioning, fleet management, and external management servers or reconciliation scripts are outside it.

```
    +--------------------------------+
    | MongoDB-compatible client      |
    +--------------------------------+
                    |
                    | Wire protocol
                    v
+--------------------------------------------------------------------------+
| DocumentDB data plane                                                    |
|                                                                          |
|   +------------------------------------------------------------------+   |
|   | Gateway                                                          |   |
|   +------------------------------------------------------------------+   |
|                   |                                                      |
|                   | SQL / BSON commands and results                      |
|                   v                                                      |
|   +------------------------------------------------------------------+   |
|   | PostgreSQL                                                       |   |
|   |                                                                  |   |
|   |   +----------------------------------------------------------+   |   |
|   |   | Document database extension                              |   |   |
|   |   | BSON, document APIs, queries, and indexing               |   |   |
|   |   +----------------------------------------------------------+   |   |
|   |                                                                  |   |
|   |   +----------------------------------------------------------+   |   |
|   |   | Optional distribution provider                           |   |   |
|   |   | Table distribution and distributed execution             |   |   |
|   |   +----------------------------------------------------------+   |   |
|   |   Planning, execution, transactions, and storage                 |   |
|   +------------------------------------------------------------------+   |
|                                                                          |
+--------------------------------------------------------------------------+
```

Containment places document semantics inside PostgreSQL rather than in a separate database service. The gateway is a logical responsibility, not a prescribed process topology. BSON support, index access methods, gateway crates, and telemetry are implementation details, not additional logical tiers. See the [component map](../AGENTS.md#component-map) for source navigation.

## Azure reference deployment view

### Distributed cluster reference

**Reference topology:** a client discovers a coordinator endpoint through DNS and connects through a load balancer to the coordinator primary. The coordinator's distribution provider routes database work to worker primaries. The coordinator and each worker have a primary/standby pair using synchronous PostgreSQL replication.

```
    +----------------------+                                  +----------------------+
    | Client               |--- endpoint discovery ---------> | DNS                  |
    +----------------------+                                  +----------------------+
                |
                | Wire connection
                v
    +----------------------------------------------+
    | Coordinator endpoint / load balancer         |
    +----------------------------------------------+
                |
                |
                v
+----------------------------------------------------------------------------------------+
| Cluster network                                                                        |
|                                                                                        |
|   +--------------------------------------------------------------------------------+   |
|   | Coordinator                                                                    |   |
|   |   +----------------------------+                +--------------------------+   |   |
|   |   | Primary                    |-- sync repl -->| Standby                  |   |   |
|   |   | Gateway + PostgreSQL       |                | PostgreSQL replica       |   |   |
|   |   +----------------------------+                +--------------------------+   |   |
|   +-----------------|--------------------------------------------------------------+   |
|                     | Distribution-provider routing                                    |
|                     |                                                                  |
|                     v                                                                  |
|   +--------------------------------------------------------------------------------+   |
|   | Worker (repeated per worker)                                                   |   |
|   |   +----------------------------+                +--------------------------+   |   |
|   |   | Primary: PostgreSQL        |-- sync repl -->| Standby: PostgreSQL      |   |   |
|   |   +----------------------------+                +--------------------------+   |   |
|   +--------------------------------------------------------------------------------+   |
+----------------------------------------------------------------------------------------+

    +--------------------------------------------------+
    | Certificate store: cluster endpoint certificates |
    +--------------------------------------------------+
```

In the Azure reference, the deployment is grouped in a resource group, nodes occupy a virtual network, the coordinator endpoint uses an IP/load balancer, and certificates reside in Key Vault. These are deployment dependencies, not additional document-database logical tiers or a control-plane implementation supplied by this repository. Provider-specific DNS names, fixed ports, and management servers/scripts are intentionally omitted.

The reference assumes a distribution provider and externally managed networking, certificates, replication, and failover. It does not establish that the OSS checkout ships the provider, provisions these resources, or implements the availability guarantees. A single-node deployment does not require the worker tier.

## Process/runtime view

### Representative request (happy path)

```mermaid
sequenceDiagram
    participant C as MongoDB-compatible client
    participant G as Gateway
    box PostgreSQL
        participant D as Document database extension
    end

    C->>G: Wire frame and BSON command
    G->>G: Decode, check bounds, establish request context

    alt Authentication request
        G->>D: Authentication lookup / verification via SQL
        D->>D: Perform authentication operation
        D-->>G: Authentication result
        G->>G: Update authentication state
    else Document command
        G->>D: SQL call with BSON command parameters
        D->>D: Plan and execute document operation
        D-->>G: BSON result and continuation, if applicable
        G->>G: Update request / cursor / transaction state
    end

    G-->>C: Framed response
```

### State and failure ownership

**Open questions:** review the complete cursor/session/transaction lifetime model, permitted concurrency across connections, and shutdown guarantees. The initial views identify the implementation owners but do not assert a fully verified state machine.

## Subsystem architecture

The [indexing subsystem architecture](architecture/indexing.md) spans DDL and DML. Its [layered view](architecture/indexing.md#layered-architecture) separates the command/model, catalog mapping, logical data model, BSON semantics, and index access-method implementation. The [shared foundations](architecture/indexing.md#shared-foundations) describe the contracts between these layers, including PostgreSQL's index AM interface; the [RUM access-method architecture](architecture/indexing.md#rum-access-method-architecture) remains an outline covering the implementation responsibilities shared by index builds, writes, and reads.

### DDL

#### Indexing

- [Create indexes](architecture/indexing.md#create-indexes): request-to-model boundaries, submission/completion ownership, and catalog/physical-definition responsibilities; full validation, orchestration, and DDL variants remain outlined.
- [Drop indexes](architecture/indexing.md#drop-indexes): scaffold only.

### DML

#### Write path

[Index maintenance](architecture/indexing.md#write-path-index-maintenance) covers an existing index's configuration, BSON-to-term generation, and writing index entries. Term generation is partially drafted; the remaining write path is an outline.

#### Query path

[Index utilization](architecture/indexing.md#query-path-index-utilization) outlines available-index selection, predicate pushdown, query extraction/bounds, scanning, and document rechecks.

## Keeping this reference accurate

When changing a boundary, host, contract, or lifecycle, update the affected view with implementation links and distinguish implementation evidence from illustrative deployment assumptions. Do not treat source links as proof that later code still behaves identically.
