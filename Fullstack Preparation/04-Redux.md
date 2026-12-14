# Redux — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative snippets. Examples assume relevant imports and surrounding application declarations. Classic Redux APIs are covered to explain internals; Redux Toolkit is the recommended approach for modern Redux application setup and is covered separately. No output-prediction exercises.

## Fundamentals (Q1–25)

### Q1. What is Redux?

**Answer:** Redux is a predictable state container built around a store, actions and reducers. It centralizes state transitions so that shared application behavior is easier to trace and test.

**Practical example:** Manage shared dashboard filters across several screens.

**Simple code example:**

```javascript
const state = store.getState();
```

**Memory keywords:** Store, actions, reducers

### Q2. What are the three principles of Redux?

**Answer:** Redux describes a single source of truth, read-only state from the consumer's perspective, and changes expressed through pure reducers. These principles establish predictable state ownership and update flow.

**Practical example:** Represent a filter change as an action instead of mutating shared data.

**Simple code example:**

```javascript
store.dispatch({ type: 'filters/changed', payload: 'EU' });
```

**Memory keywords:** Single source, read-only, pure reducer

### Q3. What is a Redux store?

**Answer:** The store holds the current state and exposes dispatch, getState and subscribe. It is not a database and does not persist state automatically.

**Practical example:** Read the selected dashboard region.

**Simple code example:**

```javascript
const region = store.getState().filters.region;
```

**Memory keywords:** Store, snapshot, subscription

### Q4. What is a Redux action?

**Answer:** An action describes an event that occurred, normally as a plain object with a string type. Additional fields can carry information needed to process the event.

**Practical example:** Describe a user selecting a device.

**Simple code example:**

```javascript
const action = { type: 'devices/selected', payload: 'd1' };
```

**Memory keywords:** Event, type, payload

### Q5. What is an action creator?

**Answer:** An action creator is a function that constructs an action. It provides a consistent interface for callers but does not dispatch by itself unless designed to do so.

**Practical example:** Reuse the same filter event across several controls.

**Simple code example:**

```javascript
const selectRegion = region => ({ type: 'filters/selected', payload: region });
```

**Memory keywords:** Factory, action, consistency

### Q6. What is a reducer?

**Answer:** A reducer receives previous state and an action and returns the next state. It must avoid side effects and preserve state when an action is irrelevant.

**Practical example:** Update a selected time range.

**Simple code example:**

```javascript
function reducer(state = '1h', action) { return action.type === 'range/set' ? action.payload : state; }
```

**Memory keywords:** Previous state, action, next state

### Q7. Why must Redux reducers be pure?

**Answer:** Pure reducers produce predictable results for the same inputs and avoid externally observable side effects. This enables replay, testing and reliable debugging.

**Practical example:** Keep network requests outside a reducer.

**Simple code example:**

```javascript
const increment = (state = 0, action) => action.type === 'increment' ? state + 1 : state;
```

**Memory keywords:** Purity, determinism, replay

### Q8. What does dispatch do?

**Answer:** Dispatch sends an action through the configured dispatch pipeline. Core Redux synchronously invokes the reducer and notifies subscribers after the state update; middleware can extend that behavior.

**Practical example:** Dispatch a user preference change.

**Simple code example:**

```javascript
store.dispatch({ type: 'theme/changed', payload: 'dark' });
```

**Memory keywords:** Dispatch, reducer, notification

### Q9. What does getState do?

**Answer:** getState returns the current store state reference. Consumers must treat it as immutable, and it cannot be called while the reducer is executing.

**Practical example:** Read a filter before starting an external request.

**Simple code example:**

```javascript
const filters = store.getState().filters;
```

**Memory keywords:** Snapshot, read, immutable

### Q10. How does subscribe work?

**Answer:** subscribe registers a listener notified after dispatch completes in the core store. It returns an unsubscribe function, and listeners can read the current state.

**Practical example:** Connect a non-React status display to the store.

**Simple code example:**

```javascript
const unsubscribe = store.subscribe(() => render(store.getState()));
```

**Memory keywords:** Listener, unsubscribe, state

### Q11. What is unidirectional data flow?

**Answer:** Actions travel into the store, reducers calculate state, and subscribed views read the result. Views request further changes by dispatching events rather than editing the store directly.

**Practical example:** A filter selection updates both a chart and a table.

**Simple code example:**

```javascript
dispatch({ type: 'filters/set', payload: 'all' });
```

**Memory keywords:** Action, reducer, view

### Q12. Why is immutability important in Redux?

**Answer:** Immutable updates preserve old snapshots and create new references for changed branches. This enables efficient change detection and makes replay and memoization more reliable.

**Practical example:** Change a nested filter without altering the previous state.

**Simple code example:**

```javascript
const next = { ...state, filters: { ...state.filters, region: 'EU' } };
```

**Memory keywords:** Immutability, reference, history

### Q13. What is an initial state?

