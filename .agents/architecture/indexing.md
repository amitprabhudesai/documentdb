# Indexing subsystem architecture

See the [architecture reference](../arch.md#subsystem-architecture) for DDL and DML context and the [operating policy](../instructions.md) for contribution guidance.

**Partial draft for maintainer review.** This document describes the indexing layers, their responsibilities, and the contracts between them. Source links own the detailed schemas, structures, options, and algorithms. Untraced areas remain explicitly outlined. A regular `{ a: 1 }` index is the running example.

## Layered architecture

The Indexing subsystem maintains separate logical index definition and the persisted metadata and physical realization for that index:

| Layer | Responsibility | Main representation or boundary |
| --- | --- | --- |
| Protocol and command entry | Accept an index-management request and expose its result/completion to the client. | Gateway processor and extension SQL API. |
| Command/model | Interpret the request, resolve effective options, and supply the index definition used for creation. | `CreateIndexesArg` and `IndexDef`. |
| Catalog metadata mapping | Map an index definition to durable metadata, retrieve it, and reconstruct external specifications. | `IndexSpec` and metadata accessors. |
| Logical data model | Persist index identity, specification, and creation validity. | `documentdb_api_catalog.collection_indexes`. |
| PostgreSQL index integration and BSON semantics | Bind an index to an access method/operator class and translate documents and predicates into compatible terms. | PostgreSQL DDL, operator-class options, and callbacks. |
| Physical index storage | Organize and maintain the physical index, associate terms with document tuples, and support scans. | Extended RUM access method and on-disk index structures. |

Within the indexing subsystem in the extension, these responsibilities form three architectural components:

```mermaid
flowchart TB
    command["Command/model layer<br/> - Index commands<br/> - command data model"]
    catalog["Catalog layer<br/> - Metadata mapping<br/> - logical data model"]
    physical["Physical layer<br/> - PostgreSQL index integration<br/> - BSON semantics<br/> - RUM storage"]
    command --> catalog
    command --> physical
```

- The **command/model component** maps to [index command handling and DDL generation](../../pg_documentdb/src/commands/create_indexes.c), [build orchestration](../../pg_documentdb/src/commands/create_indexes_background.c), and [the command data model](../../pg_documentdb/include/commands/create_indexes.h).
- The **catalog component** maps to [metadata accessors](../../pg_documentdb/src/metadata/index.c), [catalog-facing types](../../pg_documentdb/include/metadata/index.h), and [the persisted schema](../../pg_documentdb/sql/schema/collection_indexes_metadata--0.10-0.sql).
- The **physical component** encompasses [operator-class integration and BSON semantics](../../pg_documentdb/src/opclass/) and [Extended RUM storage](../../pg_documentdb_extended_rum/).

The arrows express architectural dependencies, not build sequencing or strict source-directory boundaries. `IndexSpec` bridges the command data model and durable catalog; PostgreSQL DDL binds the physical index to its access method and operator-class configuration. The catalog-assigned index identity connects these two execution paths.

Creating an index requires coordinating both paths: validating the definition, registering metadata, building the physical index, and recording completion or cleaning up after failure. [Index-creation orchestration](#index-creation-orchestration) owns this cross-layer control flow rather than forming another layer. The sections below follow creation and deletion, then write-side maintenance and query-side utilization of an existing index.

## Create indexes

### Wire-protocol entry point

The [gateway request processor](../../pg_documentdb_gw/documentdb_gateway_core/src/processor/process.rs) dispatches index-creation requests to [the indexing processor](../../pg_documentdb_gw/documentdb_gateway_core/src/processor/indexing.rs). The [PostgreSQL data client](../../pg_documentdb_gw/documentdb_gateway_core/src/postgres/documentdb_data_client.rs) submits the database name and BSON command through the [query catalog](../../pg_documentdb_gw/documentdb_gateway_core/src/postgres/query_catalog.rs) to `documentdb_api.create_indexes_background(...)`.

The [extension SQL declaration](../../pg_documentdb/sql/udfs/index_mgmt/create_index_background--latest.sql) binds that entry point to `command_create_indexes_background()` in [the backend command implementation](../../pg_documentdb/src/commands/create_indexes_background.c). The backend routes submission to the metadata coordinator, executing locally through SPI or through the routing hook as appropriate. Wire framing, authentication, and the full distributed execution model are outside this trace.

**Submission and completion are separate contracts.** Submission returns a command response, success indication, and a BSON completion handle when waiting is needed. The gateway owns completion polling through the status API, whose result distinguishes success from completion. These are positional SQL/gateway contracts; the SQL declarations and gateway consumers above are their authoritative definitions.

An empty handle requires no polling. Otherwise, a successful completed poll releases the original command response; failed submission or polling is propagated through the gateway's error mapping. The wait honors the gateway's elapsed-time check, but ending that wait does not by itself establish cancellation of the underlying build. This separates client waiting from backend build ownership.

### Command parsing and validation

MongoDB's [Index Management specification](https://github.com/mongodb/specifications/blob/master/source/index-management/index-management.md) provides the external driver-facing model. It separates an index's key pattern/options from operation-wide creation options; the driver assembles per-index definitions into the command's `indexes` array. The reference is licensed under [CC BY-NC-SA 3.0 US](https://github.com/mongodb/specifications/blob/master/LICENSE.md). It is not a description of DocumentDB internals or evidence of complete compatibility; the architecture here is independently described from DocumentDB's implementation.

Within the backend, [command parsing](../../pg_documentdb/src/commands/create_indexes.c) separates the command envelope from individual definitions. `ParseCreateIndexesArg()` establishes request-level context; `GetIndexesDefList()` produces the per-index definitions in the command data model declared in [create_indexes.h](../../pg_documentdb/include/commands/create_indexes.h). This boundary keeps operation controls separate from the properties of one index.

`IndexDef` contains the interpreted definition used by creation, not merely the incoming BSON. Its key model preserves compound-key order and index kind; effective settings depend on defaults, explicit requests, configuration, and index eligibility. Some inputs have both BSON and derived forms because their consumers differ: a partial predicate must remain representable in catalog metadata while also being usable in PostgreSQL DDL. The header and parser own the full attribute and option inventories.

Validation is not confined to deserialization. It also depends on index-kind compatibility and, for some options, whether an equivalent index already exists. An accepted or ignored wire field does not necessarily enable a capability: for example, the per-index `background` field does not select DocumentDB's scheduling mechanism. Complete validation and compatibility coverage remain to be traced.

### Index-creation orchestration

In the normal queued background-build branch, [the backend orchestrator](../../pg_documentdb/src/commands/create_indexes_background.c) persists an initially invalid catalog entry, then uses its index identity to connect the physical command with the build request. Successful completion marks the entry valid. A newly created collection can take an inline-build branch, so queue submission is not the universal execution path.

The [catalog mapping](#index-catalog-and-metadata) and physical DDL are two consumers of the parsed model. DDL generation does not require reading the just-persisted specification back out of the catalog. Catalog updates, queue execution, and physical index operations have distinct responsibilities; removing a catalog row alone is not a physical index drop.

The remaining orchestration outline is:

#### Existing-index handling

Conflict detection, semantic equivalence, and idempotent creation.

#### Build modes, execution, and transaction boundaries

Inline versus queued execution, worker ownership, and transaction/concurrency boundaries.

#### Failure handling and cleanup ownership

Failure reporting, retries, cancellation, and reconciliation of catalog and physical state.

### PostgreSQL DDL construction

`CreatePostgresIndexCreationCmd()` and `GenerateIndexExprStr()` in [create_indexes.c](../../pg_documentdb/src/commands/create_indexes.c) lower the command data model into a PostgreSQL index definition. The key boundary is the selected indexed input, access method, operator class, and options; together they configure subsequent builds, writes, and reads.

The [operator-class binding](#access-method-and-operator-class-binding) below describes that shared contract. A complete statement-level trace and the unique, sparse, partial, wildcard, and specialized-index variants remain an outline.

## Drop indexes

**Outline:** command entry and validation, logical index selection, physical removal, catalog cleanup, and failure/concurrency boundaries. Creation's lifecycle must not be assumed to describe deletion without tracing it.

## Shared foundations

### Index catalog and metadata

`documentdb_api_catalog.collection_indexes` is the durable logical registry, not the physical document-index contents. The schema name is set by `API_CATALOG_SCHEMA_NAME` in the [extension Makefile](../../pg_documentdb/Makefile). Its [SQL definition](../../pg_documentdb/sql/schema/collection_indexes_metadata--0.10-0.sql) and [subsequent schema extension](../../pg_documentdb/sql/schema/collection_indexes_metadata--0.23-0.sql) own the persisted schema and constraints. The registry connects a collection and logical index identity to a specification and creation-validity state. The logical ID, user-visible name, and PostgreSQL relation identity are separate concepts.

[`IndexSpec`](../../pg_documentdb/include/metadata/index.h) is the catalog metadata representation in C. Together with [metadata/index.c](../../pg_documentdb/src/metadata/index.c), it forms a small **data-mapping layer**: explicit converters bridge C values and SQL composite/domain values, accessors manage persistence and lookup, and serializers reconstruct BSON for listing or replay. This is roughly ORM-like in purpose, but not a full ORM: the useful analogy is the representation/persistence boundary, not automatic object tracking or automatic physical-index generation.

`MakeIndexSpecForIndexDef()` in [the command implementation](../../pg_documentdb/src/commands/create_indexes.c) projects the command data model into that catalog representation. This preserves the distinction between the model used to execute a command and the definition retained for future administration. SQL schema, C mappings, specification comparison, and serialization must agree; the source comments identify their synchronization boundary. The original schema file alone is not the full evolved definition.

Creation validity, active-build state, and queue status answer different questions. An invalid catalog entry does not prove that a build is active, and catalog readers intentionally differ in whether they include building indexes. Likewise, specification equivalence is semantic rather than raw BSON equality, and listing output is reconstructed rather than a verbatim copy of the original request. The metadata accessors own those policies; their complete lifecycle implications remain part of the orchestration trace.

### Access method and operator-class binding

PostgreSQL separates physical index machinery from BSON semantics. The **access method** manages index storage and traversal; the **operator class** supplies extraction, comparison, and matching semantics for the indexed values. For the regular `{ a: 1 }` example, the indexed input is the full BSON `document` column. Configured path selection belongs to the operator class, not a per-row SQL expression that extracts `a` first.

For illustration, a regular non-unique `{ a: 1 }` index using composite configuration and the usual term-size budget can be represented by this PostgreSQL statement (with illustrative collection and index IDs):

```sql
CREATE INDEX documents_rum_index_8702
ON documentdb_data.documents_8701
USING documentdb_rum (
    document documentdb_api_internal.bson_rum_composite_path_ops(
        pathspec='[ "a" ]',
        tl=2691
    )
);
```

Here `document` is the indexed BSON input, `documentdb_rum` selects the access method, and the operator class configures extraction for path `a` with a term-size budget. This is one configuration, not a universal DDL template; effective settings and eligibility determine the actual binding.

The [composite](../../pg_documentdb/sql/schema/composite_path_operator_class--0.103-0.sql) and [single-path](../../pg_documentdb/sql/schema/single_path_operator_class--0.10-0.sql) declarations define the PostgreSQL contract; their [SQL-to-C bindings](../../pg_documentdb/sql/udfs/rum/composite_path_operator_functions--0.110-0.sql) connect that contract to the implementation. Operator strategies and support-function slots are separate interfaces: strategies identify query operations, while support slots identify callbacks. In particular, support slot 2 is the document-extraction boundary used below.

Operator-class options are persistent index configuration, consumed by callbacks during later operations. They encode path ordering and relevant representation choices such as collation, truncation, and metadata tracking. Their [registration and interpretation](../../pg_documentdb/src/opclass/bson_gin_composite_entrypoint.c) must agree with the command generator; registration alone does not establish access-method capability.

A one-field user index does not necessarily select the single-path operator class: the regular example can use composite machinery configured for one path. Composite and single-path extraction share infrastructure but are not semantic aliases. Selection depends on effective settings and eligibility, not just path count. Also keep the ordinary `bson_rum_*` identities separate from the [Extended RUM catalog identities](../../pg_documentdb_extended_rum/documentdb_rum_sql_defines.sql); their [support-function extension](../../pg_documentdb_extended_rum/sql/documentdb_extended_rum--0.109-0--0.110-0.sql) illustrates that physical capabilities can extend the binding.

### Term representation and metadata

An index term is a serialized search key, not a document or a document tuple identifier. The [term representation implementation](../../pg_documentdb/src/opclass/gin_index_term.c) owns its encoding. The access method associates terms with tuples and organizes the physical index; the operator class determines what those terms mean.

Document extraction and query matching must agree on path/component order, BSON type distinctions, ordering/collation, missing values, and any information lost through truncation. Decoded BSON in regression expectations is an inspection view, not an on-disk byte-layout specification. Multikey/truncation bookkeeping can be carried as special terms or, with compatible capabilities, access-method metadata; this internal state is distinct from the logical index catalog.

## Write-path index maintenance

This flow applies an existing index's configuration to documents being indexed. Initial index population reuses the same extraction machinery; BSON-to-term generation is not exclusively a DDL or DML concern.

### Existing index specification and options

The write-side extraction callback consumes installed operator-class options. It does not reinterpret a `createIndexes` command for every document. The complete write dispatch and maintenance lifecycle remain to be traced.

### BSON-to-term generation

The production callback and test helper converge on the same core in [bson_gin_composite_entrypoint.c](../../pg_documentdb/src/opclass/bson_gin_composite_entrypoint.c):

```text
Operator-class support slot 2
  -> SQL function -> C gin_bson_composite_path_extract_value()
                      reads installed operator-class options
                         |
                         v
                  GenerateCompositeTermsCore()
                         ^
                         |
SQL test helper -> gin_bson_get_composite_path_generated_terms()
                    constructs options from test arguments
                    decodes returned terms into readable BSON
```

The core traverses configured paths and produces value terms plus the bookkeeping required by the chosen mode. Multiple paths form ordered compound keys; arrays can expand a document into multiple terms. Missing-path handling, array correlation, and truncation are semantic choices, not merely serialization details. Missing values are not interchangeable with literal nulls, and truncated matching terms do not alone prove exact document equality.

Traversal and encoding responsibilities are split between [the shared BSON traversal core](../../pg_documentdb/src/opclass/bson_gin_core.c), the composite implementation above, and [term serialization/comparison](../../pg_documentdb/src/opclass/gin_index_term.c). Metadata-based bookkeeping is a negotiated capability: extraction needs compatible access-method support, not just an enabled option.

The [SQL regression scenarios](../../pg_documentdb/src/test/regress/sql/bson_composite_index_tests_insert_terms.sql) and [checked-in term expectations](../../pg_documentdb/src/test/regress/expected/bson_composite_index_tests_insert_terms.out) are the detailed behavioral reference for scalar, compound, missing-path, array, truncation, and metadata cases. Those examples belong there rather than being duplicated here.

Sharing the core makes the helper a useful test tap, but not an end-to-end proof. Production uses installed options and access-method context; the helper synthesizes its configuration and decodes results. Core extraction expectations alone do not verify SQL registration, DDL option propagation, physical storage, or query correctness. Integration cases in the suite exercise surrounding behavior separately.

### Writing index entries

**Outline:** handoff of extracted terms to the access method, tuple association, and update/delete maintenance. The [physical-storage layer](#extended-rum-physical-storage) owns the index structures being maintained.

## Query-path index utilization

This is the read-side counterpart to write-side term generation, not part of index-definition DDL. It must consume the same index semantics while preserving document-level predicate correctness. The following areas remain outlines.

### Available indexes, planner eligibility, and index selection

### Predicate pushdown, query extraction, and bounds

### Index scanning, term comparison, consistency checks, and document rechecks

### Compound prefixes, ordering, and fallback conditions

## Extended RUM physical storage

The lowest indexing layer is the **physical index layout on disk** and the access-method operations that maintain and traverse it. It is not the logical `collection_indexes` data model, nor does the decoded term view specify its page layout. [`pg_documentdb_extended_rum/`](../../pg_documentdb_extended_rum/) and [its access-method adapter](../../pg_documentdb_extended_rum/src/documentdb_extended_rum_adapter.c) are the implementation entry points for this layer, shared by builds, writes, and reads.

**Outline only:** the on-disk organization and storage algorithms have not yet been described. The following sections will complete the downward architecture trace without treating BSON extraction as physical storage itself.

### Component boundaries, access-method registration, and RUM core integration

### Index builds and operator-class callback invocation

### Term storage, tuple identifiers, and write maintenance

### Scan execution and operator-class interaction

### Concurrency, WAL, recovery, and resource-manager variants

## Evidence, limitations, and open questions

The described boundaries come from source inspection; regression expectations were inspected, not freshly executed. Inline source links own implementation details and may evolve. This draft is not a runtime conformance claim or an approved normative architecture.

The principal open areas are complete creation/deletion orchestration, transaction and failure lifetimes, write dispatch, query planning/rechecks, and the physical on-disk structures. Keep these unresolved boundaries explicit as the document expands.

### Agent-guidance review checkpoints

As each layer is investigated, review whether verified findings warrant guidance for implementation or code review in [Extended RUM instructions](../documentdb-rum.instructions.md), [shared backend contracts](../documentdb-common.instructions.md), or, where explicitly in scope and supported by implementation evidence, [distribution guidance](../documentdb-distributed.instructions.md). Keep descriptive architecture separate from normative contribution rules; identify candidates for maintainer review rather than automatically promoting inferred behavior into policy.
