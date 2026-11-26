# Indexing subsystem architecture

See the [architecture reference](../arch.md#subsystem-architecture) for DDL and DML context and the [operating policy](../instructions.md) for contribution guidance.

**Partial draft:** the index catalog, create-index entry point and command data model, access-method/operator-class binding, term representation, and BSON-to-term generation sections describe implementation evidence for maintainer review. Other sections remain outlines, not assertions of verified behavior. Index definition (DDL), write-path maintenance, and query-path utilization are separate flows that share catalog metadata, operator-class semantics, and physical storage. The running example is a regular `{ a: 1 }` index.

## Shared foundations

### Scope and end-to-end map

#### Subsystem boundaries and responsibilities

#### Request-to-storage flow

#### Terminology and running example

### Access method and operator-class binding

#### Storage responsibilities versus BSON semantics

At this boundary, PostgreSQL DDL has selected an indexed column, an access method, and an operator class. For the running example, the relevant fragment is:

```sql
USING documentdb_rum (
    document documentdb_api_internal.bson_rum_composite_path_ops(
        pathspec='[ "a" ]', tl=2691
    )
)
```

The indexed input is the BSON `document` column, not a SQL expression extracting `a`. The access method supplies index storage and traversal machinery; the operator class supplies the BSON-specific callbacks that extract, compare, and match its keys. An **index term** is a serialized search key returned by extraction, not a whole document or a heap tuple identifier. Associating terms with document tuples belongs to the access-method layer.

The [composite](../../pg_documentdb/sql/schema/composite_path_operator_class--0.103-0.sql) and [single-path](../../pg_documentdb/sql/schema/single_path_operator_class--0.10-0.sql) operator-class templates both declare input type `bson` and `STORAGE bytea`: the indexed column and the stored terms have different representations. The `gin_` prefix on support functions reflects the shared GIN/RUM extensibility vocabulary; it does not mean this statement selects PostgreSQL's `gin` access method.

#### Operator strategies and support-function registration

An operator class registers two different numbered interfaces. `OPERATOR` entries associate query operators with **strategy numbers**; for example, `@=` has strategy 1. `FUNCTION` entries identify **support-function slots**. These number spaces are independent: strategy 1 is not support function 1.

The composite template registers:

| Support slot | Function | Responsibility |
| --- | --- | --- |
| 1 | `gin_bson_compare` | Compare serialized index terms. |
| 2 | `gin_bson_composite_path_extract_value` | Extract terms from an indexed BSON document. |
| 3 | `gin_bson_composite_path_extract_query` | Translate a predicate and its strategy into search entries and matching state. |
| 4 | `gin_bson_composite_path_consistent` | Interpret matches and determine whether a document recheck is needed. |
| 5 | `gin_bson_composite_path_compare_partial` | Compare stored terms against partial/range search entries. |
| 11 | `gin_bson_composite_path_options` | Register operator-class options and their validation/fill callbacks. |

Thus `FUNCTION 2`, on line 29 of the composite template, is the document-extraction binding. The query-side callbacks must interpret the same representation as document extraction; their execution is reserved for the query-side section below.

These versioned templates are not a complete inventory of every installed access method's operator family. In particular, the [Extended RUM upgrade](../../pg_documentdb_extended_rum/sql/documentdb_extended_rum--0.109-0--0.110-0.sql) adds support function 6, `gin_bson_composite_rum_config`, to its composite family. Its [SQL defines](../../pg_documentdb_extended_rum/documentdb_rum_sql_defines.sql) select `bson_extended_rum_*` classes in `documentdb_extended_rum_catalog`; do not conflate those catalog identities with the `bson_rum_*` class in the example.

#### SQL-to-C bindings and operator-class options

The [composite support-function SQL](../../pg_documentdb/sql/udfs/rum/composite_path_operator_functions--0.110-0.sql) connects the registered SQL extraction function to its C symbol:

```sql
CREATE OR REPLACE FUNCTION
    __API_SCHEMA_INTERNAL_V2__.gin_bson_composite_path_extract_value(
        __CORE_SCHEMA__.bson, internal
    )
RETURNS internal
LANGUAGE c
IMMUTABLE PARALLEL SAFE STRICT
AS 'MODULE_PATHNAME', $function$gin_bson_composite_path_extract_value$function$;
```

Schema/module placeholders are resolved when the extension SQL is generated and installed. This declaration binds a SQL function to an entry point; the operator-class declaration separately assigns that SQL function to support slot 2. The [single-path declarations](../../pg_documentdb/sql/udfs/rum/single_path_extensibility_functions--0.10-0.sql) establish the analogous binding.

In [the composite C implementation](../../pg_documentdb/src/opclass/bson_gin_composite_entrypoint.c), `gin_bson_composite_path_options()` registers `BsonGinCompositePathOptions`. `FillCompositePathSpec()` parses `pathspec` into an internal sequence of paths, lengths, and sort directions. Extraction retrieves the resulting options with `PG_GET_OPCLASS_OPTIONS()`; these are configuration attached to the indexed column, not independent per-row SQL expressions.

| Option | Role |
| --- | --- |
| `pathspec` | Ordered path list; strings denote ascending paths, documents such as `{ "b": -1 }` specify descending paths. |
| `tl` | Term-size budget used to derive per-path truncation limits. |
| `cl` | Index collation configuration. |
| `wki`, `wkl` | Wildcard path ordinal and wildcard path-size limit. |
| `rct` | Reduced correlated-term generation mode. |
| `mkp` | Metadata-based tracking of multikey/truncation state. |
| `v` | Options-structure version. |

Availability and effective values also depend on the command generator, access-method capabilities, and feature configuration; registering an option alone does not establish that every access method supports its use.

#### One indexed path versus the single-path operator class

The number of user-specified paths does not select the operator class by itself. In [index creation](../../pg_documentdb/src/commands/create_indexes.c), default resolution and `IsCompositePathIndex()` feed `GenerateIndexExprStr()`, which also checks `canSupportCompositeTerm`. The [current composite default](../../pg_documentdb/src/configs/feature_flag_configs.c) is enabled, although configuration/hooks and index eligibility can change the selection.

Consequently, a regular `{ a: 1 }` can use `bson_rum_composite_path_ops(pathspec='[ "a" ]',tl=2691)`. With composite indexing disabled, the regular single-path branch instead uses `bson_rum_single_path_ops(path='a',tl=2699)` under the usual large-key settings and without a smaller truncation override. The single-path template's PostgreSQL `DEFAULT` declaration does not override the command generator's explicit choice of a composite class.

The extraction implementations are also distinct. `gin_bson_single_path_extract_value()` calls `GenerateSinglePathTermsCore()` in [the shared traversal core](../../pg_documentdb/src/opclass/bson_gin_core.c). The composite entry point calls `GenerateCompositeTermsCore()`, even for one path. They reuse traversal/serialization machinery, but have different array, missing-value, and bookkeeping behavior; they are not interchangeable aliases.

### Term representation and metadata

Keep three representations distinct:

| Representation | Example/owner |
| --- | --- |
| Logical key | The value at `a`, or an ordered tuple of values at `a` and `b`. |
| Decoded test output | BSON such as `{ "$": [1, 2] }`, with explicit BSON numeric types in actual output. |
| Serialized term | A `bytea` containing encoding metadata and value/path data, produced by [gin_index_term.c](../../pg_documentdb/src/opclass/gin_index_term.c). |

`SerializeTermToWriter()` can replace a redundant configured path with `$` or omit it in value-only encoding. `BuildSerializedIndexTerm()` handles encoding metadata, including truncation and descending state, and can select a comparable encoding. `SerializeCompositeBsonIndexTerm()` packs multiple component terms; a single component does not need that composite wrapper. Do not treat the helper's BSON rendering as an on-disk byte-layout specification, or `$` as a required field in user documents.

The representation is shared by document extraction and query matching. Write-side bookkeeping is described under [bookkeeping terms and metadata-based tracking](#bookkeeping-terms-and-metadata-based-tracking).

### Index catalog and metadata

#### Logical registry and index identity

`documentdb_api_catalog.collection_indexes` is the logical registry of document indexes. It stores definitions and creation validity, not index terms, and is distinct from PostgreSQL's physical index catalogs. The owning accessors are in [metadata/index.c](../../pg_documentdb/src/metadata/index.c); the original SQL objects are defined in [collection_indexes_metadata--0.10-0.sql](../../pg_documentdb/sql/schema/collection_indexes_metadata--0.10-0.sql).

| Column | Type | Meaning |
| --- | --- | --- |
| `collection_id` | `bigint` | Identity of the owning collection, corresponding to the collections catalog. |
| `index_id` | `integer` | DocumentDB-assigned index identity and primary key of this table, not a PostgreSQL index OID. |
| `index_spec` | `index_spec_type` | Persisted index definition and options. |
| `index_is_valid` | `boolean` | Whether index creation completed successfully. |

The default index-ID generator normally takes the next value from `collection_indexes_index_id_seq`; a test GUC can supply deterministic IDs. `INVALID_INDEX_ID` is 0. Keep this identity separate from the user-visible `index_name` and physical PostgreSQL relation identity. The [metadata header](../../pg_documentdb/include/metadata/index.h) defines the ordinary physical index-name format as `documents_rum_index_<index_id>`.

The schema also creates lookup indexes on `(collection_id, (index_spec).index_name)` and `(collection_id, (index_spec).index_key)`. These support catalog access; they are not the document indexes described by the rows.

#### Persisted specification and C representations

`index_spec_type` is a domain over the SQL composite `index_spec_type_internal`. The original domain requires a non-null name, key, and positive version; an optional TTL expiry must be nonnegative. The original eight attributes and their C counterparts are:

| SQL attribute | `IndexSpec` field |
| --- | --- |
| `index_name` | `indexName` |
| `index_key` | `indexKeyDocument` |
| `index_pfe` | `indexPFEDocument` |
| `index_wp` | `indexWPDocument` |
| `index_is_sparse` | `indexSparse` |
| `index_is_unique` | `indexUnique` |
| `index_version` | `indexVersion` |
| `index_expire_after_seconds` | `indexExpireAfterSeconds` |

The [0.23 schema extension](../../pg_documentdb/sql/schema/collection_indexes_metadata--0.23-0.sql) appends `cosmos_search_options` and `index_options`, both BSON, corresponding to `cosmosSearchOptions` and `indexOptions`. The original eight-field declaration alone is therefore not the current complete specification. Newer options such as ordered-index selection and collation are persisted in the general `index_options` document. `indexVersion` carries the index specification's `v` value; it should not be read as the operator-class term-encoding version.

The [C header](../../pg_documentdb/include/metadata/index.h) separates `IndexSpec`, the persisted definition's representation, from `IndexDetails`, which adds collection/index IDs and lifecycle fields. The parsed command's `IndexDef` is a separate representation: `MakeIndexSpecForIndexDef()` in [create_indexes.c](../../pg_documentdb/src/commands/create_indexes.c) selects the persisted fields and constructs the options BSON.

`IndexSpecGetDatum()` and `DatumGetIndexSpec()` explicitly marshal SQL attributes by position; the C struct is not a memory-layout copy of the SQL composite. SQL nulls for sparse/unique options map to `BoolIndexOption_Undefined`, preserving absence separately from explicit false and true. `DatumGetIndexSpec()` also checks attribute availability before reading the tenth field, retaining a missing-options fallback for the upgrade case covered by that code.

The synchronization boundary therefore includes the SQL composite/domain, `IndexSpec`, both Datum converters, copying, option equivalence, command-to-spec conversion, and BSON serialization. The schema/header comments identify these related owners; changing only one representation would not establish a consistent metadata contract.

#### Registration, validity, and catalog readers

`RecordCollectionIndex()` inserts `(collection_id, index_spec, index_is_valid)` and returns the generated `index_id`. In the normal queued background-build branch of [create_indexes_background.c](../../pg_documentdb/src/commands/create_indexes_background.c), that ID connects catalog registration to physical DDL and the build request:

```text
Parsed IndexDef
  -> MakeIndexSpecForIndexDef() -> IndexSpec
     -> RecordCollectionIndex() / IndexSpecGetDatum()
        -> collection_indexes row, initially invalid; returns index_id
  -> CreatePostgresIndexCreationCmd(..., IndexDef, index_id, ...)
     -> generated DDL and queued build request using that index_id
```

DDL generation uses the parsed `IndexDef`; this branch does not read the just-inserted specification back out to construct the statement. A newly created collection can take an inline-build branch instead, so the diagram is not a universal scheduling sequence.

Background completion uses `MarkIndexAsValid()`; the general metadata accessor `MarkIndexesAsValid()` updates a list of IDs. `DeleteCollectionIndexRecord()` and `DeleteAllCollectionIndexRecords()` remove registry rows; those accessors alone are not physical index-drop operations.

An invalid row does **not** prove a build is active: it can represent an in-progress build or an unsuccessful creation whose metadata remains. Build-in-progress state is queried separately through `index_build_is_in_progress(index_id)`. For example, `CollectionIdGetIndexes()` includes valid or actively building indexes, whereas `CollectionIdGetValidIndexes()` and `IndexNameGetReadyIndexDetails()` filter on `index_is_valid`. Index-ID lookup helpers can retrieve a row independently of that validity filter. Queue execution status is another representation, managed by the index-queue accessors in `metadata/index.c`, not an extra column in `collection_indexes`.

#### Serialization and specification equivalence

`IndexSpecAsBson()` and the SQL entry point `index_spec_as_bson()` use `SerializeIndexSpec()`. Serialization reconstructs BSON either for index-listing output or for replaying a creation specification; it is not a verbatim dump of the SQL composite or original request. Listing mode can rewrite text-index keys and present selected internal options under `storageEngine`.

`IndexSpecOptionsAreEquivalent()` supplies semantic comparison for catalog matching, including `FindIndexWithSpecOptions()`. It is not a bytewise comparison of the composite: for example, it intentionally does not compare `v` and treats absent and explicit-false sparse/unique options alike. Detailed conflict/idempotency decisions belong to [existing-index handling](#existing-index-handling), rather than being inferred from names or raw BSON equality alone. This catalog description is based on source inspection, not a fresh database test.

## Create indexes

This flow follows `createIndexes` from the wire-protocol entry point down to PostgreSQL DDL. The entry-point handoff, completion polling, command data model, and parsing handoff are described below; the complete validation and build-orchestration flows remain to be traced. Initial index population uses the [term-generation machinery](#bson-to-term-generation) also used for ongoing writes; the [physical storage layer](#extended-rum-physical-storage) is shared by builds, writes, and reads.

### Wire-protocol entry point

#### Command dispatch and request context

This trace starts with an already classified request in [the request processor](../../pg_documentdb_gw/documentdb_gateway_core/src/processor/process.rs). Wire framing, decoding, and authentication precede this boundary and are outside this slice. Both `RequestType::CreateIndex` and `RequestType::CreateIndexes` dispatch to `process_create_indexes()` in [processor/indexing.rs](../../pg_documentdb_gw/documentdb_gateway_core/src/processor/indexing.rs).

```text
RequestType::CreateIndex | RequestType::CreateIndexes
  -> process_create_indexes()
     -> PgDataClient::execute_create_indexes()
        -> query_catalog.create_indexes_background()
           -> SELECT * FROM documentdb_api.create_indexes_background($1, $2)
              -> C: command_create_indexes_background()
                 -> ReindexOrCreateCommandCore()
                    -> create_indexes_background_internal(...)
```

#### Gateway-to-backend handoff

In [documentdb_data_client.rs](../../pg_documentdb_gw/documentdb_gateway_core/src/postgres/documentdb_data_client.rs), `execute_create_indexes()` calls `run_db_bson_rows()`. That helper takes the database name and BSON command from the request context and passes them as query parameters. The gateway does not construct physical PostgreSQL index DDL at this boundary. The default [query catalog](../../pg_documentdb_gw/documentdb_gateway_core/src/postgres/query_catalog.rs) supplies:

```sql
SELECT * FROM documentdb_api.create_indexes_background($1, $2)
```

The [SQL declaration](../../pg_documentdb/sql/udfs/index_mgmt/create_index_background--latest.sql) defines `__API_SCHEMA_V2__.create_indexes_background(text, bson)` as a `LANGUAGE C`, `VOLATILE` function bound through `MODULE_PATHNAME` to `command_create_indexes_background`. Its record result is a positional contract with the gateway:

| Zero-based position | OUT column | Type | Purpose |
| --- | --- | --- | --- |
| 0 | `retval` | `bson` | Command response document. |
| 1 | `ok` | `boolean` | Success indicator for the submission/command. |
| 2 | `requests` | `bson` | Internal request details used to check completion. |

In [create_indexes_background.c](../../pg_documentdb/src/commands/create_indexes_background.c), `command_create_indexes_background()` constructs a call to `create_indexes_background_internal()` in the internal API schema, passing the database name and BSON index specification. `ReindexOrCreateCommandCore()` rejects read-only execution and delegates that call to `RunIndexCommandOnMetadataCoordinator()`. The latter executes through SPI when already on the metadata coordinator, or uses the metadata-coordinator routing hook otherwise.

On return, the common wrapper separates the internal `indexRequest` details from the command response. `ComposeBuildIndexResponse()` packages the response, success flag, and request-details document in the three-column order above. Parsing, catalog registration, queueing, and worker execution beneath the internal submission function are reserved for the orchestration sections below.

#### Response and error propagation

**Submission and completion are separate interactions.** Despite the SQL comment describing submission and waiting together, neither `command_create_indexes_background()` nor `ReindexOrCreateCommandCore()` contains the completion-polling loop. For this gateway path, `process_create_indexes()` interprets the returned row and `wait_for_index()` owns polling:

```text
submission result
  ok=false -> parse and map the returned index error
  ok=true  -> read requests from column 2
                empty document -> return original command response
                requests present -> poll check_build_index_status(requests)
                                      ok=false -> mapped error
                                      complete=false -> continue polling
                                      complete=true -> return original response
```

The method named `get_index_build_id()` reads column 2 as a BSON document; this is the request-details document, not a scalar identifier. `execute_wait_for_index()` passes it to the second catalog query:

```sql
SELECT * FROM documentdb_api_internal.check_build_index_status($1)
```

Its [SQL result contract](../../pg_documentdb/sql/udfs/index_mgmt/create_index_background--latest.sql) is `(retval bson, ok boolean, complete boolean)`. The C implementation routes the status check to `check_build_index_status_internal()` and packages those columns through `ComposeCheckIndexStatusResponse()`.

The gateway propagates SQL execution errors and rejects empty result sets. For returned `ok=false` results, `parse_create_index_error()` extracts the nested `raw` response's error code/message and maps them through the gateway's PostgreSQL error conversion. For a successful completed poll, it returns the original submission response, not the status document.

`wait_for_index()` polls at the configured `index_build_sleep_milli_secs()` interval and checks elapsed `maxTimeMS` after an incomplete successful poll. A timeout ends this wait with an error; this code path alone does not establish that the underlying build has been cancelled. The entry-point ownership boundary is therefore: the extension routes submission and returns its response plus completion handle; the gateway interprets that result and waits for completion. These statements are based on source inspection, not a fresh runtime test.

### Command parsing and validation

#### External specification and command model

MongoDB's [Index Management specification](https://github.com/mongodb/specifications/blob/master/source/index-management/index-management.md) is a driver-facing reference for creating, dropping, and listing indexes, not a specification of DocumentDB's internal architecture. Its [license](https://github.com/mongodb/specifications/blob/master/LICENSE.md) is Attribution-NonCommercial-ShareAlike 3.0 United States, not SSPL. The correspondence below is independently described from DocumentDB's implementation; it does not reproduce the external interfaces or assert full compatibility with that specification.

For creation, the useful distinction is between one index's **key pattern and index options** (`IndexModel`/`IndexOptions` in the driver model) and **operation-wide options** (`CreateIndexOptions`/`CreateIndexesOptions`). The driver assembles per-index definitions into the command's `indexes` array. The wire document does not nest each index's settings inside an `options` member, and the driver's `keys` property becomes the wire field `key`.

For the running `{ a: 1 }` example, a command document is:

```json
{
  "createIndexes": "events",
  "indexes": [
    { "key": { "a": 1 }, "name": "a_1" }
  ]
}
```

The database is supplied through the [request context and SQL parameters](#command-dispatch-and-request-context). The external driver model provides default-name generation; in contrast, DocumentDB's per-index parser requires the wire-level `name`. Thus omitting a name from a driver call is not equivalent to omitting it from this BSON command. Operation-wide settings such as `maxTimeMS` and `commitQuorum` are conceptually separate from the per-index definition; their presence in the external model does not establish support in DocumentDB. In particular, the [gateway's wait-timeout handling](#response-and-error-propagation) is outside the C index-definition structure.

#### Index specifications and parsed representation

The structures are declared in [commands/create_indexes.h](../../pg_documentdb/include/commands/create_indexes.h), with parsing and conversion in [commands/create_indexes.c](../../pg_documentdb/src/commands/create_indexes.c):

```text
BSON createIndexes command
  -> ParseCreateIndexesArg() -> CreateIndexesArg
       collectionName + BSON indexesValue + command-control flags
  -> GetIndexesDefList(indexesValue, ...)
       -> ParseIndexDefDocument() -> ParseIndexDefDocumentInternal()
            -> IndexDef per indexes[] document
                 key -> IndexDefKey -> ordered IndexDefKeyPath list
                 parsed predicates/projections + retained BSON + effective options
  -> MakeIndexSpecForIndexDef() -> persisted IndexSpec
  -> CreatePostgresIndexCreationCmd(..., IndexDef, ...) -> physical DDL
```

The last two arrows are consumers of `IndexDef`, not a claim that physical DDL is reconstructed from `IndexSpec`. The [catalog registration trace](#registration-validity-and-catalog-readers) describes their connection through `index_id`.

`CreateIndexesArg` represents the command envelope: `collectionName`, the still-BSON `indexesValue`, and `ignoreUnknownIndexOptions`, `blocking`, and `skipWaitForIndex`. `ParseCreateIndexesArg()` validates the envelope, including the collection name and a present, nonempty index array; `GetIndexesDefList()` checks that each element is a document and returns a separate `List` of parsed `IndexDef` objects. `indexesValue` itself is not that parsed list.

`IndexDefKey` summarizes the key pattern: index-kind flags, wildcard and `_id` identity, descending-key presence, composite-term eligibility, and the path list. Each `IndexDefKeyPath` carries a `path`, `MongoIndexKind`, wildcard flag, and `sortDirection`. For `{ a: 1 }`, the list contains one regular, non-wildcard path `a` with direction `1`. `ParseIndexDefKeyDocument()` walks keys in BSON order, preserving compound-key order; specialized text and whole-document wildcard forms also use dedicated state rather than a plain list of regular paths.

The principal per-index correspondences are:

| Wire field(s) | Parsed `IndexDef` representation | Persisted representation |
| --- | --- | --- |
| `name`, `v` | `name`, `version` | `IndexSpec.indexName`, `indexVersion`. |
| `key` | `key` (`IndexDefKey`) plus `keyDocument` BSON | `indexKeyDocument`. |
| `unique`, `sparse` | `unique`, `sparse` (`BoolIndexOption`) | `indexUnique`, `indexSparse`. |
| `expireAfterSeconds` | Nullable `int *expireAfterSeconds` | `indexExpireAfterSeconds`. |
| `partialFilterExpression` | `partialFilterExprDocument` BSON plus parsed PostgreSQL `Expr *partialFilterExpr` | `indexPFEDocument`. |
| `wildcardProjection` | Parsed `wildcardProjectionTree` plus normalized `wildcardProjectionDocument` BSON | `indexWPDocument`. |
| `collation` | `collationSpec` BSON value plus derived `collationString` | `indexOptions.collation`. |
| `default_language`, `language_override`, `weights` | `defaultLanguage`, `languageOverride`, `weightsDocument` | Corresponding fields in `indexOptions`. |
| `textIndexVersion` | `textIndexVersion`, also used by later validation | No direct field copied by `MakeIndexSpecForIndexDef()`. |
| `2dsphereIndexVersion`, `bits`, `min`, `max`, geo-level options | Dedicated version, precision, bound, and level fields | Selected fields in `indexOptions`. |
| `storageEngine` custom options | Recognized settings such as `enableLargeIndexKeys` and `enableCompositeTerm`; optional `amIndexOptions`/`indexDelegateAM` delegation | Selected effective settings in `indexOptions`, not an opaque copy of `storageEngine`. |
| `cosmosSearchOptions` (DocumentDB extension) | Parsed `CosmosSearchOptions` retaining `searchOptionsDoc` | `cosmosSearchOptions`. |

The BSON and parsed forms serve different consumers. For example, DDL generation needs a parsed partial predicate while the catalog retains its BSON definition; wildcard projection needs a traversal tree and a normalized persisted document. `IndexDef` is therefore neither a wire-document copy nor the [persistent SQL composite](#persisted-specification-and-c-representations). It additionally carries execution/implementation choices such as per-index `blocking`, `buildAsUnique`, reduced wildcard terms, and access-method delegation.

The result model is separate again: `CreateIndexesResult` carries status, before/after counts, collection-creation information, a note, error details, and an optional `SubmittedIndexRequests` containing index IDs and a command type. `MakeCreateIndexesMsg()` serializes the command result; submission/completion handles are interpreted at the [gateway/SQL boundary](#gateway-to-backend-handoff). This internal result is not the driver's iterable of created index names.

#### Defaults and effective options

`ParseIndexDefDocumentInternal()` starts from a zero-initialized `IndexDef` and defaults `version` to `2` and `textIndexVersion` to `2`. Omitted sparse/unique settings remain `BoolIndexOption_Undefined`, rather than explicit false. Missing TTL expiry remains a null pointer. Required `key` and `name` fields are validated independently of these defaults.

Composite selection is a further effective-option step, not a property implied by the driver's key document. `enableCompositeTerm` uses `CustomIndexOption` to distinguish unspecified, explicit false, system-default true, and explicit true. Defaults and key-kind eligibility feed `canSupportCompositeTerm` and the [operator-class choice](#one-indexed-path-versus-the-single-path-operator-class). Collation likewise has both an explicit BSON form and derived comparison state; the parser can inherit a supplied collection default when the index has no explicit collation and is not the built-in `_id` index. Feature flags and index-kind compatibility checks still apply.

#### Supported combinations and validation boundaries

This mapping is not a support matrix. For example, the per-index `background` field is ignored; it does not select DocumentDB's queueing mechanism or the command's `blocking` flag. `hidden: true` is rejected, whereas `hidden: false` is accepted without creating hidden-index state. Unrecognized index options normally error unless `ignoreUnknownIndexOptions` is enabled. The command parser's common-field branch labels `writeConcern`, `commitQuorum`, and `comment` as ignored/TODO rather than implementing their semantics there.

Validation also spans phases: partial predicates are parsed with the effective collation, TTL and wildcard combinations are checked, and `textIndexVersion` support is deliberately validated later so an equivalent existing index can be treated as a no-op. Full conflict handling, specialized-index restrictions, and feature-dependent compatibility remain to be traced. These descriptions are source-derived, not runtime conformance-test results.

### Index-creation orchestration

#### Catalog metadata and index identity

The [shared catalog model](#index-catalog-and-metadata) describes the persisted specification, generated index ID, and validity/read APIs. The queued background branch records an initially invalid row before constructing DDL and queueing the build with that ID; inline creation and full transaction/cleanup behavior require the remaining orchestration trace.

#### Existing-index handling

#### Build modes, execution, and transaction boundaries

#### Failure handling and cleanup ownership

### PostgreSQL DDL construction

#### Statement and index-expression generation

#### Access-method and operator-class selection

#### Running example: translating `{ a: 1 }`

#### Variants: unique, sparse, partial, wildcard, and specialized indexes

## Drop indexes

## Write-path index maintenance

This path maintains entries for an existing index definition, using its configured [operator class](#access-method-and-operator-class-binding). Extraction is shared with initial index builds; it is not exclusive to DML.

### Existing index specification and options

### BSON-to-term generation

#### Extraction callback and shared term-generation core

The production and test paths converge in [bson_gin_composite_entrypoint.c](../../pg_documentdb/src/opclass/bson_gin_composite_entrypoint.c):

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

The production callback takes a BSON document and an output term-count pointer, retrieves the options, and returns a `Datum` array of serialized terms. `GenerateCompositeTermsCore()` first calls `BuildSinglePathTermsForCompositeTerms()`, which configures per-path state and uses `GenerateTermsForPath()` to traverse the document. For exactly one configured path, it returns those path terms with the required bookkeeping. For multiple paths, it combines per-path entries, with a separate reduced-correlated mode, before adding bookkeeping.

#### Scalars, missing paths, arrays, and compound terms

The opening cases in [the SQL test](../../pg_documentdb/src/test/regress/sql/bson_composite_index_tests_insert_terms.sql) and [its checked-in expectations](../../pg_documentdb/src/test/regress/expected/bson_composite_index_tests_insert_terms.out) provide concrete examples. The following outputs retain their explicit BSON types.

For document `{ "a": 1, "b": 2 }` and `pathspec='[ "a", "b" ]'`, extraction produces one tuple term:

```json
{ "$" : [ { "$numberInt" : "1" }, { "$numberInt" : "2" } ] }
```

Positions follow `pathspec`, not the source document's field order. For a single configured path, the test with nested document `{ "a": { "b": { "c": 1 } } }` and `pathspec='[ "a.b.c" ]'` instead renders:

```json
{ "$" : { "$numberInt" : "1" }, "t" : false }
```

This is the one-path composite machinery used by the running example, without a tuple wrapper. The dotted path traverses nested fields: the adjacent test with literal field name `"a.b.c"` produces an undefined sentinel, not the value of that literal field.

For `{ "a": [1, 2, 3], "b": 2 }` and two paths, array expansion produces three value tuples and a multikey marker:

```json
{ "$" : [ { "$numberInt" : "1" }, { "$numberInt" : "2" } ] }
{ "$" : [ { "$numberInt" : "2" }, { "$numberInt" : "2" } ] }
{ "$" : [ { "$numberInt" : "3" }, { "$numberInt" : "2" } ] }
{ "" : [ ] }
```

The parallel-array case in this helper configuration generates six combinations of `[1, 2, 3]` and `[true, false]`, plus the marker. This does not establish that every production mode permits parallel arrays: `GenerateCompositeTermsCore()` consults `ShouldFailOnParallelIndexArrays()` and has a distinct reduced-correlated branch.

If `a` is absent and `b` is `[true, false]`, missing components retain their position:

```json
{ "$" : [ { "$undefined" : true }, true ] }
{ "$" : [ { "$undefined" : true }, false ] }
{ "" : [ ] }
```

Missing-path sentinels must not be equated with literal nulls. The composite traversal explicitly distinguishes them; the query side supplies the corresponding predicate semantics. Arrays can yield many terms, so neither the number of terms nor their rendered shape is a one-to-one representation of input documents.

#### Ordering, collation, and truncation

`UpdateCompositePathData()` applies each path's direction and carries collation into term metadata. `gin_bson_compare()` compares serialized terms, with collation lookup gated by `EnableCollationWithNonUniqueOrderedIndexes`; ordering is not a generic lexicographic comparison of the helper's printed JSON. Collation also reaches serialization, where oversized collation-aware terms can be rejected under `FailOnCollatedIndexTermTruncation`. Detailed collation/query compatibility remains part of the unfilled query-side section.

`GetSinglePathTermCreateMetadata()` derives component budgets from the overall budget and path count, reserving component overhead. Value-only encoding can adjust that budget further. Therefore `tl` is not a promise to preserve that many characters of every string.

The two-path test with `tl=50` and a long `a` string renders:

```json
{ "$" : [ { "$" : "aaaaaaaa", "t" : true }, { "$" : { "$numberInt" : "1" }, "t" : false } ] }
{ "" : { "$maxKey" : 1 }, "t" : true }
```

The first entry contains a truncated component; the second is a special truncation marker. Truncation loses information, so matching machinery must account for it rather than treating every matching term as proof of exact document equality.

#### Bookkeeping terms and metadata-based tracking

In `AddTruncationOrMultiKeyTerms()`, term-based tracking appends special entries when multikey/truncation state requires them. In the examples above, `{ "": [] }` denotes multikey state, and `{ "": { "$maxKey": 1 }, "t": true }` denotes truncation. These are internal markers, not additional user values.

With `mkp` enabled, the function instead updates an access-method-provided metadata blob for this state and returns the original value terms. This requires compatible access-method support: `gin_bson_composite_rum_config()` enables metadata storage, while `SupportsIndexMetadataTracking()` in [index creation](../../pg_documentdb/src/commands/create_indexes.c) checks the required capabilities before the generator emits `mkp`.

The metadata-enabled test for `{ "a": [{ "x": 1, "y": 2 }] }` and paths `["a.x", "a.y", "a.z"]` reports `Term blob metadata: 15`: an overall multikey bit and all three path bits. Even absent `a.z` has an array ancestor. That result illustrates this metadata layout, not a universal bit layout for all future versions.

#### Term-generation test tap and coverage boundaries

`gin_bson_get_composite_path_generated_terms()` constructs version-V0 composite options from its arguments, calls the shared core, and decodes each returned term. Its fourth argument, `addMetadata`, controls whether the output includes per-component truncation information (`t`); it does **not** disable generation of bookkeeping terms. The extended helper signature also selects reduced-correlated generation and metadata-based tracking.

Sharing the core gives these tests direct coverage of extraction for the supplied options. It does not by itself verify operator-class registration, SQL-to-C linkage, option propagation from `CREATE INDEX`, physical storage, or query correctness. Later cases in the same suite create real indexes, insert documents, and execute queries to exercise surrounding integration.

The wrappers are not identical: production obtains installed options and an optional access-method metadata pointer; the helper synthesizes options and uses a local metadata blob. Production passes `reportEmptyArrayAsMultiKey=true`, whereas the helper passes `false` (controlling feature-usage reporting for the relevant empty-array case). Test evidence must retain those configuration/context distinctions. The examples here are inspected checked-in expectations, not a fresh regression run.

### Writing index entries

The [Extended RUM physical storage](#extended-rum-physical-storage) section will cover storage and write maintenance, separately from BSON term extraction.

## Query-path index utilization

### Available indexes, planner eligibility, and index selection

### Predicate pushdown, query extraction, and bounds

### Index scanning, term comparison, consistency checks, and document rechecks

### Compound prefixes, ordering, and fallback conditions

## Extended RUM physical storage

The [`pg_documentdb_extended_rum/`](../../pg_documentdb_extended_rum/) layer is shared by initial index builds, ongoing writes, and index reads. Its detailed architecture remains an outline.

### Component boundaries, access-method registration, and RUM core integration

### Index builds and operator-class callback invocation

### Term storage, tuple identifiers, and write maintenance

### Scan execution and operator-class interaction

### Concurrency, WAL, recovery, and resource-manager variants

## Evidence, limitations, and open questions

### Implementation owners and source references

### Focused tests and integration coverage

### Configuration-dependent behavior and unresolved boundaries

### Agent-guidance review checkpoints

As each layer is investigated, review whether verified findings warrant guidance for implementation or code review in [Extended RUM instructions](../documentdb-rum.instructions.md), [shared backend contracts](../documentdb-common.instructions.md), or, where explicitly in scope and supported by implementation evidence, [distribution guidance](../documentdb-distributed.instructions.md). Keep descriptive architecture separate from normative contribution rules; identify candidates for maintainer review rather than automatically promoting inferred behavior into policy.