**Answer:** A reducer supplies an initial value when its state argument is undefined. This defines a predictable starting point and is required for independently combined reducers.

**Practical example:** Start a filter with a default region.

**Simple code example:**

```javascript
function region(state = 'all', action) { return state; }
```

**Memory keywords:** Default, initialization, reducer

### Q14. What should a reducer return for an unknown action?

**Answer:** It should return its existing state unchanged. Returning a new object unnecessarily creates identity changes, while returning undefined violates the reducer contract for combined reducers.

**Practical example:** Ignore actions belonging to other features.

**Simple code example:**

```javascript
function count(state = 0, action) { if (action.type === 'count/inc') return state + 1; return state; }
```

**Memory keywords:** Unknown action, identity, default

### Q15. What is combineReducers?

**Answer:** It constructs a root reducer from a mapping of slice reducers. Each slice receives its previous slice state and the same action, and the resulting state uses the mapping's keys.

**Practical example:** Combine filters and user preferences.

**Simple code example:**

```javascript
const rootReducer = combineReducers({ filters: filtersReducer, preferences: preferencesReducer });
```

**Memory keywords:** Root, slice, composition

### Q16. What is preloaded state?

**Answer:** It is the initial state supplied to the store at creation. It can hydrate previously saved or server-provided data; missing combined slices can still use reducer defaults.

**Practical example:** Initialize user preferences from a validated saved snapshot.

**Simple code example:**

```javascript
const preloaded = { preferences: { theme: 'dark' } };
```

**Memory keywords:** Hydration, initial state, preload

### Q17. What is a selector?

**Answer:** A selector is a function that reads or derives data from state. It separates state shape knowledge from consumers and provides a reusable query interface.

**Practical example:** Retrieve the selected time range.

**Simple code example:**

```javascript
const selectRange = state => state.filters.range;
```

**Memory keywords:** Read model, derivation, selector

### Q18. What is React Redux?

**Answer:** React Redux is the official React integration for Redux. It connects React components to a store and manages subscriptions and rendering behavior.

**Practical example:** Read shared filters in a React chart component.

**Simple code example:**

```javascript
const range = useSelector(state => state.filters.range);
```

**Memory keywords:** Integration, subscription, React

### Q19. What is Provider in React Redux?

**Answer:** Provider makes a store available to connected components through React context. Components beneath it can use React Redux hooks or connect.

**Practical example:** Supply the application store at the root.

**Simple code example:**

```jsx
<Provider store={store}><App /></Provider>
```

**Memory keywords:** Context, store, provider

### Q20. What does useSelector do?

**Answer:** useSelector subscribes to the store and extracts a selected value. By default it compares selected results using strict reference equality, unlike connect's default shallow comparison of mapped fields.

**Practical example:** Read a specific metric rather than the entire state.

**Simple code example:**

```javascript
const count = useSelector(state => state.metrics.count);
```

**Memory keywords:** Selector, subscription, equality

### Q21. What does useDispatch do?

**Answer:** useDispatch returns the store's dispatch function. Its reference is stable while the same store instance remains in the Provider.

**Practical example:** Dispatch a filter event from a click handler.

**Simple code example:**

```javascript
const dispatch = useDispatch(); const reset = () => dispatch({ type: 'filters/reset' });
```

**Memory keywords:** Dispatch, hook, event

### Q22. What is connect?

**Answer:** connect creates a wrapper that maps store state and dispatch-related behavior into component props. It remains useful for existing applications and class components.

**Practical example:** Connect a legacy status component.

**Simple code example:**

```javascript
const Connected = connect(state => ({ status: state.status }))(Status);
```

**Memory keywords:** HOC, mapping, props

### Q23. How does Redux differ from local component state?

**Answer:** Redux is suitable for shared state requiring coordination or traceable transitions; local state is simpler for behavior owned by a single component. Not every value belongs in a global store.

**Practical example:** Keep a tooltip open flag local and share workspace filters globally.

**Simple code example:**

```javascript
const [open, setOpen] = useState(false);
```

**Memory keywords:** Local, global, ownership

### Q24. How does Redux differ from Context?

**Answer:** Context distributes a value through a tree, while Redux provides a state transition model, store subscriptions and an extensible dispatch pipeline. Context can work well for simpler shared values.

**Practical example:** Use Context for theme and Redux for complex cross-feature state.

**Simple code example:**

```javascript
const Theme = createContext('light');
```

**Memory keywords:** Context, store, transitions

### Q25. When should Redux be avoided?

**Answer:** Avoid it when state is mostly local or server-state caching is the main problem and simpler tools suffice. Redux adds architectural concepts and maintenance that should be justified.

**Practical example:** Keep a standalone form in component state.

**Simple code example:**

```javascript
const [name, setName] = useState('');
```

**Memory keywords:** Scope, simplicity, trade-off

## Intermediate store internals and middleware (Q26–50)

### Q26. What happens internally during core dispatch?

