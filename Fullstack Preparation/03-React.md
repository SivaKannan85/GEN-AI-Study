# React — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative React snippets. Some examples assume surrounding component declarations, React imports, application helpers or framework support. No output-prediction exercises.

## Fundamentals (Q1–25)

### Q1. What is React?

**Answer:** React is a library for building user interfaces from components. It describes the UI as a function of state and props, and coordinates updates to the host environment.

**Practical example:** Build a dashboard from reusable panels.

**Simple code example:**

```jsx
function App() { return <h1>Dashboard</h1>; }
```

**Memory keywords:** Declarative, component, UI

### Q2. What is JSX?

**Answer:** JSX is a syntax extension transformed into JavaScript element creation calls. It is not HTML executed directly by the browser.

**Practical example:** Embed a dynamic metric in markup.

**Simple code example:**

```jsx
const heading = <h2>{title}</h2>;
```

**Memory keywords:** Syntax, transform, expression

### Q3. What is a React element?

**Answer:** An element is a description of what should appear in the UI, not a DOM node or component instance. React uses element descriptions to reconcile the tree.

**Practical example:** Describe a button before React commits it.

**Simple code example:**

```jsx
const element = <button>Refresh</button>;
```

**Memory keywords:** Description, type, props

### Q4. What is a component?

**Answer:** A component is a reusable UI definition, usually a function returning renderable output. React controls when it invokes components.

**Practical example:** Reuse a status indicator across pages.

**Simple code example:**

```jsx
function Status({ online }) { return <span>{online ? 'Up' : 'Down'}</span>; }
```

**Memory keywords:** Function, reuse, output

### Q5. What are props?

**Answer:** Props are inputs supplied by a parent. Treat them as read-only during rendering rather than modifying the parent's data.

**Practical example:** Pass a metric value into a card.

**Simple code example:**

```jsx
function Card({ value }) { return <strong>{value}</strong>; }
```

**Memory keywords:** Input, ownership, immutable

### Q6. What is state?

**Answer:** State is data React retains for a component between renders. Updating it requests another render; it does not mutate the current render's snapshot.

**Practical example:** Track the selected time range.

**Simple code example:**

```jsx
const [range, setRange] = useState('1h');
```

**Memory keywords:** Snapshot, setter, update

### Q7. How do props and state differ?

**Answer:** Props are supplied by a parent, while state is managed by the component or its owning hook. Both can influence rendering.

**Practical example:** A chart receives points as props and owns its zoom preference.

**Simple code example:**

```jsx
function Chart({ points }) { const [zoom, setZoom] = useState(1); return <div>{points.length * zoom}</div>; }
```

**Memory keywords:** Inputs, ownership, state

### Q8. What is one-way data flow?

**Answer:** Data normally flows from parents to children through props. Children communicate requests upward through callbacks or shared state mechanisms.

**Practical example:** Let a filter notify its parent of a selection.

**Simple code example:**

```jsx
<Filter value={range} onChange={setRange} />
```

**Memory keywords:** Parent, props, callback

### Q9. What is component composition?

**Answer:** Composition combines components using props and children instead of relying on inheritance. It enables reusable layouts with flexible content.

**Practical example:** Place several chart types inside a common panel.

**Simple code example:**

```jsx
function Panel({ children }) { return <section>{children}</section>; }
```

**Memory keywords:** Children, reuse, composition

### Q10. What are controlled inputs?

**Answer:** A controlled input receives its current value from React state and reports changes through an event handler. Its owning state is the source of truth.

**Practical example:** Control a dashboard search field.

**Simple code example:**

```jsx
<input value={query} onChange={e => setQuery(e.target.value)} />
```

**Memory keywords:** Value, onChange, source of truth

### Q11. What are uncontrolled inputs?

**Answer:** An uncontrolled input maintains its current value in the DOM. React can provide an initial value and read it through a ref when needed.

**Practical example:** Read a simple field when a form is submitted.

**Simple code example:**

```jsx
<input ref={inputRef} defaultValue="all" />
```

**Memory keywords:** DOM, defaultValue, ref

### Q12. How does conditional rendering work?

**Answer:** JavaScript conditions select which element descriptions to return. React reconciles the chosen output; avoid accidentally rendering zero with a numeric AND condition.

**Practical example:** Display an empty state when there are no records.

**Simple code example:**

```jsx
return rows.length > 0 ? <Table rows={rows} /> : <Empty />;
```

**Memory keywords:** Condition, branch, reconciliation

### Q13. Why are keys important in lists?

**Answer:** Keys identify sibling elements across renders and help React preserve the intended state and identity. Stable data IDs are preferable when items reorder.

**Practical example:** Keep row identity during sorting.

**Simple code example:**

```jsx
rows.map(row => <Row key={row.id} row={row} />);
```

