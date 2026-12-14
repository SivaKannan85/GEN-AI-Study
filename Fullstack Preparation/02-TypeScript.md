# TypeScript — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative code snippets. Some snippets use surrounding application variables or particular compiler settings. No output-prediction exercises.

## Fundamentals (Q1–25)

### Q1. What is TypeScript?

**Answer:** It adds static typing to JavaScript. I use it to catch contract violations before deployment, but runtime correctness still needs validation and tests.

**Practical example:** A dashboard detects incorrect metric field usage during development.

**Simple code example:**

```typescript
const rate: number = 100;
```

**Memory keywords:** Static typing, contract, tooling

### Q2. What is type erasure?

**Answer:** Type-only constructs disappear from emitted JavaScript. Some language constructs, such as regular enums, can emit runtime code.

**Practical example:** An interface does not validate incoming JSON.

**Simple code example:**

```typescript
interface Device { id: string }
```

**Memory keywords:** Compile time, erasure, runtime

### Q3. What is type inference?

**Answer:** The compiler derives types from expressions and their context. I annotate public boundaries while allowing straightforward local inference.

**Practical example:** Infer the type of a counter from its initial value.

**Simple code example:**

```typescript
const count = 10;
```

**Memory keywords:** Inference, initializer, annotation

### Q4. What is contextual typing?

**Answer:** The expected type of an expression helps determine its type. Callback parameters often receive their types from the surrounding API.

**Practical example:** Infer a string parameter in an array transformation.

**Simple code example:**

```typescript
['a', 'b'].map(id => id.toUpperCase());
```

**Memory keywords:** Context, callback, inference

### Q5. How do interfaces and type aliases differ?

**Answer:** Both describe object shapes, but interfaces support declaration merging and aliases can directly represent unions and other expressions. I choose based on the contract.

**Practical example:** Use an interface for a service and a union for status.

**Simple code example:**

```typescript
interface Device { id: string }; type Status = 'up' | 'down';
```

**Memory keywords:** Interface, alias, merging

### Q6. What is structural typing?

**Answer:** Compatibility usually depends on required members rather than declared names. Private and protected class members introduce exceptions.

**Practical example:** Pass a detailed record to a function requiring only an ID.

**Simple code example:**

```typescript
function getId(x: { id: string }) { return x.id; }
```

**Memory keywords:** Shape, compatibility, assignability

### Q7. How do any and unknown differ?

**Answer:** any largely bypasses type checking, whereas unknown requires narrowing before most operations. I prefer unknown at untrusted boundaries.

**Practical example:** Handle an arbitrary API payload safely.

**Simple code example:**

```typescript
function text(x: unknown) { return typeof x === 'string' ? x : ''; }
```

**Memory keywords:** Any, unknown, narrowing

### Q8. What is never?

**Answer:** never represents impossible values or a function that cannot return normally. It is also useful for exhaustive state checking.

**Practical example:** Model a helper that always throws.

**Simple code example:**

```typescript
function fail(msg: string): never { throw Error(msg); }
```

**Memory keywords:** Impossible, throw, exhaustiveness

### Q9. What is void?

**Answer:** void indicates callers should not rely on a meaningful return value. A callback typed to return void can still return a value that is ignored.

**Practical example:** Define a logging callback.

**Simple code example:**

```typescript
const log: (s: string) => void = s => console.log(s);
```

**Memory keywords:** Void, callback, return

### Q10. What are union types?

**Answer:** A union represents alternative possible types. Narrow the value before performing operations that are not supported by every member.

**Practical example:** Accept numeric or string identifiers.

**Simple code example:**

```typescript
type Id = string | number;
```

**Memory keywords:** Union, alternatives, narrowing

### Q11. What are intersection types?

**Answer:** An intersection combines requirements that must all hold. Conflicting members can produce impossible types, so intersections need compatible contracts.

**Practical example:** Combine identification and timestamp data.

**Simple code example:**

```typescript
type Entry = { id: string } & { at: number };
```

**Memory keywords:** Intersection, composition, constraint

### Q12. What are literal types?

**Answer:** Literal types restrict values to particular constants. They make finite domain choices safer than unrestricted strings.

**Practical example:** Restrict chart time resolutions.

**Simple code example:**

```typescript
type Resolution = 'raw' | 'minute' | 'hour';
```

**Memory keywords:** Literal, domain, finite

### Q13. How do arrays and tuples differ?

**Answer:** An array describes a collection of elements, while a tuple describes known positions and their types. Tuples can also include optional and rest elements.

