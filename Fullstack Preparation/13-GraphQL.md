# GraphQL — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative snippets. Examples assume relevant schema definitions, imports and application helpers. Federation and client-specific examples are distinguished from core GraphQL concepts. No output-prediction exercises.

## Fundamentals and schema (Q1–25)

### Q1. What is GraphQL?

**Answer:** GraphQL is a typed query language and execution model for APIs. Clients select fields from a schema, while the server defines how those fields are resolved; it is not a database.

**Practical example:** Request only the device name and traffic rate for a chart.

**Simple code example:**

```graphql
{ device(id: "d1") { name rate } }
```

**Memory keywords:** Schema, selection, execution

### Q2. How does GraphQL differ from REST?

**Answer:** GraphQL commonly exposes a schema through one endpoint with client-selected response shapes. REST typically models resources through URLs and HTTP semantics; either approach can be efficient with thoughtful design.

**Practical example:** Retrieve related device and interface fields in one operation.

**Simple code example:**

```graphql
{ device(id: "d1") { name interfaces { name } } }
```

**Memory keywords:** Resource, schema, selection

### Q3. What is a GraphQL schema?

**Answer:** A schema defines available types, fields, arguments and root operations. It is the public API contract, separate from the underlying storage implementation.

**Practical example:** Expose a device model without revealing database tables.

**Simple code example:**

```graphql
type Device { id: ID! name: String! }
```

**Memory keywords:** Contract, types, fields

### Q4. What is Schema Definition Language (SDL)?

**Answer:** SDL is a declarative syntax for defining GraphQL types and schema structure. It describes the API shape but does not implement business logic.

**Practical example:** Define the available root query field.

**Simple code example:**

```graphql
type Query { devices: [Device!]! }
```

**Memory keywords:** SDL, type definition, contract

### Q5. What are GraphQL scalar types?

**Answer:** The built-in scalars are Int, Float, String, Boolean and ID. Scalars represent leaf values, and custom scalars can model additional domain formats.

**Practical example:** Use String for a device label and ID for its identifier.

**Simple code example:**

```graphql
type Device { id: ID! online: Boolean! rate: Float }
```

**Memory keywords:** Scalar, leaf, value

### Q6. How do ID and String differ?

**Answer:** ID represents an identifier and serializes as a string; input coercion can accept strings or integers. It communicates identity rather than arbitrary human-readable text.

**Practical example:** Use an ID for cache identity and String for a label.

**Simple code example:**

```graphql
type Device { id: ID! label: String! }
```

**Memory keywords:** Identifier, serialization, scalar

### Q7. What is an object type?

**Answer:** An object type defines named fields that clients can select. Fields can return scalars, other objects, lists or abstract types, allowing a graph of related data.

**Practical example:** Expose interfaces belonging to a device.

**Simple code example:**

```graphql
type Device { id: ID! interfaces: [Interface!]! }
```

**Memory keywords:** Object, fields, relationship

### Q8. What is an input object type?

**Answer:** An input object groups structured arguments and can contain input-compatible types only. It is distinct from an output object, which can expose resolved relationships.

**Practical example:** Pass several optional dashboard filters together.

**Simple code example:**

```graphql
input TrafficFilter { region: String range: String! }
```

**Memory keywords:** Input, argument, validation

### Q9. What is an enum type?

**Answer:** An enum defines a finite set of named values. It improves validation and discoverability compared with arbitrary strings but requires coordinated evolution when clients assume exhaustive handling.

**Practical example:** Define supported aggregation levels.

**Simple code example:**

```graphql
enum Resolution { MINUTE HOUR DAY }
```

**Memory keywords:** Enum, finite, validation

### Q10. What is a GraphQL query?

**Answer:** A query operation requests data from the schema's query root. Its top-level fields may execute in parallel when the implementation permits, and clients should not rely on their execution order.

**Practical example:** Retrieve summary metrics for a report.

**Simple code example:**

```graphql
query Summary { traffic { total } }
```

**Memory keywords:** Read, root, selection

### Q11. What is a GraphQL mutation?

**Answer:** A mutation is an operation intended for state-changing actions. Its top-level fields execute serially in document order, but this does not automatically create a database transaction.

**Practical example:** Rename a device and request the updated fields.

**Simple code example:**

```graphql
mutation { renameDevice(id: "d1", name: "Edge") { id name } }
```

**Memory keywords:** Write, serial, result

### Q12. What is a GraphQL subscription?

**Answer:** A subscription establishes an event-driven operation that can deliver successive results. GraphQL defines the operation model, while transport and delivery guarantees depend on implementation.

**Practical example:** Receive device status updates as they occur.

**Simple code example:**

```graphql
subscription { deviceStatusChanged { id online } }
```

**Memory keywords:** Events, stream, subscription

### Q13. What is a selection set?