**Memory keywords:** Key, sibling, identity

### Q14. What are fragments?

**Answer:** Fragments group children without introducing an extra DOM wrapper. The explicit Fragment syntax supports keys when needed in lists.

**Practical example:** Return several table cells from one component.

**Simple code example:**

```jsx
return <><td>Name</td><td>Rate</td></>;
```

**Memory keywords:** Fragment, grouping, DOM

### Q15. How does React handle events?

**Answer:** React provides event handlers with a cross-browser event interface and integrates event handling with its update system. Handlers should be passed as functions rather than invoked during render.

**Practical example:** Refresh a chart when a button is clicked.

**Simple code example:**

```jsx
<button onClick={refresh}>Refresh</button>
```

**Memory keywords:** Event, handler, update

### Q16. What is lifting state up?

**Answer:** Move shared state to the closest common owner and pass data and callbacks down. This avoids independent copies drifting out of sync.

**Practical example:** Share a selected region across chart and table components.

**Simple code example:**

```jsx
<><Filters value={region} onChange={setRegion} /><Chart region={region} /></>
```

**Memory keywords:** Shared state, owner, synchronization

### Q17. What is derived state?

**Answer:** Derived values can be computed from current props or state rather than stored separately. Storing redundant values often creates synchronization bugs.

**Practical example:** Calculate the visible row count from current filters.

**Simple code example:**

```jsx
const visible = rows.filter(row => row.region === region);
```

**Memory keywords:** Derivation, single source, render

### Q18. How does useState work?

**Answer:** useState returns a state snapshot and a setter that queues an update. The initial value is used when the state is initialized, not to reset state on every render.

**Practical example:** Track whether a panel is open.

**Simple code example:**

```jsx
const [open, setOpen] = useState(false);
```

**Memory keywords:** Hook, snapshot, setter

### Q19. Why use functional state updates?

**Answer:** An updater function receives the pending state and computes the next value. This is important when multiple updates depend on previous state.

**Practical example:** Increment a refresh counter twice.

**Simple code example:**

```jsx
setCount(n => n + 1); setCount(n => n + 1);
```

**Memory keywords:** Updater, queue, previous state

### Q20. What is useEffect for?

**Answer:** Effects synchronize committed components with external systems such as subscriptions or browser APIs. Avoid effects for calculations that can be done during rendering.

**Practical example:** Subscribe to window resize and clean up afterward.

**Simple code example:**

```jsx
useEffect(() => { window.addEventListener('resize', onResize); return () => window.removeEventListener('resize', onResize); }, [onResize]);
```

**Memory keywords:** Synchronization, dependency, cleanup

### Q21. What is useRef?

**Answer:** useRef retains a mutable object across renders; changing its current property does not request rendering. It can hold DOM nodes or non-rendering mutable information.

**Practical example:** Focus a search input.

**Simple code example:**

```jsx
const inputRef = useRef(null); inputRef.current?.focus(); // inside an event handler
```

**Memory keywords:** Mutable, DOM, no render

### Q22. What is Context?

**Answer:** Context passes values through the component tree without manually forwarding them at every level. Consumers update when their provider value changes according to React's comparison rules.

**Practical example:** Provide a theme to nested controls.

**Simple code example:**

```jsx
const ThemeContext = createContext('light');
```

**Memory keywords:** Provider, consumer, shared value

### Q23. What are custom hooks?

**Answer:** Custom hooks extract reusable stateful logic using React hooks. Calling the same custom hook in different components does not automatically share their state.

**Practical example:** Reuse an online-status subscription.

**Simple code example:**

```jsx
function useToggle() { const [on, setOn] = useState(false); return [on, () => setOn(v => !v)]; }
```

**Memory keywords:** Reuse, hooks, independent state

### Q24. What are the Rules of Hooks?

**Answer:** Ordinary hooks must be called consistently at the top level of components or custom hooks. The special use API has different conditional-call rules but still has restrictions.

**Practical example:** Keep a state hook outside conditional branches.

**Simple code example:**

```jsx
function Panel() { const [open, setOpen] = useState(false); return open ? <Details /> : null; }
```

**Memory keywords:** Call order, top level, hook

### Q25. What is render purity?

**Answer:** Rendering should calculate UI without mutating external state or starting side effects. React may invoke render more than once or abandon a render.

**Practical example:** Compute formatted values during render and initiate writes in event handlers.

**Simple code example:**

```jsx
function Rate({ bits }) { return <span>{bits / 1e6} Mbps</span>; }
```

**Memory keywords:** Pure render, restart, side effect

## Intermediate hooks and internal mechanisms (Q26–50)

### Q26. What is reconciliation?