**Answer:** Core dispatch validates the action, invokes the root reducer synchronously, stores the result and notifies the current subscriber snapshot. Middleware can wrap this core operation.

**Practical example:** Trace an action from a click to a subscriber notification.

**Simple code example:**

```javascript
store.dispatch({ type: 'filters/reset' });
```

**Memory keywords:** Validation, reduce, notify

### Q27. Can a reducer dispatch another action?

**Answer:** No, core Redux prevents dispatch while a reducer is executing. Reducers calculate state; follow-up actions belong in middleware, event handlers or other external orchestration.

**Practical example:** Trigger an API request after a user action outside the reducer.

**Memory keywords:** Reentrancy, purity, middleware

### Q28. Can dispatch be called inside a subscriber?

**Answer:** Yes, after the reducer has finished, but unconditional dispatch can create an infinite loop. Subscribers should use explicit guards and avoid complex orchestration when middleware is clearer.

**Practical example:** Dispatch a one-time initialization event only when a condition first becomes true.

**Memory keywords:** Subscription, nested dispatch, guard

### Q29. How does Redux handle subscription changes during dispatch?

**Answer:** The core store snapshots subscriptions for a dispatch before notification. Subscribe or unsubscribe changes do not alter that notification snapshot but affect subsequent dispatches, including nested dispatches.

**Practical example:** Remove a listener without corrupting iteration over current listeners.

**Memory keywords:** Snapshot, listener, nested dispatch

### Q30. What is Redux middleware?

**Answer:** Middleware wraps dispatch to inspect, transform, delay or handle dispatched values before forwarding them. It enables logging, async workflows and cross-cutting policies without putting effects in reducers.

**Practical example:** Log action types during development.

**Simple code example:**

```javascript
const logger = () => next => action => { console.log(action.type); return next(action); };
```

**Memory keywords:** Dispatch pipeline, side effect, next

### Q31. What is the middleware signature?

**Answer:** A middleware receives an API containing getState and dispatch, then next, then the dispatched value. This layered structure allows composition around the rest of the pipeline.

**Practical example:** Read state before and after forwarding an action.

**Simple code example:**

```javascript
const audit = ({ getState }) => next => action => { const result = next(action); console.log(getState()); return result; };
```

**Memory keywords:** Store API, next, action

### Q32. What is the difference between next and dispatch inside middleware?

**Answer:** next forwards to the following middleware or core dispatch; dispatch starts again at the beginning of the composed pipeline. Re-dispatching the same action without a guard may recurse indefinitely.

**Practical example:** Dispatch a distinct completion action after forwarding a request event.

**Simple code example:**

```javascript
const follow = ({ dispatch }) => next => action => { const r = next(action); if (action.type === 'start') dispatch({ type: 'started' }); return r; };
```

**Memory keywords:** Forward, restart, recursion

### Q33. Why does middleware order matter?

**Answer:** Middleware is composed in an ordered pipeline. An earlier layer can transform or consume a value before later layers see it, so logging, validation and async handling may observe different events.

**Practical example:** Place function-handling middleware before a logger that assumes plain actions.

**Memory keywords:** Order, composition, interception

### Q34. What should middleware return?

**Answer:** Normally return the value from next(action) unless intentionally defining different semantics. Callers may depend on dispatch return values, especially with async middleware.

**Practical example:** Preserve a thunk's returned promise through a logging wrapper.

**Simple code example:**

```javascript
const pass = () => next => action => next(action);
```

**Memory keywords:** Return value, dispatch contract, composition

### Q35. What is a thunk?

**Answer:** A thunk is a function dispatched through thunk middleware, which calls it with dispatch and getState and optionally an extra argument. It can perform asynchronous or conditional logic.

**Practical example:** Fetch a dashboard summary and dispatch its result.

**Simple code example:**

```javascript
const load = () => async dispatch => { const data = await api.load(); dispatch({ type: 'data/loaded', payload: data }); };
```

**Memory keywords:** Thunk, async, dispatch

### Q36. How do thunk and saga approaches differ?

**Answer:** Thunks express orchestration as functions; saga middleware uses generator-based effects and dedicated orchestration patterns. Choose based on cancellation, workflow complexity, team skills and maintenance costs.

**Practical example:** Use a thunk for a simple request and consider saga for coordinated long-running workflows.

**Memory keywords:** Thunk, saga, orchestration

### Q37. What is a store enhancer?

**Answer:** An enhancer wraps store creation to extend store behavior or APIs. applyMiddleware is an enhancer factory, while individual middleware wraps dispatch.

**Practical example:** Integrate an instrumentation enhancer around the store.

**Memory keywords:** Enhancer, store creation, extension

### Q38. What does applyMiddleware do?

**Answer:** It composes middleware into the store's dispatch pipeline. In classic Redux it is supplied as a store enhancer; modern setup tools configure middleware through their own store APIs.