**Answer:** A selection set specifies fields to retrieve at a particular level. Composite fields require nested selections; scalar and enum fields are leaves and cannot have nested selections.

**Practical example:** Retrieve only the fields needed by a table.

**Simple code example:**

```graphql
{ devices { id name } }
```

**Memory keywords:** Selection, field, response

### Q14. What are field arguments?

**Answer:** Arguments supply input values to a field and can affect which data it returns. They are defined by the schema and checked against their declared input types.

**Practical example:** Limit the number of records returned.

**Simple code example:**

```graphql
{ devices(limit: 20) { id name } }
```

**Memory keywords:** Arguments, input, filtering

### Q15. What are GraphQL variables?

**Answer:** Variables separate operation structure from runtime input values. They have declared types and are passed alongside the operation, avoiding string concatenation for dynamic inputs.

**Practical example:** Reuse one operation for different device IDs.

**Simple code example:**

```graphql
query DeviceById($id: ID!) { device(id: $id) { name } }
```

**Memory keywords:** Variables, reuse, input coercion

### Q16. What are aliases?

**Answer:** Aliases assign a different response key to a selected field. They allow the same field to be requested with different arguments without response-key conflicts.

**Practical example:** Compare two devices in one query.

**Simple code example:**

```graphql
{ edge: device(id: "1") { name } core: device(id: "2") { name } }
```

**Memory keywords:** Alias, response key, arguments

### Q17. What are fragments?

**Answer:** Named fragments define reusable selections on compatible types. They reduce duplication and help colocate data requirements with UI features.

**Practical example:** Reuse device fields across different views.

**Simple code example:**

```graphql
fragment DeviceFields on Device { id name }
```

**Memory keywords:** Fragment, reuse, type condition

### Q18. What are inline fragments?

**Answer:** Inline fragments apply selections conditionally based on the runtime object type or group selections with directives. They are useful when querying unions or interfaces.

**Practical example:** Read router-specific fields in search results.

**Simple code example:**

```graphql
{ search(text: "edge") { __typename ... on Router { ports } } }
```

**Memory keywords:** Inline fragment, polymorphism, type condition

### Q19. What is an interface type?

**Answer:** An interface defines fields that implementing object types must provide according to GraphQL compatibility rules. Clients can query common fields and use fragments for implementation-specific fields.

**Practical example:** Represent routers and switches through a shared device contract.

**Simple code example:**

```graphql
interface NetworkDevice { id: ID! name: String! }
```

**Memory keywords:** Interface, shared fields, polymorphism

### Q20. What is a union type?

**Answer:** A union represents one of several object types without declaring shared fields itself. Clients use __typename and type-conditioned fragments to select member-specific fields.

**Practical example:** Return devices or reports from a search operation.

**Simple code example:**

```graphql
union SearchResult = Device | Report
```

**Memory keywords:** Union, object members, fragments

### Q21. What does non-null mean in GraphQL?

**Answer:** The exclamation mark indicates that a value cannot be null in a successful resolution of that position. If a non-null output resolves to null, execution propagates the field error to a nullable ancestor.

**Practical example:** Require an identifier for every returned device.

**Simple code example:**

```graphql
type Device { id: ID! name: String }
```

**Memory keywords:** Non-null, contract, propagation

### Q22. How do list nullability combinations differ?

**Answer:** [Device] allows a null list and null items; [Device!] allows a null list but not null items; [Device!]! allows neither. Even a non-null list can be empty.

**Practical example:** Return an empty array rather than null for a device collection.

**Simple code example:**

```graphql
type Query { devices: [Device!]! }
```

**Memory keywords:** List, item, nullability

### Q23. What are GraphQL directives?

**Answer:** Directives attach metadata or conditional behavior to schema definitions or operations, depending on their declared locations. Their execution meaning must be implemented where required.

**Practical example:** Conditionally request an expensive field.

**Simple code example:**

```graphql
query Summary($details: Boolean!) { traffic { total history @include(if: $details) } }
```

**Memory keywords:** Directive, metadata, condition

### Q24. What is introspection?

**Answer:** Introspection lets clients inspect the schema through special fields such as __schema and __type. It supports documentation and tooling, but is not a substitute for authorization.

**Practical example:** Inspect a public API's available field names.

**Simple code example:**

```graphql
{ __type(name: "Device") { fields { name } } }
```

**Memory keywords:** Schema discovery, tooling, metadata

### Q25. What is __typename?

**Answer:** It returns the concrete object type name at a selected object position. Clients use it for polymorphic rendering and often for normalized cache identity.

**Practical example:** Distinguish routers from reports in search results.

**Simple code example:**

```graphql
{ search(text: "edge") { __typename } }
```

**Memory keywords:** Runtime type, cache, polymorphism

## Intermediate execution, resolvers and DataLoader (Q26–50)

### Q26. What is a resolver?