**Answer:** Reconciliation compares the new element tree against existing work to determine updates and identity preservation. React uses heuristics based on element types and keys rather than a general optimal tree-diff algorithm.

**Practical example:** Update one row without recreating every row.

**Simple code example:**

```jsx
<Row key={device.id} device={device} />
```

**Memory keywords:** Diff, identity, keys

### Q27. What is the virtual DOM?

**Answer:** The term commonly describes in-memory UI representations that React uses to calculate changes before updating the host. It is not a separate browser DOM and does not guarantee better performance in every case.

**Practical example:** React computes chart-label changes before applying DOM updates.

**Memory keywords:** Element tree, host, reconciliation

### Q28. What is React Fiber?

**Answer:** Fiber is React's internal reconciliation architecture built around units of work. It supports scheduling, prioritization and resumable rendering; its internals are not a public API.

**Practical example:** Allow urgent input updates to take precedence over expensive nonurgent rendering.

**Memory keywords:** Fiber, unit of work, scheduling

### Q29. How do render and commit phases differ?

**Answer:** The render phase calculates the next UI and may be restarted or interrupted. The commit phase applies chosen host changes and runs relevant commit-related work.

**Practical example:** React calculates changed rows before updating actual DOM nodes.

**Memory keywords:** Render, commit, host mutation

### Q30. What causes a component to rerender?

**Answer:** State updates, parent renders and relevant context or external-store changes can cause rendering. React can skip some work when inputs and update conditions allow.

**Practical example:** Changing a filter requests rendering of its owning component.

**Simple code example:**

```jsx
setRegion('EU');
```

**Memory keywords:** State, parent, context

### Q31. What determines whether React preserves component state?

**Answer:** State is associated with a position in the rendered tree, including element type and key. Changing type or key can reset that state.

**Practical example:** Reset an editor when switching to a different device.

**Simple code example:**

```jsx
<Editor key={deviceId} deviceId={deviceId} />
```

**Memory keywords:** Position, type, key

### Q32. Why are index keys risky?

**Answer:** Indexes identify positions, not business entities. Inserting or reordering rows may associate local state with the wrong record.

**Practical example:** Use stable IDs when a table can be sorted.

**Simple code example:**

```jsx
rows.map(r => <EditableRow key={r.id} row={r} />);
```

**Memory keywords:** Stable identity, reorder, state

### Q33. What is automatic batching?

**Answer:** Modern React roots group many updates into fewer renders, including updates from asynchronous callbacks. Batching improves efficiency but does not mean every update everywhere shares one batch.

**Practical example:** Update loading and selected data together.

**Simple code example:**

```jsx
setRows(data); setLoading(false);
```

**Memory keywords:** Batch, queue, render

### Q34. What does React compare when setting state?

**Answer:** React uses Object.is to compare state values for certain update bailouts. Mutating an object and passing the same reference can prevent expected updates.

**Practical example:** Replace a changed filter object rather than mutating it.

**Simple code example:**

```jsx
setFilters(prev => ({ ...prev, region: 'EU' }));
```

**Memory keywords:** Object.is, identity, immutable

### Q35. What is a stale closure?

**Answer:** A callback may capture values from an earlier render. Effects and asynchronous handlers must account for the snapshot they close over.

**Practical example:** Use a functional updater for a periodic counter.

**Simple code example:**

```jsx
setCount(c => c + 1);
```

**Memory keywords:** Closure, snapshot, updater

### Q36. How do effect dependencies work?

**Answer:** React compares each dependency with its previous value using Object.is. Declare reactive values used by the effect rather than suppressing dependencies to control timing.

**Practical example:** Reconnect when a selected device changes.

**Simple code example:**

```jsx
useEffect(() => { const sub = subscribe(deviceId); return () => sub.close(); }, [deviceId]);
```

**Memory keywords:** Dependencies, reactive values, cleanup

### Q37. When does effect cleanup run?

**Answer:** React runs cleanup before re-running a changed effect and when the component unmounts. Development Strict Mode can also run an additional setup-cleanup cycle.

**Practical example:** Close an old subscription before opening another.

**Simple code example:**

```jsx
useEffect(() => { const socket = connect(id); return () => socket.close(); }, [id]);
```

**Memory keywords:** Cleanup, lifecycle, subscription

### Q38. How do useEffect and useLayoutEffect differ?

**Answer:** useLayoutEffect runs after DOM changes and before the browser can repaint, making it useful for layout measurement. It can block paint, so prefer useEffect when synchronous layout work is unnecessary.

**Practical example:** Measure a tooltip before displaying its final position.

**Simple code example:**

```jsx
useLayoutEffect(() => { setWidth(ref.current.getBoundingClientRect().width); }, []);
```

**Memory keywords:** Layout, paint, measurement

### Q39. What does React Strict Mode do?