**Practical example:** Attach a development logger to a classic example store.

**Simple code example:**

```javascript
const enhancer = applyMiddleware(logger);
```

**Memory keywords:** Enhancer, pipeline, middleware

### Q39. What does compose do in Redux?

**Answer:** compose combines functions right to left so each result becomes the next function's input. It is useful for composing compatible enhancers or function wrappers.

**Practical example:** Combine two compatible store enhancers.

**Simple code example:**

```javascript
const combined = compose(enhancerA, enhancerB);
```

**Memory keywords:** Composition, right to left, enhancer

### Q40. What is replaceReducer?

**Answer:** It replaces the store's active root reducer and dispatches an internal action to initialize newly introduced reducer state. It supports code splitting and development tooling but requires careful state-shape management.

**Practical example:** Add a report reducer after loading a feature.

**Simple code example:**

```javascript
store.replaceReducer(combineReducers({ ...existingReducers, reports: reportsReducer }));
```

**Memory keywords:** Dynamic reducer, initialization, code split

### Q41. Why does combineReducers call every slice reducer?

**Answer:** The root reducer forwards each action to all registered slice reducers because multiple slices may respond to the same event. Unchanged slices should preserve their references.

**Practical example:** Reset filters and preferences in response to a logout event.

**Memory keywords:** Broadcast, slice, shared event

### Q42. How does combineReducers detect changes?

**Answer:** It compares each returned slice with the previous slice by reference and also considers changes in the root's expected key count. If no relevant change occurs, it can return the previous root reference.

**Practical example:** Avoid rebuilding the root state for unrelated actions.

**Memory keywords:** Reference equality, root, bailout

### Q43. How can several reducers respond to one action?

**Answer:** An action represents an event and is not restricted to one slice. Each relevant reducer can independently update its part of state from the same event.

**Practical example:** Clear selected records and filters when a workspace closes.

**Simple code example:**

```javascript
const closeWorkspace = () => ({ type: 'workspace/closed' });
```

**Memory keywords:** Event, independent slices, coordination

### Q44. What is action naming best practice?

**Answer:** Use meaningful domain-prefixed event names to communicate what happened and prevent accidental collisions. Consistency matters more than a particular naming syntax.

**Practical example:** Distinguish selecting a device from loading a device list.

**Simple code example:**

```javascript
const type = 'devices/selectionChanged';
```

**Memory keywords:** Domain, event, namespace

### Q45. Why should Redux state generally be serializable?

**Answer:** Serializable state and actions work better with persistence, replay, logging and debugging tools. Core Redux does not enforce full serializability, but nonserializable values require deliberate handling.

**Practical example:** Store a timestamp string instead of a live connection object.

**Simple code example:**

```javascript
const status = { connectedAt: new Date().toISOString() };
```

**Memory keywords:** Serialization, replay, tooling

### Q46. What is the purpose of action payload and metadata?

**Answer:** Payload conventionally holds event data; metadata can describe request identity or other context. These fields are conventions, not required by core Redux.

**Practical example:** Attach a request ID to a load completion event.

**Simple code example:**

```javascript
const action = { type: 'metrics/loaded', payload: rows, meta: { requestId } };
```

**Memory keywords:** Payload, metadata, request ID

### Q47. What is normalized Redux state?

**Answer:** Normalization stores entities by identifier and represents relationships through IDs. It reduces duplication and makes updates to shared entities more consistent.

**Practical example:** Store devices once even when several widgets reference them.

**Simple code example:**

```javascript
const devices = { ids: ['d1'], byId: { d1: { id: 'd1', name: 'Router' } } };
```

**Memory keywords:** Entities, IDs, normalization

### Q48. What is structural sharing in Redux?

**Answer:** Immutable updates replace only changed containers and keep references to unchanged branches. This supports efficient selectors without copying the entire application state.

**Practical example:** Rename one device while preserving unrelated device records.

**Simple code example:**

```javascript
const next = { ...state, byId: { ...state.byId, [id]: { ...state.byId[id], name } } };
```

**Memory keywords:** Immutable, changed path, identity

### Q49. What is derived data in a Redux selector?

**Answer:** Derived data is computed from existing state rather than stored as an independent source of truth. Memoize expensive calculations where stable inputs make it useful.

**Practical example:** Compute the number of devices currently online.

**Simple code example:**

```javascript
const selectOnlineCount = state => state.devices.ids.filter(id => state.devices.byId[id].online).length;
```

**Memory keywords:** Derivation, selector, consistency

### Q50. What is a memoized selector?

**Answer:** A memoized selector reuses a computed result when its configured input comparisons allow reuse. Libraries such as Reselect support this pattern; caching behavior depends on the memoizer and version.

**Practical example:** Avoid regrouping rows when their reference remains unchanged.

**Simple code example:**

```javascript
const selectTotal = createSelector([s => s.rows], rows => rows.reduce((n, r) => n + r.bytes, 0));
```