**Answer:** A resolver computes the value of a schema field using parent data, arguments, context and execution information. A resolver can access services or databases but should honor domain and authorization boundaries.

**Practical example:** Resolve a device by ID through a repository.

**Simple code example:**

```javascript
const resolvers = { Query: { device: (_, { id }, ctx) => ctx.devices.find(id) } };
```

**Memory keywords:** Resolver, field, data access

### Q27. What are the four resolver arguments?

**Answer:** In common JavaScript GraphQL implementations they are parent, args, context and info. They provide the previous field's value, coerced arguments, shared operation dependencies and execution metadata.

**Practical example:** Use the parent device ID to load its interfaces.

**Simple code example:**

```javascript
const interfaces = (parent, args, ctx, info) => ctx.interfaces.findByDevice(parent.id);
```

**Memory keywords:** Parent, args, context, info

### Q28. What is the default field resolver?

**Answer:** GraphQL.js commonly resolves a field from the same-named property on its parent, invoking a function property when appropriate. Explicit resolvers are needed for computed or independently loaded fields.

**Practical example:** Expose a name already present in a device record.

**Simple code example:**

```javascript
const device = { id: 'd1', name: 'Edge' };
```

**Memory keywords:** Default resolution, parent, property

### Q29. What is GraphQL context?

**Answer:** Context carries request or operation-scoped dependencies such as authenticated identity, loaders and service clients. Avoid sharing mutable user-specific context across unrelated requests.

**Practical example:** Attach a verified tenant identity and request-scoped loader.

**Simple code example:**

```javascript
const context = { principal, deviceLoader: makeDeviceLoader(principal) };
```

**Memory keywords:** Context, scope, dependency

### Q30. What are the major GraphQL request processing stages?

**Answer:** A typical server parses the operation document, validates it against the schema, coerces inputs and executes the selected operation. Transport handling and authentication surround these stages according to server design.

**Practical example:** Reject an unknown field before invoking its resolver.

**Memory keywords:** Parse, validate, coerce, execute

### Q31. What is the GraphQL AST?

**Answer:** The abstract syntax tree represents a parsed operation as structured nodes such as operations, fields and fragments. Validation and analysis tools traverse it rather than relying on string matching.

**Practical example:** Inspect an operation for query complexity.

**Simple code example:**

```javascript
const ast = parse('query { devices { id } }');
```

**Memory keywords:** AST, parser, traversal

### Q32. What is operation validation?

**Answer:** Validation checks an operation against schema and document rules before execution. It detects invalid fields, incompatible fragments, argument problems and other structural errors.

**Practical example:** Reject a request for a nonexistent device property.

**Simple code example:**

```javascript
const errors = validate(schema, parse(document));
```

**Memory keywords:** Validation, schema, document

### Q33. What is input coercion?

**Answer:** GraphQL converts supplied input values according to declared types and defaults before passing them to resolvers. Invalid inputs produce request errors; domain-specific constraints still require validation.

**Practical example:** Reject a string where a required integer is expected.

**Simple code example:**

```graphql
query Devices($limit: Int!) { devices(limit: $limit) { id } }
```

**Memory keywords:** Coercion, defaults, validation

### Q34. What is operationName used for?

**Answer:** When a document contains several operations, operationName identifies which operation to execute. It also provides a useful low-cardinality label for monitoring when operation names are controlled.

**Practical example:** Select the summary operation from a multi-operation document.

**Simple code example:**

```javascript
const body = { query: document, operationName: 'Summary', variables: {} };
```

**Memory keywords:** Operation selection, name, monitoring

### Q35. How do query and mutation execution ordering differ?

**Answer:** Normal query fields can be evaluated in an implementation-chosen order, commonly with asynchronous parallelism. Top-level mutation fields execute serially, while their nested selections use normal field execution.

**Practical example:** Perform two ordered write fields without assuming transactional rollback.

**Memory keywords:** Serial, parallel, execution

### Q36. How does GraphQL resolve nested fields?

**Answer:** Execution first obtains the parent field result and then evaluates the requested child selections for that value. Independent branches can involve concurrent work, which makes dependency and batching design important.

**Practical example:** Resolve interfaces only when selected under a device.

**Simple code example:**

```javascript
const resolvers = { Device: { interfaces: (d, _, ctx) => ctx.interfaces.findByDevice(d.id) } };
```

**Memory keywords:** Parent, nested selection, resolver

### Q37. How are interface and union runtime types resolved?

**Answer:** An implementation identifies the concrete object type for an abstract result, commonly through a type resolver or a __typename property. The returned type must be a valid member or implementation.

**Practical example:** Distinguish a device from a report in a mixed search result.

**Simple code example:**

```javascript
const item = { __typename: 'Device', id: 'd1', name: 'Edge' };
```

**Memory keywords:** Abstract type, runtime type, __typename