**Practical example:** Represent a chart point with a timestamp and numeric value.

**Simple code example:**

```typescript
type Point = [timestamp: number, value: number];
```

**Memory keywords:** Tuple, array, position

### Q14. What are optional properties?

**Answer:** An optional property may be absent. Reading it can produce undefined, and assignment behavior depends on compiler settings.

**Practical example:** Allow a device description to be omitted.

**Simple code example:**

```typescript
interface Device { description?: string }
```

**Memory keywords:** Optional, absence, undefined

### Q15. What is strict null checking?

**Answer:** With strictNullChecks enabled, null and undefined are distinct from most other types. The compiler requires explicit handling where absence is possible.

**Practical example:** Provide a fallback for an unavailable label.

**Simple code example:**

```typescript
function label(x: string | undefined) { return x ?? 'Unknown'; }
```

**Memory keywords:** Nullability, strict, guard

### Q16. What does readonly mean?

**Answer:** readonly prevents assignment through that static property or collection type. It is shallow and does not freeze runtime objects.

**Practical example:** Expose settings without permitting direct reassignment.

**Simple code example:**

```typescript
type Config = { readonly region: string };
```

**Memory keywords:** Readonly, shallow, static

### Q17. What is a type assertion?

**Answer:** It tells the compiler to treat a value as another sufficiently compatible type. It does not convert or validate the runtime value.

**Practical example:** Assert a DOM element type only when its identity is known.

**Simple code example:**

```typescript
const el = document.querySelector('#search') as HTMLInputElement | null;
```

**Memory keywords:** Assertion, static, assumption

### Q18. What is the non-null assertion?

**Answer:** The postfix exclamation mark removes null and undefined from a static type. It is unsafe when the assumed value may actually be absent.

**Practical example:** Prefer guarding a DOM reference before using it.

**Simple code example:**

```typescript
const el = document.getElementById('chart'); if (el) el.textContent = 'Ready';
```

**Memory keywords:** Non-null, guard, assumption

### Q19. What is type narrowing?

**Answer:** Control-flow analysis refines a broader type after relevant checks and assignments. This allows safe access to members of a union.

**Practical example:** Handle text and numeric filter inputs differently.

**Simple code example:**

```typescript
function normalize(x: string | number) { return typeof x === 'string' ? x.trim() : String(x); }
```

**Memory keywords:** Control flow, refinement, guard

### Q20. What is a type guard?

**Answer:** A custom type predicate communicates a runtime check to the compiler. Its safety depends on whether the implementation truly verifies the asserted type.

**Practical example:** Recognize strings from unknown input.

**Simple code example:**

```typescript
function isString(x: unknown): x is string { return typeof x === 'string'; }
```

**Memory keywords:** Predicate, runtime, narrowing

### Q21. What is a discriminated union?

**Answer:** Members share a literal-valued discriminant that identifies their shape. Checking it narrows the value to the corresponding state.

**Practical example:** Represent loading and successful responses separately.

**Simple code example:**

```typescript
type State = { status: 'loading' } | { status: 'success'; data: number[] };
```

**Memory keywords:** Discriminant, state, union

### Q22. What are enums?

**Answer:** Enums define named constants; regular enums can emit runtime objects. Literal unions are often simpler if runtime enumeration is unnecessary.

**Practical example:** Define named severity levels.

**Simple code example:**

```typescript
enum Severity { Info = 'info', Error = 'error' }
```

**Memory keywords:** Enum, constants, runtime

### Q23. What are function overloads?

**Answer:** Multiple overload signatures describe supported calls, while one implementation handles them. Callers cannot directly rely on the implementation signature.

**Practical example:** Support numeric and string IDs with matching return types.

**Simple code example:**

```typescript
function id(x: string): string; function id(x: number): number; function id(x: string | number) { return x; }
```

**Memory keywords:** Overload, signature, implementation

### Q24. How do optional and default parameters differ?

**Answer:** Optional parameters allow omission; default parameters supply a value for omitted or undefined arguments. Defaults do not replace null.

**Practical example:** Provide a default query page size.

**Simple code example:**

```typescript
function page(size = 25) { return size; }
```

**Memory keywords:** Optional, default, undefined

### Q25. What are rest parameters?

**Answer:** Rest parameters gather remaining arguments into an array or tuple. Their element types constrain the accepted arguments.

**Practical example:** Build a numeric aggregation function.

**Simple code example:**