**Memory keywords:** Reselect, inputs, cache

## Senior performance and production troubleshooting (Q51–75)

### Q51. Why can useSelector cause unnecessary rerenders?

**Answer:** Its default selected-value comparison is strict equality. Returning a fresh object or array on each evaluation can trigger updates even when the underlying values have not changed.

**Practical example:** Avoid allocating a new combined filter object for every action.

**Simple code example:**

```javascript
const region = useSelector(s => s.filters.region);
```

**Memory keywords:** Identity, subscription, rerender

### Q52. When should shallowEqual be used?

**Answer:** shallowEqual compares top-level fields and can help when a selector returns a small object with stable field values. It does not make nested mutations safe or replace expensive derivation memoization.

**Practical example:** Select two related primitive preferences.

**Simple code example:**

```javascript
const prefs = useSelector(s => ({ theme: s.theme, region: s.region }), shallowEqual);
```

**Memory keywords:** Shallow comparison, stable fields, selector

### Q53. Why should selectors avoid side effects?

**Answer:** Selectors can run repeatedly and at times determined by the integration. Pure selectors produce consistent values and avoid duplicate network calls, mutations or logging effects.

**Practical example:** Derive a label without dispatching an action from a selector.

**Simple code example:**

```javascript
const selectLabel = s => s.device.name.toUpperCase();
```

**Memory keywords:** Purity, repeated evaluation, derivation

### Q54. How should Reselect input selectors be designed?

**Answer:** Input selectors should usually perform simple extraction and return stable references. Put expensive transformation in the result function so memoization can avoid repeating it.

**Practical example:** Group device records only when the records input changes.

**Simple code example:**

```javascript
const selectGroups = createSelector([s => s.devices], devices => groupByRegion(devices));
```

**Memory keywords:** Stable input, result function, memo

### Q55. What is a parameterized selector?

**Answer:** It receives state plus an additional argument such as an entity ID. Ensure its memoization strategy fits argument patterns and instance lifetimes.

**Practical example:** Select a device by ID from normalized state.

**Simple code example:**

```javascript
const selectDevice = (state, id) => state.devices.byId[id];
```

**Memory keywords:** Parameter, ID, lookup

### Q56. When should selector factories be used?

**Answer:** Factories create independent selector instances, useful when different consumers need isolated caches or lifetimes. They are not necessary for every selector, especially with memoizers suited to multiple arguments.

**Practical example:** Give independent expensive chart panels separate selector instances.

**Simple code example:**

```javascript
const makeSelectRows = () => createSelector([s => s.rows, (_, id) => id], (rows, id) => rows.filter(r => r.deviceId === id));
```

**Memory keywords:** Factory, cache, instance

### Q57. How do you profile Redux-driven React updates?

**Answer:** Measure React commits, inspect dispatched actions and examine selected-value changes. Determine whether the bottleneck is dispatch frequency, reducer work, selector computation or rendering.

**Practical example:** Find why an unrelated refresh action rerenders a chart.

**Memory keywords:** Profiler, actions, selector

### Q58. How do you diagnose accidental state mutation?

**Answer:** Compare references and snapshots, use development checks or deep-freeze fixtures, and inspect reducers for in-place writes. Mutation can prevent change detection or corrupt previous snapshots.

**Practical example:** Catch an in-place sort of an array stored in Redux.

**Simple code example:**

```javascript
const sorted = [...state.rows].sort(compareRows);
```

**Memory keywords:** Mutation, snapshot, freeze

### Q59. Why is deep cloning every Redux update inefficient?

**Answer:** Deep cloning replaces unchanged references, increases allocation and defeats useful memoization. Copy only changed paths or use a suitable immutable-update helper.

**Practical example:** Update one filter without recreating a large entity dictionary.

**Simple code example:**

```javascript
return { ...state, range: action.payload };
```

**Memory keywords:** Structural sharing, allocations, identity

### Q60. How should large datasets be kept out of Redux?

**Answer:** Store compact query results, entity indexes or references only when justified, and use appropriate server-state or streaming layers for large data. Avoid treating the store as a raw telemetry warehouse.

**Practical example:** Keep aggregated chart points instead of millions of packets.

**Memory keywords:** Memory budget, aggregation, ownership

### Q61. How should frequent streaming updates be handled?

**Answer:** Coalesce or batch compatible updates, cap retained history and select only data required by each view. Preserve accuracy and ordering requirements rather than dropping important events blindly.

**Practical example:** Dispatch aggregated traffic samples at a suitable display cadence.

**Simple code example:**

```javascript
store.dispatch({ type: 'samples/batchReceived', payload: batch });
```

**Memory keywords:** Batch, frequency, bounded history

### Q62. Does Redux batching eliminate reducer calls?

**Answer:** React rendering batches can reduce commits, but each separate core dispatch still invokes the reducer. Combining events changes the action model and should be done intentionally.