### Q38. What are custom scalars?

**Answer:** Custom scalars define domain-specific leaf values and their input parsing and output serialization. They need a clearly documented contract and consistent implementation across clients.

**Practical example:** Represent timestamps using an ISO date-time scalar.

**Simple code example:**

```graphql
scalar DateTime
```

**Memory keywords:** Custom scalar, parse, serialize

### Q39. What is the difference between parseValue and parseLiteral?

**Answer:** In GraphQL.js custom scalars, parseValue handles input supplied through variables and parseLiteral handles inline AST values. Both should enforce equivalent domain constraints.

**Practical example:** Validate a DateTime regardless of how the client supplies it.

**Memory keywords:** Variables, literals, scalar coercion

### Q40. What is schema-first development?

**Answer:** Schema-first development starts with SDL and implements resolvers against that contract. It encourages API review and shared understanding before backend implementation.

**Practical example:** Agree on a metrics schema before writing repository code.

**Memory keywords:** SDL, contract first, review

### Q41. What is code-first development?

**Answer:** Code-first tools derive a GraphQL schema from typed source definitions or programmatic builders. It can reduce duplication, but generated schema changes still need contract review.

**Practical example:** Generate a device schema from typed server definitions.

**Memory keywords:** Schema generation, types, review

### Q42. What is a default argument value?

**Answer:** A schema can declare an input default used when a value is omitted according to coercion rules. Explicit null is not generally equivalent to omission for nullable inputs.

**Practical example:** Default a device list to a small page size.

**Simple code example:**

```graphql
type Query { devices(limit: Int = 20): [Device!]! }
```

**Memory keywords:** Default, omission, coercion

### Q43. How do omitted inputs and explicit null differ?

**Answer:** Omission may trigger a default or indicate no requested change, while explicit null can represent clearing a nullable value. Design update semantics deliberately and preserve that distinction in the service layer.

**Practical example:** Omit a description to leave it unchanged; send null to clear it.

**Simple code example:**

```graphql
input DevicePatch { description: String }
```

**Memory keywords:** Omission, null, patch

### Q44. What is the N+1 query problem?

**Answer:** Resolving a list and then issuing one dependency request per item creates many additional calls. It can inflate latency and backend load even when the client sends only one GraphQL operation.

**Practical example:** Fetch 100 devices and accidentally issue 100 interface queries.

**Memory keywords:** N+1, nested resolver, backend load

### Q45. What is DataLoader?

**Answer:** DataLoader is a utility for batching compatible loads and memoizing results within a loader instance. It is commonly created per request to avoid unsafe cross-user data reuse.

**Practical example:** Batch device lookups for several nested resolvers.

**Simple code example:**

```javascript
const loader = new DataLoader(ids => repository.findManyOrdered(ids));
```

**Memory keywords:** Batch, memoization, request scope

### Q46. What contract must a DataLoader batch function satisfy?

**Answer:** It must return a result array matching the input keys in length and order, with appropriate values or errors for missing keys. Database return order must not be assumed.

**Practical example:** Map unordered database rows back to requested IDs.

**Simple code example:**

```javascript
const batch = async ids => { const rows = await repo.findMany(ids); const map = new Map(rows.map(r => [r.id, r])); return ids.map(id => map.get(id) ?? new Error('Not found')); };
```

**Memory keywords:** Ordering, keys, missing values

### Q47. Why should DataLoader usually be request-scoped?

**Answer:** Its memoized results can depend on authorization, tenant and data freshness. Sharing a loader across unrelated requests risks stale values and information leakage.

**Practical example:** Create loaders after authenticating each incoming request.

**Simple code example:**

```javascript
const makeContext = principal => ({ principal, devices: makeLoader(principal) });
```

**Memory keywords:** Scope, tenant, cache safety

### Q48. How should DataLoader caches be handled after mutations?

**Answer:** Clear or prime affected keys when subsequent work in the same request needs fresh values. DataLoader caching is not a replacement for broader application cache invalidation.

**Practical example:** Update a device then resolve its new name in the mutation response.

**Simple code example:**

```javascript
loader.clear(device.id).prime(device.id, updatedDevice);
```

**Memory keywords:** Clear, prime, consistency

### Q49. How do GraphQL request errors and field errors differ?

**Answer:** Request errors prevent normal execution, for example invalid syntax or failed validation. Field errors occur during execution and may produce partial data alongside errors.

**Practical example:** Return other healthy dashboard fields when a nullable metrics field fails.

**Memory keywords:** Request error, field error, partial data

### Q50. What is null bubbling?

**Answer:** When a non-null field fails, its containing result becomes null until execution reaches a nullable position; if none exists before the root, data can become null. Choose nullability based on actual failure guarantees.

**Practical example:** Allow a nullable chart field to fail without hiding the entire dashboard.