```typescript
function sum(...xs: number[]) { return xs.reduce((a,b) => a+b, 0); }
```

**Memory keywords:** Rest, variadic, array

## Intermediate and advanced type system (Q26–50)

### Q26. What are generics?

**Answer:** Generics parameterize types while preserving relationships between inputs and outputs. They reduce duplicated implementations without sacrificing type information.

**Practical example:** Return the same type received by a helper.

**Simple code example:**

```typescript
function identity<T>(x: T): T { return x; }
```

**Memory keywords:** Generic, parameter, relationship

### Q27. What are generic constraints?

**Answer:** Constraints require type arguments to satisfy a minimum contract. The implementation can safely use capabilities promised by that contract.

**Practical example:** Accept any record with a string ID.

**Simple code example:**

```typescript
function getId<T extends { id: string }>(x: T) { return x.id; }
```

**Memory keywords:** extends, capability, constraint

### Q28. What are generic defaults?

**Answer:** A default supplies a type argument when inference or explicit arguments do not provide one. It simplifies common uses without preventing specialization.

**Practical example:** Default a response wrapper to unknown.

**Simple code example:**

```typescript
type Payload<T = unknown> = { data: T };
```

**Memory keywords:** Default, inference, generic

### Q29. What is keyof?

**Answer:** keyof produces a type representing the keys of another type. It is useful for generic property access and configuration contracts.

**Practical example:** Restrict table columns to known properties.

**Simple code example:**

```typescript
type Key = keyof { id: string; rate: number };
```

**Memory keywords:** Keys, keyof, contract

### Q30. What is indexed access typing?

**Answer:** An indexed access type obtains the type of a property or group of properties. It avoids duplicating model field types.

**Practical example:** Derive a numeric metric type from its record.

**Simple code example:**

```typescript
type Rate = { id: string; rate: number }['rate'];
```

**Memory keywords:** Indexed access, property, derivation

### Q31. What does typeof do in a type context?

**Answer:** It retrieves the static type of a value or declaration. This differs from the runtime typeof operator and keeps related definitions synchronized.

**Practical example:** Derive settings from an existing object.

**Simple code example:**

```typescript
const defaults = { limit: 25 }; type Settings = typeof defaults;
```

**Memory keywords:** Type query, source, inference

### Q32. What are mapped types?

**Answer:** Mapped types transform properties by iterating over a union of keys. Many standard utility types use this mechanism.

**Practical example:** Create a nullable version of a record.

**Simple code example:**

```typescript
type Nullable<T> = { [K in keyof T]: T[K] | null };
```

**Memory keywords:** Mapped type, keys, transform

### Q33. What are conditional types?

**Answer:** Conditional types select a type based on an assignability test. They model type-level relationships without runtime branching.

**Practical example:** Extract a payload type from a wrapper.

**Simple code example:**

```typescript
type Payload<T> = T extends { data: infer D } ? D : never;
```

**Memory keywords:** Conditional, extends, infer

### Q34. What is infer?

**Answer:** infer introduces a type variable within a conditional matching pattern. It extracts a constituent type from a larger structure.

**Practical example:** Extract array element types.

**Simple code example:**

```typescript
type ElementOf<T> = T extends readonly (infer E)[] ? E : never;
```

**Memory keywords:** Infer, pattern, extraction

### Q35. What is distributive conditional typing?

**Answer:** A conditional type with a naked type parameter generally distributes over union members. Wrapping the checked types in tuples can suppress this behavior.

**Practical example:** Select string members of a union.

**Simple code example:**

```typescript
type Strings<T> = T extends string ? T : never;
```

**Memory keywords:** Distribution, conditional, union

### Q36. How do Partial and Required differ?

**Answer:** Partial makes properties optional; Required removes optional modifiers. Both operate on top-level properties rather than recursively transforming nested values.

**Practical example:** Derive a settings update payload.

**Simple code example:**

```typescript
type Patch = Partial<{ region: string; limit: number }>;
```

**Memory keywords:** Partial, Required, optionality

### Q37. How do Pick and Omit differ?

**Answer:** Pick selects properties while Omit excludes them. They derive static contracts but do not filter runtime objects.

**Practical example:** Describe a public user representation without its secret field.

**Simple code example:**

```typescript
type PublicUser = Omit<{ id: string; secret: string }, 'secret'>;
```

**Memory keywords:** Pick, Omit, projection

### Q38. What is Record?

**Answer:** Record maps a key type to a value type. A broad string key type does not guarantee that every runtime lookup exists.