**Practical example:** Use one batch event for related samples when semantically appropriate.

**Memory keywords:** Batching, dispatch, render

### Q63. How do you model async request states in Redux?

**Answer:** Represent loading, success, failure and relevant request identity explicitly. Separate background refresh from initial loading when users should retain existing data.

**Practical example:** Track a request without clearing the current chart on refresh.

**Simple code example:**

```javascript
const initial = { status: 'idle', data: null, error: null, requestId: null };
```

**Memory keywords:** Lifecycle, status, request ID

### Q64. How do you prevent async race conditions in Redux?

**Answer:** Track request identity or query keys and ignore stale completions. Cancel obsolete work outside the reducer when possible.

**Practical example:** Prevent an old range response from overwriting the current one.

**Simple code example:**

```javascript
if (action.meta.requestId !== state.requestId) return state;
```

**Memory keywords:** Race, freshness, identity

### Q65. How should request cancellation be integrated?

**Answer:** Keep AbortController or other cancellation handles outside serializable Redux state, and pass signals through the async layer. Dispatch relevant lifecycle events without assuming cancellation stops all remote work.

**Practical example:** Abort obsolete traffic requests when filters change.

**Simple code example:**

```javascript
const controller = new AbortController(); fetch(url, { signal: controller.signal });
```

**Memory keywords:** Abort, lifecycle, side effect

### Q66. How should retries be handled in Redux workflows?

**Answer:** Keep retry decisions, delays and network calls in an async orchestration layer. Use bounded attempts, backoff and operation-aware retry policies while reducers record observable state.

**Practical example:** Retry a transient failed read without blocking the UI.

**Memory keywords:** Retry, backoff, orchestration

### Q67. How should optimistic updates be implemented?

**Answer:** Apply an anticipated change, retain enough information for reconciliation and handle server rejection. Concurrent edits need conflict-aware rollback rather than blindly restoring an old snapshot.

**Practical example:** Show a renamed device while the save request is pending.

**Simple code example:**

```javascript
dispatch({ type: 'devices/renameRequested', payload: { id, name, mutationId } });
```

**Memory keywords:** Optimistic, rollback, conflict

### Q68. How should errors be stored in Redux?

**Answer:** Store a serializable, safe error representation that supports UI recovery. Keep raw exceptions and sensitive diagnostic data in appropriate monitoring channels.

**Practical example:** Display an actionable error for a failed chart request.

**Simple code example:**

```javascript
const error = { code: 'TIMEOUT', message: 'Request timed out' };
```

**Memory keywords:** Error code, serialization, privacy

### Q69. How do you debug Redux with DevTools?

**Answer:** Inspect action order, state changes and relevant timing to understand behavior. Replay or time travel helps with pure state transitions but does not undo real external effects.

**Practical example:** Identify the action that unexpectedly reset a filter.

**Memory keywords:** DevTools, action history, replay

### Q70. What is time-travel debugging?

**Answer:** It revisits recorded state transitions or snapshots to inspect earlier application states. It relies on predictable reducers and cannot automatically reverse external writes or network requests.

**Practical example:** Review the state before a mistaken selection action.

**Memory keywords:** Replay, snapshot, deterministic

### Q71. How should reducers be unit-tested?

**Answer:** Call the reducer with known state and actions and assert the returned value and immutability. Include unknown actions and boundary cases.

**Practical example:** Verify that a reset returns the expected default.

**Simple code example:**

```javascript
expect(reducer('EU', { type: 'range/reset' })).toBe('1h'); // assuming this reset contract
```

**Memory keywords:** Reducer test, action, immutability

### Q72. How should selectors be tested?

**Answer:** Use representative state fixtures and assert derived results. Where memoization matters, test stable input references and expected result reuse without coupling tests to unnecessary internals.

**Practical example:** Verify that only online devices are selected.

**Simple code example:**

```javascript
expect(selectOnlineCount(fixture)).toBe(2);
```

**Memory keywords:** Fixture, derivation, cache

### Q73. How should middleware be tested?

**Answer:** Provide controlled dispatch, getState and next functions, then verify forwarding, returned values and expected side effects. Integration tests can validate the actual ordering with a configured store.

**Practical example:** Ensure a logger forwards every valid action exactly once.

**Simple code example:**

```javascript
const result = middleware(api)(next)(action);
```

**Memory keywords:** Middleware test, forwarding, contract

### Q74. How should React Redux integration tests be designed?

**Answer:** Render components with a fresh real store per test and interact through user-facing controls. Mock external services when needed rather than replacing every selector and dispatch hook.

**Practical example:** Verify changing a filter updates both a table and chart.

**Simple code example:**

```jsx
render(<Provider store={testStore}><Dashboard /></Provider>);
```

**Memory keywords:** Integration, fresh store, behavior

### Q75. How do you measure Redux performance improvements?

**Answer:** Establish a representative baseline for dispatch rate, selector cost, memory and rendering latency. Compare equivalent workloads and verify functional behavior after optimization.