**Memory keywords:** Non-null, ancestor, partial failure

## Senior performance, security and troubleshooting (Q51–75)

### Q51. How should GraphQL errors be represented?

**Answer:** GraphQL responses can contain errors with messages and optional locations, paths and extensions. Use stable safe error codes where appropriate and avoid exposing stack traces or sensitive internals.

**Practical example:** Return a recoverable authorization or validation error code.

**Simple code example:**

```javascript
throw new GraphQLError('Access denied', { extensions: { code: 'FORBIDDEN' } });
```

**Memory keywords:** Errors, extensions, safe message

### Q52. Why can GraphQL return HTTP 200 with errors?

**Answer:** A GraphQL operation may execute and produce partial data plus field errors, even when HTTP transport succeeds. HTTP status behavior for request errors also depends on media type and server protocol handling.

**Practical example:** Inspect both the response data and errors instead of relying only on HTTP status.

**Simple code example:**

```javascript
const result = await response.json(); if (result.errors?.length) handleGraphQLErrors(result.errors);
```

**Memory keywords:** Transport, execution, partial result

### Q53. How should expected business errors be modeled?

**Answer:** Expected outcomes can be represented in typed mutation payloads or unions, while unexpected execution failures use GraphQL errors as appropriate. Pick consistent semantics so clients can reliably distinguish outcomes.

**Practical example:** Return a typed validation failure when a device name is invalid.

**Simple code example:**

```graphql
union RenameResult = RenameSuccess | ValidationFailure
```

**Memory keywords:** Domain outcome, typed error, union

### Q54. How should authentication be implemented?

**Answer:** Authenticate the caller at the transport or request boundary and pass a verified principal into operation context. Do not trust identity fields supplied by client variables.

**Practical example:** Verify a session before allowing access to private reports.

**Simple code example:**

```javascript
const context = { principal: await authenticate(request) };
```

**Memory keywords:** Authentication, principal, context

### Q55. How should authorization be implemented?

**Answer:** Enforce permissions at domain and data-access boundaries, including field-specific checks where required. Hiding fields in the frontend or disabling introspection does not protect underlying data.

**Practical example:** Check whether a caller can read a requested device.

**Simple code example:**

```javascript
const device = (_, { id }, ctx) => ctx.deviceService.readAuthorized(ctx.principal, id);
```

**Memory keywords:** Authorization, policy, domain

### Q56. What is field-level authorization?

**Answer:** It restricts access to particular fields even when the caller can access the surrounding object. Apply consistent policy and choose response behavior that avoids revealing sensitive information.

**Practical example:** Expose a device name but restrict confidential operational metadata.

**Simple code example:**

```javascript
const internalNotes = (device, _, ctx) => ctx.policy.readNotes(ctx.principal, device);
```

**Memory keywords:** Field permission, policy, confidentiality

### Q57. How should multi-tenant GraphQL data be isolated?

**Answer:** Derive tenant scope from verified authorization context and enforce it in repositories, loaders and caches. A client-supplied tenant ID must never establish access by itself.

**Practical example:** Ensure a device lookup cannot return another tenant's record.

**Simple code example:**

```javascript
return repo.findForTenant(ctx.principal.tenantId, id);
```

**Memory keywords:** Tenant, isolation, repository

### Q58. What is query depth limiting?

**Answer:** It bounds nested selection depth to reduce exposure to excessively deep traversal. Depth alone cannot measure all expensive queries, especially broad lists and aliased fields.

**Practical example:** Prevent deeply nested device-interface relationships from exhausting resources.

**Memory keywords:** Depth, traversal, resource budget

### Q59. What is query complexity analysis?

**Answer:** It estimates operation cost using fields, list multipliers and domain-specific weights. Use validated limits together with actual execution deadlines and backend protection.

**Practical example:** Assign a higher cost to a large historical analytics request.

**Memory keywords:** Cost, multiplier, admission control

### Q60. How should GraphQL aliases and batching affect rate limits?

**Answer:** One HTTP request can contain many expensive selections or, when supported, multiple operations. Apply limits based on authenticated identity and operation cost rather than request count alone.

**Practical example:** Prevent hundreds of aliased historical queries from consuming an entire worker pool.

**Memory keywords:** Alias, rate limit, cost

### Q61. What are persisted queries?

**Answer:** A server can associate approved or registered operation documents with identifiers. This reduces document transfer overhead and can support stronger operational governance; registration policy determines the security benefit.

**Practical example:** Send a known report operation identifier with variables.

**Simple code example:**

```javascript
const request = { id: operationId, variables: { range: '1h' } }; // application-specific protocol
```

**Memory keywords:** Persisted operation, identifier, governance

### Q62. What is automatic persisted queries (APQ)?

**Answer:** APQ commonly uses a document hash and a fallback registration flow when the server does not recognize the hash. It reduces repeated document transfer but is not inherently a strict operation allowlist.