**Practical example:** Provide a label for each known device state.

**Simple code example:**

```typescript
const labels: Record<'up' | 'down', string> = { up: 'Online', down: 'Offline' };
```

**Memory keywords:** Record, dictionary, keys

### Q39. How do Exclude and Extract differ?

**Answer:** Exclude removes union members assignable to another type; Extract retains them. They filter union members rather than object properties.

**Practical example:** Remove the running state from terminal statuses.

**Simple code example:**

```typescript
type Terminal = Exclude<'running' | 'done' | 'failed', 'running'>;
```

**Memory keywords:** Exclude, Extract, union filtering

### Q40. What is NonNullable?

**Answer:** NonNullable removes null and undefined from a static type. It does not perform a runtime check, so values still need appropriate guards.

**Practical example:** Derive the type of a successfully loaded string.

**Simple code example:**

```typescript
type Loaded = NonNullable<string | null | undefined>;
```

**Memory keywords:** Nullability, utility, narrowing

### Q41. How do ReturnType and Parameters help?

**Answer:** ReturnType extracts a function return type, while Parameters extracts its parameter tuple. They reduce duplication in wrappers and integrations.

**Practical example:** Reuse a service function's input signature.

**Simple code example:**

```typescript
type Args = Parameters<(id: string, limit: number) => void>;
```

**Memory keywords:** ReturnType, Parameters, tuple

### Q42. What is Awaited?

**Answer:** Awaited models recursive unwrapping of promise-like values. It helps derive the eventual result type of asynchronous APIs.

**Practical example:** Extract an asynchronous response payload.

**Simple code example:**

```typescript
type Result = Awaited<Promise<{ count: number }>>;
```

**Memory keywords:** Awaited, Promise, unwrapping

### Q43. What are template literal types?

**Answer:** They construct string types from literal patterns and unions. Very large combinations can increase complexity and checking cost.

**Practical example:** Define typed event names.

**Simple code example:**

```typescript
type MetricEvent = `metric:${'updated' | 'deleted'}`;
```

**Memory keywords:** Template, pattern, literal

### Q44. What is mapped type key remapping?

**Answer:** The as clause in a mapped type transforms or filters keys. It can build derived contracts with new naming conventions.

**Practical example:** Generate getter names from model properties.

**Simple code example:**

```typescript
type Getters<T> = { [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K] };
```

**Memory keywords:** Remapping, mapped, as

### Q45. What does as const do?

**Answer:** A const assertion prevents literal widening and produces readonly properties or tuples for literal expressions. It does not freeze runtime values.

**Practical example:** Preserve exact chart modes.

**Simple code example:**

```typescript
const modes = ['line', 'bar'] as const;
```

**Memory keywords:** Const assertion, readonly, literal

### Q46. What does satisfies do?

**Answer:** It checks compatibility with a target type without broadly replacing the expression's resulting inferred type. It does not validate values at runtime.

**Practical example:** Check a configuration dictionary while preserving useful inference.

**Simple code example:**

```typescript
const colors = { up: 'green', down: 'red' } satisfies Record<'up' | 'down', string>;
```

**Memory keywords:** Satisfies, inference, compatibility

### Q47. What is literal widening?

**Answer:** Mutable bindings and some contextual positions infer broader primitive types instead of exact literals. Precise annotations or const assertions can retain the literal type.

**Practical example:** Keep a status field typed as ready.

**Simple code example:**

```typescript
const state = { status: 'ready' } as const;
```

**Memory keywords:** Widening, inference, literal

### Q48. What are excess property checks?

**Answer:** Fresh object literals receive extra checks for unexpected properties in certain assignments. They do not provide a general exact-object guarantee.

**Practical example:** Catch misspelled settings fields at creation.

**Simple code example:**

```typescript
const options: { limit: number } = { limit: 25 };
```

**Memory keywords:** Fresh literal, excess, shape

### Q49. What is declaration merging?

**Answer:** Compatible declarations, such as interfaces with the same name, can combine. Conflicting non-function members must agree on type.

**Practical example:** Extend an existing settings contract in a controlled integration.

**Simple code example:**

```typescript
interface Settings { region: string }; interface Settings { limit: number };
```

**Memory keywords:** Merging, interface, augmentation

### Q50. What is an index signature?

**Answer:** It describes the value type of dynamically named properties. Missing keys need explicit handling, especially with broad string signatures.

**Practical example:** Store counts by device identifier.

**Simple code example:**

```typescript
type Counts = { [id: string]: number };
```