**Answer:** Strict Mode enables development-only checks, including additional render and effect behavior in applicable configurations. It helps uncover impurities and missing cleanup rather than changing production semantics.

**Practical example:** Detect a subscription that is not properly disposed.

**Simple code example:**

```jsx
<StrictMode><App /></StrictMode>
```

**Memory keywords:** Development, purity, cleanup

### Q40. What is useReducer?

**Answer:** useReducer manages state through a reducer and dispatched actions. It is useful when transitions are related or complex and should remain pure.

**Practical example:** Model opening and resetting an investigation panel.

**Simple code example:**

```jsx
const [state, dispatch] = useReducer(reducer, initialState);
```

**Memory keywords:** Reducer, action, transition

### Q41. What is useMemo?

**Answer:** useMemo caches a calculation result between renders when dependencies remain unchanged. It is a performance optimization, not a semantic guarantee.

**Practical example:** Avoid recalculating an expensive grouping for unchanged rows.

**Simple code example:**

```jsx
const grouped = useMemo(() => groupRows(rows), [rows]);
```

**Memory keywords:** Memoization, calculation, dependency

### Q42. What is useCallback?

**Answer:** useCallback caches a function identity subject to dependencies. It is useful when stable callbacks benefit memoized children or other identity-sensitive consumers.

**Practical example:** Pass a stable selection callback to a memoized row.

**Simple code example:**

```jsx
const onSelect = useCallback(id => setSelected(id), []);
```

**Memory keywords:** Function identity, dependency, memo

### Q43. What is React.memo?

**Answer:** memo can skip parent-driven rendering when props compare equal, using Object.is per prop by default. State and context changes can still cause rendering.

**Practical example:** Memoize a costly chart legend with stable inputs.

**Simple code example:**

```jsx
const Legend = memo(function Legend({ items }) { return <List items={items} />; });
```

**Memory keywords:** Props, bailout, memo

### Q44. How do useMemo, useCallback and memo differ?

**Answer:** useMemo caches a value, useCallback caches a function, and memo wraps a component to skip some renders. Their benefits depend on actual work and stable dependencies.

**Practical example:** Cache transformed data and avoid unnecessary child rendering.

**Memory keywords:** Value, function, component

### Q45. What is useImperativeHandle?

**Answer:** It customizes the handle exposed through a ref, allowing a component to expose a small imperative API rather than its whole DOM structure. Prefer declarative props when possible.

**Practical example:** Expose focus or reset on an input wrapper.

**Simple code example:**

```jsx
useImperativeHandle(ref, () => ({ focus: () => inputRef.current?.focus() }), []);
```

**Memory keywords:** Ref handle, imperative, encapsulation

### Q46. What is a portal?

**Answer:** A portal renders children into a different DOM container while retaining their relationship in the React tree. Events propagate according to the React tree, subject to normal event rules.

**Practical example:** Render a modal above a clipped dashboard container.

**Simple code example:**

```jsx
return createPortal(<Dialog />, document.body);
```

**Memory keywords:** Portal, DOM container, modal

### Q47. What is an error boundary?

**Answer:** An error boundary catches errors from descendant rendering and related lifecycle work and displays fallback UI. It does not generally catch event-handler errors or arbitrary asynchronous errors.

**Practical example:** Isolate a failing visualization from the rest of the page.

**Simple code example:**

```jsx
<ErrorBoundary fallback={<ChartError />}><Chart /></ErrorBoundary> // application-provided boundary
```

**Memory keywords:** Fallback, isolation, render error

### Q48. What is Suspense?

**Answer:** Suspense displays fallback content when a descendant suspends using a supported mechanism. Arbitrary fetches started inside effects do not automatically activate it.

**Practical example:** Show a placeholder while a lazy-loaded chart module is loading.

**Simple code example:**

```jsx
<Suspense fallback={<Spinner />}><LazyChart /></Suspense>
```

**Memory keywords:** Suspension, fallback, boundary

### Q49. What is React.lazy?

**Answer:** lazy defers loading a component module until it is rendered, working with Suspense for the loading state. Declare lazy components outside other component bodies to preserve identity.

**Practical example:** Load an advanced investigation screen on demand.

**Simple code example:**

```jsx
const Investigation = lazy(() => import('./Investigation'));
```

**Memory keywords:** Lazy, dynamic import, Suspense

### Q50. What is useId?

**Answer:** useId generates IDs suitable for accessibility relationships and compatible with server rendering. It is not intended for list keys or data-cache identifiers.

**Practical example:** Associate a filter label with its input.

**Simple code example:**

```jsx
const id = useId(); return <><label htmlFor={id}>Filter</label><input id={id} /></>;
```

**Memory keywords:** Accessibility, hydration, ID

## Senior performance and production troubleshooting (Q51–75)