**Practical example:** Send a hash for an already registered dashboard operation.

**Memory keywords:** Hash, registration, fallback

### Q63. How do persisted operations differ from an allowlist?

**Answer:** Persisted operations identify stored documents, while an enforced allowlist rejects unapproved operations. A server that accepts arbitrary registration still permits arbitrary valid documents.

**Practical example:** Restrict a first-party production client to reviewed operations.

**Memory keywords:** Allowlist, registration, approval

### Q64. How should GraphQL input be protected against injection?

**Answer:** GraphQL type checking does not make downstream SQL, search or shell operations safe. Use parameterized database queries and validated domain inputs; never interpolate untrusted values into executable strings.

**Practical example:** Query a device using a parameterized statement.

**Simple code example:**

```javascript
await db.query('SELECT name FROM devices WHERE id = $1', [id]);
```

**Memory keywords:** Injection, parameterization, validation

### Q65. What are GraphQL pagination strategies?

**Answer:** Offset pagination uses positions, while cursor pagination uses a continuation token tied to a stable ordering. Both need bounded page sizes and clearly defined consistency behavior.

**Practical example:** Use a cursor for a large event table and offset for a small stable list.

**Memory keywords:** Offset, cursor, ordering

### Q66. What is the connection pattern?

**Answer:** A connection commonly exposes edges, node values, cursors and pageInfo to describe pagination. It is a widely used convention rather than a requirement of core GraphQL.

**Practical example:** Retrieve a page of devices and its next-page information.

**Simple code example:**

```graphql
{ devices(first: 20) { edges { cursor node { id name } } pageInfo { hasNextPage endCursor } } }
```

**Memory keywords:** Connection, edge, pageInfo

### Q67. How should cursor pagination be implemented?

**Answer:** Use a deterministic sort with a tie-breaker and validate opaque cursor contents or references. Apply tenant scope and filters consistently across pages.

**Practical example:** Continue an event listing ordered by timestamp and unique ID.

**Memory keywords:** Cursor, tie-breaker, keyset

### Q68. How should sorting and filtering be exposed?

**Answer:** Define typed allowed filters and sort choices, validate ranges and translate them into safe backend operations. Avoid exposing unrestricted database expressions.

**Practical example:** Allow sorting device rows by name or traffic rate.

**Simple code example:**

```graphql
enum DeviceSort { NAME RATE } input DeviceFilter { region: String }
```

**Memory keywords:** Filter, sort, validation

### Q69. How can GraphQL response overfetching still occur?

**Answer:** Clients may request more fields or nested records than needed, and resolvers may retrieve unnecessary backend columns. Selection flexibility alone does not guarantee efficient storage access.

**Practical example:** Return only aggregated points and required device labels.

**Memory keywords:** Selection, backend projection, payload

### Q70. How can resolver performance be measured?

**Answer:** Measure operation and field or service timings using controlled instrumentation. Aggregate labels carefully and avoid logging arbitrary arguments or creating excessive metric cardinality.

**Practical example:** Identify a slow traffic aggregation resolver through tracing.

**Memory keywords:** Tracing, resolver latency, cardinality

### Q71. How should timeouts and cancellation work?

**Answer:** Apply operation deadlines and propagate remaining budgets or cancellation to dependencies when supported. A disconnected client does not automatically stop every backend operation.

**Practical example:** Cancel an expensive analytical query after its deadline.

**Simple code example:**

```javascript
const signal = AbortSignal.timeout(3000); await fetch(url, { signal });
```

**Memory keywords:** Deadline, cancellation, dependency

### Q72. How should GraphQL caching be designed?

**Answer:** Cache at suitable layers using keys that include all result-changing inputs and authorization scope. GraphQL itself does not define a universal cache policy.

**Practical example:** Cache public reference data separately from private device summaries.

**Memory keywords:** Cache key, freshness, authorization

### Q73. What is normalized client caching?

**Answer:** A normalized cache commonly stores entities by type and identity and references them from operation results. It helps reuse overlapping data but requires identity policies and consistent mutation reconciliation.

**Practical example:** Reuse the same Device entity in table and detail queries.

**Simple code example:**

```javascript
const cache = new InMemoryCache({ typePolicies: { Device: { keyFields: ['id'] } } });
```

**Memory keywords:** Entity, identity, normalization

### Q74. How should client mutation results update cached data?

**Answer:** Return stable identifiers and relevant changed fields, then use normalized cache updates, targeted invalidation or refetching as supported by the client. Collection membership often requires explicit handling.

**Practical example:** Rename a device and refresh lists whose sorting may change.

**Simple code example:**

```graphql
mutation { renameDevice(id: "d1", name: "Edge") { id name __typename } }
```

**Memory keywords:** Mutation, cache, reconciliation