**Memory keywords:** Index, dictionary, dynamic

## Senior compiler and production engineering (Q51–75)

### Q51. What is strict mode in tsconfig?

**Answer:** strict enables a family of stronger type checks. I treat it as a baseline for new projects, while migrating legacy projects incrementally.

**Practical example:** Catch unsafe use of optional response values.

**Memory keywords:** Strict, compiler, safety

### Q52. What does noImplicitAny do?

**Answer:** It reports places where the compiler would otherwise infer implicit any under its rules. Explicit any remains possible and should be reviewed.

**Practical example:** Require meaningful types on service parameters.

**Simple code example:**

```typescript
function load(id: string) { return id; }
```

**Memory keywords:** Implicit any, inference, checking

### Q53. What does noUncheckedIndexedAccess do?

**Answer:** It adds undefined to certain indexed access types where existence is not guaranteed. This encourages explicit handling of missing array or dictionary entries.

**Practical example:** Handle a lookup for an unknown device.

**Simple code example:**

```typescript
const counts: Record<string, number> = {}; const rate = counts['missing'] ?? 0;
```

**Memory keywords:** Indexed access, missing, undefined

### Q54. What does exactOptionalPropertyTypes do?

**Answer:** It distinguishes omission from assigning undefined unless undefined is explicitly allowed. Reading an optional property can still produce undefined.

**Practical example:** Distinguish omitted patch fields from explicitly cleared fields.

**Simple code example:**

```typescript
type Patch = { name?: string | undefined };
```

**Memory keywords:** Optionality, omission, assignment

### Q55. What does useUnknownInCatchVariables do?

**Answer:** It makes unannotated catch variables unknown when enabled. JavaScript can throw values other than Error instances, so narrowing matters.

**Practical example:** Safely normalize unexpected exceptions.

**Simple code example:**

```typescript
try { throw 'failed'; } catch (e) { console.error(e instanceof Error ? e.message : String(e)); }
```

**Memory keywords:** Catch, unknown, error

### Q56. What is target in tsconfig?

**Answer:** target controls the output JavaScript syntax level and influences default library declarations. It does not automatically polyfill missing runtime APIs.

**Practical example:** Match emitted syntax to supported environments.

**Memory keywords:** Target, emit, runtime

### Q57. What is lib in tsconfig?

**Answer:** lib selects declaration sets for built-in and environment APIs. Declaring an API does not install it in a runtime.

**Practical example:** Include DOM types for browser modules but not unnecessarily in server-only projects.

**Memory keywords:** Library, DOM, ambient

### Q58. How do module and moduleResolution differ?

**Answer:** module governs module-related emit or interpretation, while moduleResolution controls how imports are located during checking. Both must match the actual runtime or bundler.

**Practical example:** Avoid imports that compile but fail when executed.

**Memory keywords:** Module format, resolution, host

### Q59. What are baseUrl and paths used for?

**Answer:** They affect module lookup. paths does not rewrite emitted imports, so other tools need compatible resolution when aliases remain in output.

**Practical example:** Align application aliases with the bundler.

**Memory keywords:** Alias, resolution, runtime

### Q60. What is isolatedModules?

**Answer:** It reports certain constructs that cannot safely be transformed in isolation by single-file transpilers. It is a diagnostic setting, not a transpiler.

**Practical example:** Use a fast build transform alongside separate type checking.

**Memory keywords:** Single-file, transpiler, diagnostics

### Q61. What does noEmit do?

**Answer:** It runs checking without writing JavaScript or declaration output. This is useful when another tool owns the build.

**Practical example:** Run a type-check step before merging changes.

**Memory keywords:** tsc, noEmit, CI

### Q62. What are declaration files?

**Answer:** Files ending in .d.ts describe type surfaces without implementing runtime behavior. Declarations must agree with the actual JavaScript library.

**Practical example:** Provide types for a legacy formatter.

**Simple code example:**

```typescript
declare function formatRate(value: number): string;
```

**Memory keywords:** Declaration, ambient, contract

### Q63. What is module augmentation?

**Answer:** It extends existing module declarations within merging rules. It does not implement the runtime behavior being described.

**Practical example:** Describe a plugin-added method after the plugin installs it.

**Memory keywords:** Augmentation, merging, runtime

### Q64. What is a type-only import?

**Answer:** import type imports declarations for type positions and is erased from emitted JavaScript. It clarifies runtime versus type dependencies.

**Practical example:** Import a domain interface without adding a runtime dependency.