**Practical example:** Measure chart responsiveness before and after normalizing records.

**Memory keywords:** Baseline, dispatch, profiling

## Architect-level state management (Q76–100)

### Q76. How should Redux features be organized?

**Answer:** Organize reducers, actions and selectors around domain features with explicit public interfaces. Shared infrastructure should not make every feature depend on every other feature.

**Practical example:** Keep devices, filters and workspaces in separate modules.

**Memory keywords:** Feature, cohesion, boundary

### Q77. How should global state ownership be decided?

**Answer:** Use Redux for state that genuinely needs cross-feature coordination or traceability. Keep transient component state and remote-data caching in appropriate owners rather than duplicating everything.

**Practical example:** Share workspace selection but keep an individual tooltip local.

**Memory keywords:** Ownership, scope, coordination

### Q78. How should server state and Redux client state coexist?

**Answer:** Server state has freshness, invalidation and synchronization concerns; client state describes local application choices. Assign each a single authoritative owner and avoid mirroring data without a clear reason.

**Practical example:** Store filter preferences in Redux and fetched traffic results in a query cache.

**Memory keywords:** Server state, client state, single source

### Q79. How should a Redux state schema evolve?

**Answer:** Treat persisted and consumed state shapes as contracts. Use deliberate migrations, compatible selectors and tests rather than exposing internal shapes throughout the application.

**Practical example:** Rename a preference field through a migration and stable selector.

**Memory keywords:** Schema, migration, compatibility

### Q80. How should persistence be designed?

**Answer:** Persist only a carefully selected subset of state with versioning, validation and appropriate storage controls. Rehydrate through a defined process and avoid storing sensitive session information unnecessarily.

**Practical example:** Save a user's preferred chart mode rather than every query result.

**Simple code example:**

```javascript
const saved = JSON.stringify({ version: 1, chartMode: state.preferences.chartMode });
```

**Memory keywords:** Persistence, version, allowlist

### Q81. How should state be reset on logout?

**Answer:** Clear user-specific and tenant-specific state at the appropriate boundary, cancel related asynchronous work and remove sensitive cached data. A shared logout event can coordinate reducers.

**Practical example:** Reset workspace selection and private record caches.

**Simple code example:**

```javascript
store.dispatch({ type: 'session/loggedOut' });
```

**Memory keywords:** Logout, reset, isolation

### Q82. How should multi-tenant Redux state be isolated?

**Answer:** Include tenant identity in relevant state ownership and request keys, discard obsolete completions after switches and clear sensitive data. Server authorization remains mandatory.

**Practical example:** Prevent cached records from a previous workspace appearing in the new one.

**Simple code example:**

```javascript
const key = JSON.stringify([tenantId, queryId]);
```

**Memory keywords:** Tenant, cache key, authorization

### Q83. Why is frontend Redux state not a security boundary?

**Answer:** Users can inspect and modify browser state and dispatch behavior. Server-side authorization and validation must enforce access rules regardless of hidden UI or stored flags.

**Practical example:** Do not trust an isAdmin field as proof of server permission.

**Memory keywords:** Trust boundary, authorization, browser

### Q84. How should sensitive Redux data be handled?

**Answer:** Minimize storing secrets or personal data in shared state, logs and persistence. Define retention and redaction policies and use appropriate authentication mechanisms.

**Practical example:** Avoid putting access tokens in logged action payloads.

**Memory keywords:** Privacy, redaction, minimization

### Q85. How should Redux logging work in production?

**Answer:** Capture only necessary event categories and diagnostic context, with redaction, sampling and bounded overhead. Avoid logging entire action payloads or state snapshots by default.

**Practical example:** Record a failed request ID without exposing returned customer records.

**Simple code example:**

```javascript
report({ type: action.type, requestId: action.meta?.requestId });
```

**Memory keywords:** Observability, sampling, privacy

### Q86. How should Redux support code splitting?

**Answer:** Load feature code and its reducer when needed through a controlled registration mechanism. Ensure initialization, duplicate registration and state removal policies are explicit.

**Practical example:** Register a report reducer when the report route loads.

**Simple code example:**

```javascript
store.replaceReducer(combineReducers({ ...reducers, reports: reportsReducer }));
```

**Memory keywords:** Code splitting, registration, initialization

### Q87. How should dynamic reducer removal be handled?

**Answer:** Define whether state should be preserved or discarded when a feature unloads. Rebuild the reducer registry carefully and account for pending async work and persistence.

**Practical example:** Remove temporary investigation state when leaving a workspace.

**Memory keywords:** Reducer registry, cleanup, retention

### Q88. How should Redux be used with server-side rendering?

**Answer:** Create a separate store for each server request to avoid cross-user state leakage. Serialize only safe initial state and hydrate the matching client store.

**Practical example:** Initialize each rendered page with its own validated preferences.