### Q75. How should GraphQL operations be tested?

**Answer:** Combine schema and resolver tests with execution-level integration tests that cover validation, authorization, partial errors and dependency behavior. Test client operation contracts as well.

**Practical example:** Verify a caller cannot access another tenant's device.

**Simple code example:**

```javascript
const result = await graphql({ schema, source: '{ devices { id } }', contextValue: testContext });
```

**Memory keywords:** Execution test, authorization, contract

## Architect-level federation, reliability and design (Q76–100)

### Q76. What is schema evolution in GraphQL?

**Answer:** Schema evolution changes an API incrementally while preserving existing client contracts where possible. Additive changes are often safer, but new enum values or abstract-type members can affect exhaustive clients.

**Practical example:** Add an optional device description without removing the existing label.

**Simple code example:**

```graphql
type Device { id: ID! name: String! description: String }
```

**Memory keywords:** Evolution, compatibility, additive

### Q77. How does @deprecated support migration?

**Answer:** It marks a supported schema element as discouraged and can provide a migration reason. Deprecation does not remove the element; use usage telemetry and consumer coordination before removal.

**Practical example:** Migrate clients from an old device label field.

**Simple code example:**

```graphql
type Device { label: String @deprecated(reason: "Use name") name: String! }
```

**Memory keywords:** Deprecation, migration, telemetry

### Q78. What are common breaking schema changes?

**Answer:** Removing fields, making optional input fields required without suitable defaults, and weakening output non-null guarantees can break consumers. Assess actual operation and client-code compatibility before rollout.

**Practical example:** Detect removal of a selected traffic field in CI.

**Memory keywords:** Breaking change, nullability, contract

### Q79. How should schema checks be integrated into CI?

**Answer:** Compare proposed schemas against a baseline and validate known client operations. Structural compatibility checks and operation usage data complement each other but do not detect every semantic behavior change.

**Practical example:** Block removal of a field used by a supported report.

**Memory keywords:** Schema diff, operation validation, CI

### Q80. How does GraphQL code generation help?

**Answer:** Code generators derive client operation types or server resolver types from schemas and documents. They reduce manual duplication but cannot validate arbitrary server responses at runtime by themselves.

**Practical example:** Generate TypeScript result types for a chart query.

**Memory keywords:** Codegen, TypeScript, operation contract

### Q81. How should fragments be organized in a React application?

**Answer:** Colocate reusable data selections with the components or features that consume them, while keeping ownership and composition rules explicit. Avoid excessively broad fragments that retrieve fields no consumer needs.

**Practical example:** Let a device card own its minimal field selection.

**Simple code example:**

```graphql
fragment DeviceCard on Device { id name online }
```

**Memory keywords:** Colocation, fragments, ownership

### Q82. What is a GraphQL gateway?

**Answer:** A gateway exposes a unified API and routes or orchestrates requests across backend sources. It can centralize cross-cutting policy but must avoid becoming an unbounded business-logic bottleneck.

**Practical example:** Combine inventory and analytics services behind one schema.

**Memory keywords:** Gateway, orchestration, boundary

### Q83. What is GraphQL schema stitching?

**Answer:** Stitching combines schemas into a unified schema and delegates fields to underlying services using implementation-specific configuration. It requires handling identity, ownership, errors and request efficiency.

**Practical example:** Join device inventory and reporting APIs.

**Memory keywords:** Stitching, delegation, composition

### Q84. What is GraphQL federation?

**Answer:** Federation is an architecture and tooling model, notably used by Apollo, for composing independently owned subgraph schemas into a supergraph. It is not part of the core GraphQL specification.

**Practical example:** Expose device inventory and metrics through one composed API.

**Memory keywords:** Federation, subgraph, supergraph

### Q85. What are federated entities and keys?

**Answer:** In Apollo Federation, entities can be referenced across subgraphs using declared keys. Keys identify an entity for cross-subgraph resolution and must align with reliable domain identity.

**Practical example:** Allow an analytics subgraph to contribute fields to an inventory-owned Device.

**Simple code example:**

```graphql
type Device @key(fields: "id") { id: ID! } # federation SDL fragment
```

**Memory keywords:** Entity, key, cross-subgraph

### Q86. What is a federation query plan?

**Answer:** A router creates a plan describing fetches and dependencies across subgraphs needed to satisfy an operation. Plan complexity and sequential fetches affect latency and backend load.

**Practical example:** Fetch device identities before retrieving dependent metrics.

**Memory keywords:** Query plan, subgraph fetch, dependency

### Q87. How should subgraph boundaries be chosen?

**Answer:** Align subgraphs with domain ownership and stable business capabilities rather than database tables. Minimize chatty cross-subgraph relationships and clearly document field ownership.

**Practical example:** Separate inventory from analytics when independent teams own those capabilities.

**Memory keywords:** Domain, ownership, coupling