**Simple code example:**

```typescript
import type { Device } from './types';
```

**Memory keywords:** Type import, erasure, dependency

### Q65. What are project references?

**Answer:** They express relationships between TypeScript projects and support structured builds. Composite projects enable dependency-aware compilation.

**Practical example:** Separate contracts from frontend and backend packages.

**Memory keywords:** Project graph, composite, build

### Q66. What is incremental compilation?

**Answer:** It saves compiler build information to reuse work across subsequent runs. Benefits depend on cache validity and the shape of the project.

**Practical example:** Reuse build state for unchanged packages.

**Memory keywords:** Incremental, build info, cache

### Q67. What does skipLibCheck trade off?

**Answer:** It skips checking declaration files for internal consistency while application use of those types remains checked. It saves time but may conceal declaration conflicts.

**Practical example:** Investigate duplicate dependency declarations instead of hiding every conflict.

**Memory keywords:** Declaration, performance, consistency

### Q68. How do private and protected members work?

**Answer:** They restrict access at compile time and affect class compatibility. JavaScript hash-prefixed private fields additionally enforce runtime privacy.

**Practical example:** Hide a service's mutable counter.

**Simple code example:**

```typescript
class Counter { #value = 0; next() { return ++this.#value; } }
```

**Memory keywords:** Private, protected, compatibility

### Q69. What is an abstract class?

**Answer:** An abstract class cannot be directly instantiated in checked TypeScript and can require subclass implementations. It may also contain shared behavior.

**Practical example:** Define a common parser contract.

**Simple code example:**

```typescript
abstract class Parser { abstract parse(input: string): unknown; }
```

**Memory keywords:** Abstract, subclass, contract

### Q70. How do implements and extends differ?

**Answer:** implements checks that a class satisfies a contract without adding members. extends establishes inheritance or extends an interface's structure.

**Practical example:** Require a concrete service to expose a load method.

**Simple code example:**

```typescript
interface Loader { load(): void }; class Service implements Loader { load() {} }
```

**Memory keywords:** Implements, extends, contract

### Q71. What is function parameter variance?

**Answer:** Compatibility depends on the direction of parameter assignability. strictFunctionTypes checks many function parameter positions contravariantly, with method exceptions.

**Practical example:** Avoid supplying a handler that requires a narrower event than the caller promises.

**Simple code example:**

```typescript
type Handler = (event: { id: string }) => void;
```

**Memory keywords:** Contravariance, callback, assignment

### Q72. What is covariance?

**Answer:** A covariant relationship preserves the direction of assignability, commonly in output positions. Mutable data structures require additional care.

**Practical example:** Use a detailed record producer where a basic producer is expected.

**Simple code example:**

```typescript
type Producer<T> = () => T;
```

**Memory keywords:** Covariance, output, substitution

### Q73. What is an assertion function?

**Answer:** An assertion signature narrows a value after the function returns normally. The implementation must fail rather than return if its asserted condition is false.

**Practical example:** Verify a required string before processing it.

**Simple code example:**

```typescript
function assertString(x: unknown): asserts x is string { if (typeof x !== 'string') throw Error('Expected string'); }
```

**Memory keywords:** Assertion signature, guard, throw

### Q74. How do you enforce exhaustive union handling?

**Answer:** Narrow every union member and pass remaining cases to a never-typed helper. Adding a new member then exposes incomplete handlers at compile time.

**Practical example:** Require every status to have a display strategy.

**Simple code example:**

```typescript
function unreachable(x: never): never { throw Error(String(x)); }
```

**Memory keywords:** Never, exhaustive, discriminant

### Q75. How do you troubleshoot slow type checking?

**Answer:** Measure with compiler diagnostics and traces before simplifying types. Large unions, recursion and repeated complex instantiation can be expensive.

**Practical example:** Reduce an expensive public generic after measuring it.

**Memory keywords:** Diagnostics, trace, instantiation

## Architect-level contracts and design (Q76–100)

### Q76. How should external API data be typed?

**Answer:** Treat untrusted data as unknown and validate its runtime shape before assigning a trusted domain type. Static annotations alone cannot protect against malformed data.

**Practical example:** Validate a device identifier from an API.

**Simple code example:**

```typescript
function parseId(x: unknown): string { if (typeof x !== 'string') throw Error('Invalid ID'); return x; }
```

**Memory keywords:** Unknown, validation, boundary

### Q77. How should DTOs and domain models differ?

**Answer:** DTOs model transport contracts; domain models represent business concepts. Explicit mappings isolate serialization details and API evolution.