### Q51. How do you diagnose unnecessary React renders?

**Answer:** Use React DevTools Profiler and browser profiling to identify expensive commits and their causes. Rendering alone is not a defect; optimize measurable work.

**Practical example:** Find a chart rerendering during unrelated search typing.

**Memory keywords:** Profiler, commit, measurement

### Q52. What is prop identity churn?

**Answer:** New objects, arrays or functions created on every render have new identities even if their contents match. This can defeat memoization or repeatedly trigger effects.

**Practical example:** Avoid recreating a costly chart configuration when inputs have not changed.

**Simple code example:**

```jsx
const options = useMemo(() => ({ region }), [region]);
```

**Memory keywords:** Reference, identity, memoization

### Q53. When should memoization be avoided?

**Answer:** Avoid it when computations are cheap, dependencies change frequently or maintenance cost exceeds measured benefit. Memoization adds comparisons and retained values.

**Practical example:** Compute a simple label directly instead of caching it.

**Simple code example:**

```jsx
const label = count + ' devices';
```

**Memory keywords:** Cost, simplicity, measurement

### Q54. How do you optimize Context updates?

**Answer:** Split contexts by concern and update frequency, keep provider values stable when useful, and avoid placing rapidly changing unrelated values in one provider.

**Practical example:** Separate theme settings from live traffic values.

**Simple code example:**

```jsx
const themeValue = useMemo(() => ({ theme, setTheme }), [theme]);
```

**Memory keywords:** Provider, identity, granularity

### Q55. How should large tables be rendered?

**Answer:** Use virtualization or pagination so the browser renders only a manageable subset. Preserve accessibility, stable row identity and correct scrolling behavior.

**Practical example:** Display a large query result without mounting thousands of rows.

**Simple code example:**

```jsx
<VirtualTable rows={rows} rowKey={row => row.id} /> // illustrative component
```

**Memory keywords:** Virtualization, viewport, pagination

### Q56. How should large time-series datasets be displayed?

**Answer:** Prefer server-side aggregation and choose resolution based on the visible time range and chart width. Preserve relevant peaks or other required statistical properties when downsampling.

**Practical example:** Plot per-minute summaries instead of every raw sample.

**Memory keywords:** Aggregation, resolution, downsampling

### Q57. How do you integrate imperative chart libraries with React?

**Answer:** Create and synchronize chart instances through effects or appropriate layout effects, using refs for containers and instances. Dispose resources when the owning component is removed.

**Practical example:** Mount an external chart and release its listeners on cleanup.

**Simple code example:**

```jsx
useEffect(() => { const chart = createChart(ref.current); return () => chart.dispose(); }, []);
```

**Memory keywords:** Ref, effect, disposal

### Q58. How do you diagnose React memory leaks?

**Answer:** Reproduce repeated navigation, compare heap snapshots and inspect retaining paths. Check subscriptions, timers, external widgets and unbounded caches.

**Practical example:** Repeatedly open and close a chart panel and examine retained objects.

**Memory keywords:** Heap, retaining path, cleanup

### Q59. How do you prevent stale API results from updating a component?

**Answer:** Cancel obsolete requests when possible and guard against late completion with a freshness check. Cleanup must account for the effect instance that initiated the operation.

**Practical example:** Prevent old time-range results from replacing newer chart data.

**Simple code example:**

```jsx
useEffect(() => { let active = true; load(range).then(x => { if (active) setData(x); }).catch(reportError); return () => { active = false; }; }, [range]);
```

**Memory keywords:** Race, freshness, cleanup

### Q60. What is useTransition?

**Answer:** useTransition marks suitable state updates as nonurgent transitions and exposes pending state. It does not move expensive JavaScript to a worker or control a text input directly.

**Practical example:** Keep input updates urgent while updating an expensive result view.

**Simple code example:**

```jsx
const [pending, startTransition] = useTransition(); startTransition(() => setFilter(nextFilter));
```

**Memory keywords:** Transition, priority, pending

### Q61. What is useDeferredValue?

**Answer:** It allows a value used by a nonurgent subtree to lag behind its latest input while React attempts background rendering. It is not a fixed-delay debounce or network-request limiter.

**Practical example:** Keep typing responsive while a result list catches up.

**Simple code example:**

```jsx
const deferredQuery = useDeferredValue(query);
```

**Memory keywords:** Deferred, rendering, responsiveness

### Q62. How does concurrent rendering affect component design?

**Answer:** React can pause, restart or discard render work before committing it. Components must be pure and must not perform external mutations during rendering.

**Practical example:** Avoid creating subscriptions in a component body.

**Memory keywords:** Interruptible, purity, commit

### Q63. What are update priorities and lanes?