### Q88. How should failures across federated services be handled?

**Answer:** Use deadlines, safe error propagation, appropriate nullability and dependency-specific resilience policies. Avoid hiding outages behind misleading empty data.

**Practical example:** Keep device inventory visible while a nullable analytics field reports failure.

**Memory keywords:** Partial failure, resilience, nullability

### Q89. What transport options support GraphQL subscriptions?

**Answer:** Common implementations use WebSocket protocols or server-sent events depending on server and client support. Subscription operation semantics do not prescribe one universal transport.

**Practical example:** Deliver live device status through an agreed subscription transport.

**Memory keywords:** WebSocket, SSE, protocol

### Q90. How should subscription authentication be maintained?

**Answer:** Authenticate connection or operation establishment as appropriate, authorize each subscription and handle session expiry or revocation. Long-lived connections need explicit security lifecycle policies.

**Practical example:** Stop a private status stream when a user's authorization expires.

**Memory keywords:** Session, authorization, long-lived connection

### Q91. How should subscription backpressure be handled?

**Answer:** Bound per-client buffers and define coalescing, disconnect or recovery behavior according to event semantics. A slow consumer should not cause unbounded memory growth.

**Practical example:** Coalesce replaceable status snapshots while preserving required event ordering.

**Memory keywords:** Backpressure, buffer, recovery

### Q92. How should subscriptions scale across replicas?

**Answer:** Use a suitable shared event distribution mechanism and track subscription ownership and cleanup. Define reconnect and gap-recovery behavior; an in-memory emitter alone does not distribute events across processes.

**Practical example:** Publish device changes through a shared broker to subscribed gateway replicas.

**Memory keywords:** Broker, replicas, fan-out

### Q93. How do GraphQL subscriptions differ from incremental delivery?

**Answer:** Subscriptions deliver successive results from an event source, while incremental delivery mechanisms can send parts of one operation's result over time. Support for incremental directives and transports depends on the implementation.

**Practical example:** Distinguish live updates from progressively delivered report details.

**Memory keywords:** Subscription, incremental, transport

### Q94. How should GraphQL HTTP caching be approached?

**Answer:** Safe query operations may use GET where supported, enabling conventional HTTP caching when headers and authorization permit it. Mutations should not execute through GET, and private responses need appropriate cache controls.

**Practical example:** Cache a public persisted reference-data query at an edge cache.

**Memory keywords:** GET, cache-control, privacy

### Q95. How should CSRF and CORS be handled?

**Answer:** CORS controls browser cross-origin access but is not complete CSRF protection. Enforce suitable origin, credential and request policies, especially for cookie-authenticated mutations.

**Practical example:** Reject unintended cross-origin state-changing requests.

**Memory keywords:** CSRF, CORS, credentials

### Q96. What metrics matter for a production GraphQL API?

**Answer:** Measure operation latency, errors, request cost, dependency saturation and response sizes. Separate transport success from GraphQL execution failures and avoid high-cardinality labels from raw queries.

**Practical example:** Alert on rising p99 report latency even when HTTP responses remain 200.

**Memory keywords:** Latency, errors, saturation

### Q97. How should GraphQL observability protect privacy?

**Answer:** Use approved operation identifiers, correlation IDs and sanitized error categories. Avoid routinely recording raw variables, private selections or response data in logs.

**Practical example:** Trace a failed report without exposing customer records.

**Simple code example:**

```javascript
logger.info({ operationName, requestId, durationMs, errorCount });
```

**Memory keywords:** Redaction, tracing, operation identity

### Q98. How should an existing REST backend migrate to GraphQL?

**Answer:** Introduce a schema over stable service interfaces incrementally, validate authorization and performance, and migrate consumers by feature. Keep REST where resource semantics, file transfers or caching remain a better fit.

**Practical example:** Expose a device investigation graph while retaining an existing export endpoint.

**Memory keywords:** Incremental migration, adapter, trade-off

### Q99. When should GraphQL be avoided?

**Answer:** GraphQL adds schema governance, resolver orchestration and cost-control complexity. Simpler REST endpoints, streaming protocols or bulk export interfaces may be better for fixed operations or very large binary or tabular data.

**Practical example:** Use a file download endpoint instead of returning a huge CSV as nested GraphQL fields.

**Memory keywords:** Trade-off, simplicity, bulk data

### Q100. How would you architect a high-volume GraphQL analytics API?

**Answer:** I would define domain-focused schemas, bounded query inputs, request-scoped batching, tenant-aware repositories and efficient analytical aggregations. I would enforce cost budgets and deadlines, use appropriate caching and pagination, and measure end-to-end latency and partial failures.

**Practical example:** Serve aggregated time-series results and paginated drill-downs through independent resolvers rather than loading all raw telemetry.

**Memory keywords:** Architecture, cost budget, reliability