**Practical example:** Convert wire timestamps into dates for domain logic.

**Simple code example:**

```typescript
type Wire = { at: string }; const toDomain = (x: Wire) => ({ at: new Date(x.at) });
```

**Memory keywords:** DTO, domain, mapping

### Q78. How can branded types prevent mixed identifiers?

**Answer:** A brand adds a distinguishing static property to otherwise compatible types. Trusted constructors or validation boundaries should establish branded values.

**Practical example:** Prevent passing a user ID as a device ID.

**Simple code example:**

```typescript
type DeviceId = string & { readonly __brand: 'DeviceId' };
```

**Memory keywords:** Brand, nominal-like, identity

### Q79. What is a type-safe result pattern?

**Answer:** A discriminated union explicitly models success and expected failure. Callers can handle both without treating every expected outcome as an exception.

**Practical example:** Return validation results from a filter parser.

**Simple code example:**

```typescript
type Result<T> = { ok: true; value: T } | { ok: false; error: string };
```

**Memory keywords:** Result, union, failure

### Q80. How should asynchronous service contracts be typed?

**Answer:** Expose Promise return types with meaningful resolved models. Rejections are not typed by Promise generics, so model expected failures or document them.

**Practical example:** Return typed metrics from a validated client.

**Simple code example:**

```typescript
interface MetricsService { load(id: string): Promise<number[]> }
```

**Memory keywords:** Promise, contract, failure

### Q81. How can generic tables remain type-safe?

**Answer:** Parameterize the row type and relate column accessors to it. Typed accessor functions also support derived or formatted cells.

**Practical example:** Define columns reusable across different record models.

**Simple code example:**

```typescript
type Column<T> = { title: string; value: (row: T) => string };
```

**Memory keywords:** Generic component, accessor, row

### Q82. How should component props model mutually exclusive choices?

**Answer:** Use discriminated unions instead of unrelated optional properties. This excludes invalid combinations during type checking.

**Practical example:** Require a URL for remote data and an array for local data.

**Simple code example:**

```typescript
type Props = { mode: 'remote'; url: string } | { mode: 'local'; data: number[] };
```

**Memory keywords:** Props, union, valid states

### Q83. How should UI event handlers be typed?

**Answer:** Use the framework or DOM event contract appropriate to the handler. Narrow generic targets before accessing element-specific properties.

**Practical example:** Read a value from a native input event.

**Simple code example:**

```typescript
function change(e: Event) { if (e.target instanceof HTMLInputElement) console.log(e.target.value); }
```

**Memory keywords:** Event, target, narrowing

### Q84. How do typed event maps improve pub/sub APIs?

**Answer:** Map each event name to its associated payload type and constrain publishing by that relationship. Runtime cleanup and validation still matter.

**Practical example:** Prevent publishing a string to a numeric event.

**Simple code example:**

```typescript
type Events = { rate: number; status: string }; declare function emit<K extends keyof Events>(key: K, value: Events[K]): void;
```

**Memory keywords:** Event map, keyof, generic

### Q85. How should state transitions be modeled?

**Answer:** Define finite states with discriminated unions and explicit transition functions. Types describe states, while transition rules enforce valid changes.

**Practical example:** Represent idle, loading and completed requests.

**Simple code example:**

```typescript
type RequestState = { state: 'idle' } | { state: 'loading' } | { state: 'done'; count: number };
```

**Memory keywords:** State machine, transition, union

### Q86. How should immutable nested data be typed?

**Answer:** Apply readonly properties and arrays at relevant levels. Deep readonly utilities must account for special objects and do not freeze actual values.

**Practical example:** Expose immutable chart points to consumers.

**Simple code example:**

```typescript
type Series = { readonly points: readonly { readonly value: number }[] };
```

**Memory keywords:** Readonly, nested, immutability

### Q87. How should application configuration be validated?

**Answer:** Define a static contract and validate environment-provided values during startup. Reject missing or invalid required values with clear errors.

**Practical example:** Reject an invalid API timeout before handling requests.

**Simple code example:**

```typescript
const timeout = Number(rawTimeout); if (!Number.isFinite(timeout) || timeout <= 0) throw Error('Invalid timeout');
```

**Memory keywords:** Config, startup, validation

### Q88. How can dependency injection use TypeScript contracts?

**Answer:** Define small interfaces for required capabilities and inject implementations explicitly. Structural typing makes lightweight test doubles easy to provide.