**Answer:** React internally tracks categories of pending work to schedule updates with different priorities. Lanes are implementation details, so use public APIs such as transitions instead of depending on internal bitmasks.

**Practical example:** Separate urgent interactions from expensive nonurgent updates.

**Memory keywords:** Scheduling, lanes, priority

### Q64. What is tearing in external-store integration?

**Answer:** Tearing describes inconsistent snapshots observed across parts of a render. React's external-store integration APIs help ensure consistent subscription-based reads.

**Practical example:** Prevent two dashboard widgets from reading incompatible versions of shared data.

**Memory keywords:** Snapshot, consistency, store

### Q65. What is useSyncExternalStore?

**Answer:** It subscribes to an external store and reads a snapshot through a defined interface. Snapshot results must remain stable while the underlying data has not changed.

**Practical example:** Integrate a custom shared connection-status store.

**Simple code example:**

```jsx
const status = useSyncExternalStore(store.subscribe, store.getSnapshot);
```

**Memory keywords:** Subscription, snapshot, external store

### Q66. How should polling be implemented in React?

**Answer:** Use a stable owner for polling, avoid overlapping requests, stop polling when appropriate and clean up on unmount. Consider a dedicated server-state library for caching and lifecycle management.

**Practical example:** Refresh a metric widget while its page is active.

**Simple code example:**

```jsx
useEffect(() => { const stop = startPolling(refresh); return stop; }, [refresh]);
```

**Memory keywords:** Polling, lifecycle, cancellation

### Q67. How should debouncing be used with React inputs?

**Answer:** Keep controlled input state responsive while debouncing expensive side effects or query updates. Clear timers when the input changes or the owner unmounts.

**Practical example:** Delay search requests until typing pauses.

**Simple code example:**

```jsx
useEffect(() => { const id = setTimeout(() => setSearch(query), 300); return () => clearTimeout(id); }, [query]);
```

**Memory keywords:** Debounce, input, timer

### Q68. What is optimistic UI?

**Answer:** Optimistic UI displays an anticipated successful result before the server confirms it. It needs reconciliation, failure recovery and awareness of concurrent mutations.

**Practical example:** Temporarily show a renamed device while saving it.

**Simple code example:**

```jsx
setItems(prev => prev.map(x => x.id === id ? { ...x, name } : x));
```

**Memory keywords:** Optimistic, rollback, reconciliation

### Q69. How do you handle errors from event handlers?

**Answer:** Catch expected failures where the action occurs and update the appropriate UI or reporting system. Error boundaries do not normally catch errors thrown by event handlers.

**Practical example:** Display a save error beside a form.

**Simple code example:**

```jsx
async function save() { try { await persist(); } catch (e) { setError('Save failed'); } }
```

**Memory keywords:** Handler, try/catch, feedback

### Q70. How should React loading states be designed?

**Answer:** Separate initial loading, background refreshing, empty data and errors. Preserve useful existing data during refresh when appropriate rather than replacing everything with a spinner.

**Practical example:** Show a subtle refresh indicator on an existing chart.

**Simple code example:**

```jsx
return data ? <Chart data={data} /> : loading ? <Spinner /> : <Empty />;
```

**Memory keywords:** Loading, refresh, empty

### Q71. How do you reduce initial bundle size?

**Answer:** Use route or feature-level code splitting, remove unnecessary dependencies and inspect production bundle output. Excessive fragmentation can introduce additional network overhead.

**Practical example:** Defer a rarely used chart editor.

**Simple code example:**

```jsx
const Editor = lazy(() => import('./Editor'));
```

**Memory keywords:** Bundle, split, lazy

### Q72. How does React affect Core Web Vitals?

**Answer:** React rendering and hydration can contribute to main-thread work and interaction latency; network, assets and layout also matter. Measure real user experience before assigning causes.

**Practical example:** Investigate slow interactions using browser and React profiles.

**Memory keywords:** INP, LCP, CLS

### Q73. How should React accessibility be handled?

**Answer:** Use semantic HTML, accessible names, keyboard interaction and focus management. Component abstractions should preserve native behavior rather than replacing it unnecessarily.

**Practical example:** Use a native button for a refresh action.

**Simple code example:**

```jsx
<button type="button" aria-label="Refresh traffic" onClick={refresh}>↻</button>
```

**Memory keywords:** Semantics, keyboard, focus

### Q74. How do you test React components effectively?

**Answer:** Test observable behavior through user interactions and accessible queries. Avoid coupling tests to private component state or implementation details.

**Practical example:** Verify filtering updates the displayed rows.

**Simple code example:**

```jsx
render(<Search />); await user.type(screen.getByRole('textbox'), 'router');
```

**Memory keywords:** Behavior, accessibility, testing

### Q75. How should React performance fixes be validated?