**Memory keywords:** Per-request store, hydration, isolation

### Q89. How should multiple Redux stores be handled?

**Answer:** A single store is the normal application default; separate stores may be justified by independently owned embedded applications. Define explicit integration boundaries rather than silently sharing incompatible contexts.

**Practical example:** Isolate an embedded widget from a host application when necessary.

**Memory keywords:** Store ownership, isolation, integration

### Q90. How should microfrontends share Redux state?

**Answer:** Prefer explicit contracts or events across independently deployed features. A shared store can introduce versioning and coupling risks, so establish ownership and compatibility if it is genuinely needed.

**Practical example:** Publish workspace changes without exposing a host application's internal state shape.

**Memory keywords:** Microfrontend, contract, coupling

### Q91. How should action contracts be versioned across teams?

**Answer:** Use domain event names with documented payload semantics and ownership. Coordinate breaking changes, particularly when independently deployed consumers observe the same event.

**Practical example:** Evolve a workspace selection event without breaking existing reducers.

**Memory keywords:** Event schema, ownership, compatibility

### Q92. How do you model workflows without creating giant reducers?

**Answer:** Separate state transitions by domain, represent explicit states and coordinate side effects outside reducers. A state machine or dedicated orchestration layer can clarify complex workflows.

**Practical example:** Manage a multi-step export job with explicit lifecycle events.

**Simple code example:**

```javascript
const job = { status: 'queued', jobId: 'j1' };
```

**Memory keywords:** State machine, transition, orchestration

### Q93. How should Redux handle undo and redo?

**Answer:** Track bounded previous and future snapshots or reversible domain operations. Define which actions are undoable and distinguish local state reversal from external side effects.

**Practical example:** Undo a local chart layout edit without claiming to reverse a server write.

**Simple code example:**

```javascript
const history = { past: [], present: layout, future: [] };
```

**Memory keywords:** History, undo, bounded memory

### Q94. How should real-time event ordering be represented?

**Answer:** Keep sequence or version information where required, deduplicate repeated events and define gap recovery. Reducers should apply deterministic transitions to already validated events.

**Practical example:** Ignore duplicate samples and request a fresh snapshot after a detected gap.

**Simple code example:**

```javascript
if (action.payload.seq <= state.lastSeq) return state;
```

**Memory keywords:** Sequence, deduplication, recovery

### Q95. How should Redux and URL state interact?

**Answer:** Choose one authoritative owner for shareable navigation parameters and synchronize changes through explicit boundaries. Avoid bidirectional effects that continuously dispatch and rewrite the URL.

**Practical example:** Restore the selected time range from a shared link.

**Simple code example:**

```javascript
const range = new URLSearchParams(location.search).get('range') ?? '1h';
```

**Memory keywords:** URL, source of truth, synchronization

### Q96. How can dependency injection improve Redux workflows?

**Answer:** Inject API clients or other collaborators into middleware and async actions so domain logic is not tied to global instances. This improves testing and deployment configuration.

**Practical example:** Provide a fake metrics client to a thunk in tests.

**Simple code example:**

```javascript
const load = () => async (dispatch, getState, api) => dispatch({ type: 'loaded', payload: await api.load() });
```

**Memory keywords:** Injection, thunk extra argument, testability

### Q97. How should Redux be typed in a TypeScript application?

**Answer:** Derive RootState and AppDispatch from the configured store and use typed integration hooks. Type contracts should follow actual middleware behavior rather than manually duplicating store definitions.

**Practical example:** Ensure a feature selector accepts the real state shape.

**Simple code example:**

```typescript
type RootState = ReturnType<typeof store.getState>; type AppDispatch = typeof store.dispatch;
```

**Memory keywords:** RootState, AppDispatch, inference

### Q98. How should legacy Redux applications be modernized?

**Answer:** Migrate incrementally toward supported store setup and immutable reducer utilities while preserving action semantics and tests. Modern Redux Toolkit is recommended for production setup; classic APIs remain useful for understanding the underlying model.

**Practical example:** Modernize one feature reducer and validate its behavior before migrating the next.

**Memory keywords:** Migration, compatibility, Redux Toolkit

### Q99. How do you govern Redux architecture across teams?

**Answer:** Define ownership, naming conventions, selector contracts, serializability expectations and performance budgets. Review new global state and shared events for coupling and lifecycle implications.

**Practical example:** Require a clear ownership rationale for a new global entity cache.

**Memory keywords:** Governance, contracts, review

### Q100. How would you design Redux state for a large analytics dashboard?

**Answer:** I would keep shared filters, workspace context and coordinated UI transitions in Redux, normalize entities when appropriate, and use dedicated remote-data ownership for query results. I would measure selector and rendering costs, enforce cancellation and isolation boundaries, and keep raw data volume bounded.

**Practical example:** Support independent widgets with stable selectors, scoped loading states and explicit workspace reset events.

**Memory keywords:** Architecture, ownership, performance