**Practical example:** Inject a request client into a loader.

**Simple code example:**

```typescript
interface Client { get(url: string): Promise<unknown> }; const makeLoader = (c: Client) => () => c.get('/metrics');
```

**Memory keywords:** Interface, injection, testability

### Q89. How should error contracts cross service boundaries?

**Answer:** Define stable error codes and safe public messages. Preserve causes internally and do not assume every thrown value is an Error instance.

**Practical example:** Map timeout and validation failures to distinct recovery actions.

**Simple code example:**

```typescript
type ApiError = { code: 'TIMEOUT' | 'INVALID'; message: string };
```

**Memory keywords:** Taxonomy, boundary, safety

### Q90. How can schema generation reduce duplicate types?

**Answer:** Generate contracts from an authoritative schema or derive types from runtime schemas where supported. Check schema drift and validate untrusted values.

**Practical example:** Regenerate a typed API client after a schema change.

**Memory keywords:** Schema, generation, drift

### Q91. How should shared types be versioned?

**Answer:** Treat exported types as public contracts and consider consumer behavior when assessing breaking changes. Coordinate releases and provide migration guidance.

**Practical example:** Introduce response changes without unexpectedly breaking consumers.

**Memory keywords:** Public contract, compatibility, versioning

### Q92. How can TypeScript support monorepo boundaries?

**Answer:** Separate packages by ownership and expose explicit public entry points. Project references, package exports and dependency rules can reinforce these boundaries.

**Practical example:** Keep domain contracts independent of UI internals.

**Memory keywords:** Monorepo, exports, ownership

### Q93. How should JavaScript migrate to TypeScript?

**Answer:** Migrate incrementally using allowJs or checkJs where useful and prioritize important boundaries. Tighten checking over time rather than masking problems with any.

**Practical example:** Convert API integration code before low-risk presentation utilities.

**Memory keywords:** Migration, allowJs, strictness

### Q94. How should untyped libraries be integrated?

**Answer:** Prefer maintained declarations or write a small accurate declaration or adapter. Validate actual behavior and avoid broad any exports.

**Practical example:** Wrap a legacy chart plugin in a typed interface.

**Simple code example:**

```typescript
interface ChartAdapter { resize(): void; dispose(): void }
```

**Memory keywords:** Adapter, declaration, boundary

### Q95. How do you prevent generic overengineering?

**Answer:** Introduce generics only when meaningful reuse or type relationships justify them. Concrete types are often easier to understand and maintain.

**Practical example:** Use a concrete rate formatter when no broader abstraction is needed.

**Simple code example:**

```typescript
const formatRate = (rate: number) => `${rate} Mbps`;
```

**Memory keywords:** Simplicity, reuse, abstraction

### Q96. How should type-level utilities be tested?

**Answer:** Use compile-time assertions and expected-error cases alongside runtime tests. Type tests catch contract regressions but not runtime defects.

**Practical example:** Ensure invalid identifier assignments are rejected by type checking.

**Simple code example:**

```typescript
type Id = string; // @ts-expect-error
const bad: Id = 123;
```

**Memory keywords:** Type test, expected error, regression

### Q97. How do you keep TypeScript builds reliable in CI?

**Answer:** Use reproducible dependencies, type checking, runtime tests and a production build. Transpilation-only tools must not silently replace type checking.

**Practical example:** Block incompatible contracts before merging changes.

**Memory keywords:** CI, noEmit, reproducibility

### Q98. How should type safety be governed across teams?

**Answer:** Review unsafe assertions, any at sensitive boundaries and exceptions to strictness. Use lint rules with documented, owned exceptions where necessary.

**Practical example:** Review unsafe API casts during code review.

**Memory keywords:** Governance, lint, exceptions

### Q99. How should TypeScript support security-sensitive code?

**Answer:** Use types to express validated inputs and required authorization context, but enforce security rules at runtime. Types are not an authorization mechanism.

**Practical example:** Require a verified tenant context before repository access.

**Simple code example:**

```typescript
type TenantContext = { tenantId: string }; interface Repo { load(ctx: TenantContext): Promise<unknown> }
```

**Memory keywords:** Authorization, validation, boundary

### Q100. How would you design TypeScript contracts for a large analytics platform?

**Answer:** Use focused domain models, validated API boundaries, typed reusable components and clear package ownership. Balance strictness with readable abstractions and measure build performance.

**Practical example:** Share query contracts while separating chart rendering and backend implementation.

**Memory keywords:** Domain, validation, architecture