**Answer:** Establish representative baselines, measure render and browser costs, then compare the same workload after changes. Check for regressions in correctness and memory.

**Practical example:** Compare interaction latency after virtualizing a large table.

**Memory keywords:** Baseline, profile, regression

## Architect-level design and scalability (Q76–100)

### Q76. How should a large React application be organized?

**Answer:** Use cohesive feature modules with explicit public interfaces and shared infrastructure. Avoid a single global folder that forces unrelated features to depend on each other.

**Practical example:** Keep traffic investigation, configuration and reporting logic in separate feature modules.

**Memory keywords:** Feature, cohesion, dependency

### Q77. How should state ownership be decided?

**Answer:** Keep state close to where it is used and lift it only when multiple consumers need coordination. Separate remote data from UI preferences and transient input.

**Practical example:** A panel owns its expansion state while a page owns shared filters.

**Simple code example:**

```jsx
const [expanded, setExpanded] = useState(false);
```

**Memory keywords:** Ownership, local, shared

### Q78. How do client state and server state differ?

**Answer:** Client state describes local UI or application choices; server state is remote data with freshness, caching and synchronization concerns. They often benefit from different management strategies.

**Practical example:** Store a selected chart mode locally and cache fetched metrics separately.

**Memory keywords:** Server state, UI state, freshness

### Q79. When should global state be introduced?

**Answer:** Introduce global state when cross-feature coordination, persistence or predictable shared transitions justify it. Do not promote every local input to a global store.

**Practical example:** Share authenticated user context and common workspace preferences.

**Memory keywords:** Scope, coordination, ownership

### Q80. How should reusable component APIs be designed?

**Answer:** Expose a small set of meaningful props and composition points. Keep business-specific assumptions out of primitives and avoid overly configurable components.

**Practical example:** Create a panel that accepts header and content instead of dozens of layout flags.

**Simple code example:**

```jsx
function Panel({ header, children }) { return <section><header>{header}</header>{children}</section>; }
```

**Memory keywords:** API, composition, simplicity

### Q81. What are headless components and hooks?

**Answer:** Headless abstractions provide behavior or state management without imposing visual presentation. Consumers must still implement accessibility and rendering correctly.

**Practical example:** Reuse selection logic across different table designs.

**Simple code example:**

```jsx
function useSelection() { const [id, select] = useState(null); return { id, select }; }
```

**Memory keywords:** Behavior, presentation, reuse

### Q82. How should a design system support React teams?

**Answer:** Provide accessible primitives, design tokens, documented contracts and consistent versioning. Assign ownership and test common usage patterns before broad adoption.

**Practical example:** Share buttons and filter controls across product areas.

**Memory keywords:** Design tokens, accessibility, governance

### Q83. How can compound components improve composition?

**Answer:** Compound components expose related parts that cooperate through a shared contract, often context. They enable flexible structure but should avoid hidden requirements.

**Practical example:** Build a tabs interface with separate list and panel parts.

**Simple code example:**

```jsx
<Tabs><Tabs.List /><Tabs.Panel /></Tabs> // illustrative API
```

**Memory keywords:** Compound, context, composition

### Q84. What is a render-prop pattern?

**Answer:** A component receives a function describing part of its rendering. It can share behavior flexibly, although custom hooks often provide a simpler alternative for stateful logic.

**Practical example:** Let a data provider delegate successful-result rendering.

**Simple code example:**

```jsx
<DataProvider>{data => <Chart data={data} />}</DataProvider>
```

**Memory keywords:** Render prop, callback, composition

### Q85. What is a higher-order component?

**Answer:** A higher-order component is a function that accepts a component and returns an enhanced component. It can share cross-cutting behavior but requires care with props and identity.

**Practical example:** Wrap a page in a permission-aware presentation layer.

**Simple code example:**

```jsx
const ProtectedPage = withPermission(Page);
```

**Memory keywords:** Wrapper, composition, cross-cutting

### Q86. How should routing and code splitting work together?

**Answer:** Define feature or route boundaries that load code when needed and use suitable loading and error handling. Consider navigation latency and shared dependency chunks.

**Practical example:** Lazy-load detailed reports while keeping common navigation available.

**Memory keywords:** Route, chunk, boundary

### Q87. How should URL state be used?

**Answer:** Persist shareable navigation state such as filters and time range in the URL when appropriate. Validate parsed parameters and avoid putting sensitive data into URLs.

**Practical example:** Allow a user to share a particular traffic investigation.

**Simple code example:**

```jsx
const params = new URLSearchParams(location.search); const range = params.get('range') ?? '1h';
```

**Memory keywords:** URL, deep link, validation

### Q88. How should React support multi-tenant interfaces?

**Answer:** Include tenant context in relevant data requests and cache identities, reset sensitive UI state on tenant changes and enforce authorization on the server.

**Practical example:** Avoid displaying cached records from a previously selected tenant.

**Simple code example:**

```jsx
<Workspace key={tenantId} tenantId={tenantId} />
```

**Memory keywords:** Tenant, cache identity, authorization

### Q89. How do SSR and CSR differ?

**Answer:** Server-side rendering produces initial HTML on the server, while client-side rendering builds the UI in the browser. SSR may improve initial content delivery but introduces server work and hydration requirements.

**Practical example:** Render a public landing page on the server while keeping an internal dashboard interactive.

**Memory keywords:** SSR, CSR, hydration

### Q90. What is hydration?

**Answer:** Hydration attaches React behavior to existing server-rendered HTML. The initial client tree should match the server output to avoid mismatches and potential recovery work.

**Practical example:** Hydrate a server-rendered application entry point.

**Simple code example:**

```jsx
hydrateRoot(document.getElementById('root'), <App />);
```

**Memory keywords:** Hydration, server HTML, match

### Q91. What causes hydration mismatches?

**Answer:** Different server and client render output can result from nondeterministic values, browser-only branches or inconsistent data. Make initial rendering deterministic and defer browser-specific work appropriately.

**Practical example:** Avoid rendering local time differently on server and client during initial hydration.

**Memory keywords:** Determinism, mismatch, environment

### Q92. What are React Server Components?

**Answer:** Server Components execute in a server environment and can access server-side resources through a supporting framework or build system. They do not use client-only state or effect hooks and can compose with Client Components.

**Practical example:** Load server-side report data while delegating interactive filters to a client component.

**Memory keywords:** Server component, boundary, serialization

### Q93. How do Server Components and SSR differ?

**Answer:** SSR concerns generating HTML, while Server Components concern where component code executes and what is sent across the server-client boundary. Frameworks can combine both techniques.

**Practical example:** Reduce shipped component code while still serving initial HTML.

**Memory keywords:** RSC, HTML, execution boundary

### Q94. How should Suspense boundaries be placed?

**Answer:** Place boundaries around meaningful independently loading sections so fallbacks match the user's task. Avoid making a single slow widget hide an otherwise usable page.

**Practical example:** Give an advanced chart its own loading boundary.

**Simple code example:**

```jsx
<Suspense fallback={<ChartSkeleton />}><AdvancedChart /></Suspense>
```

**Memory keywords:** Boundary, progressive UI, fallback

### Q95. How should error boundaries be placed in enterprise dashboards?

**Answer:** Place boundaries at meaningful recovery scopes, such as routes or independent widgets. Report errors with safe context and provide a suitable retry or reset strategy.

**Practical example:** Keep a dashboard usable when one chart crashes.

**Simple code example:**

```jsx
<WidgetBoundary><TrafficChart /></WidgetBoundary> // application-defined boundary
```

**Memory keywords:** Isolation, recovery, observability

### Q96. How should feature flags be integrated into React?

**Answer:** Use a consistent flag evaluation layer and define loading and default behavior. Flags govern exposure, not authorization, and should have a cleanup lifecycle.

**Practical example:** Roll out a replacement chart to selected users.

**Simple code example:**

```jsx
return flags.newChart ? <NewChart /> : <LegacyChart />;
```

**Memory keywords:** Rollout, flags, cleanup

### Q97. How should React applications handle frontend security?

**Answer:** Render untrusted text safely, avoid unsafe HTML insertion and enforce security controls at server boundaries. Do not expose secrets through frontend bundles or assume hidden UI prevents access.

**Practical example:** Display a device label as text rather than injecting markup.

**Simple code example:**

```jsx
<span>{deviceLabel}</span>
```

**Memory keywords:** XSS, trust boundary, authorization

### Q98. How should frontend observability be designed?

**Answer:** Capture actionable errors, route and interaction timings, and correlation identifiers with privacy safeguards. Avoid excessive telemetry and verify instrumentation overhead.

**Practical example:** Correlate a failed chart request with backend logs.

**Memory keywords:** Error monitoring, tracing, privacy

### Q99. How should a React application be migrated safely?

**Answer:** Use incremental changes, compatibility adapters, tests, profiling and reversible rollout where appropriate. Avoid combining unrelated rewrites with a risky framework migration.

**Practical example:** Replace an old chart subsystem feature by feature.

**Memory keywords:** Migration, adapter, rollback

### Q100. How would you architect a high-volume React analytics dashboard?

**Answer:** Separate feature UI, server-state access, domain transformations and chart adapters; use bounded data and measured rendering strategies. Design for cancellation, independent failures, accessibility and observability.

**Practical example:** Use aggregated queries, virtualized results and isolated chart boundaries.

**Memory keywords:** Architecture, scale, reliability

