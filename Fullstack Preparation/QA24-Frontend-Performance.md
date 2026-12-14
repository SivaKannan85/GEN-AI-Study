# Frontend Performance — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative snippets. Examples assume relevant imports, application helpers and compatible browser or framework support. Measure performance under representative conditions; snippets are independent demonstrations, not a complete application. No output-prediction exercises.

## Fundamentals and browser rendering (Q1–25)

### Q1. What is frontend performance?

**Answer:** Frontend performance describes how quickly and smoothly users can load, see and interact with an interface. I measure the user experience as well as network, CPU and rendering costs rather than optimizing one isolated metric.

**Practical example:** Keep an analytics dashboard responsive during data refreshes.

**Memory keywords:** Latency, responsiveness, measurement

### Q2. What is the critical rendering path?

**Answer:** It is the sequence of work required to turn downloaded resources into visible pixels, including parsing, style calculation, layout and painting. Reduce unnecessary blocking resources on the path to important content.

**Practical example:** Load essential dashboard styles before optional chart code.

**Memory keywords:** DOM, CSSOM, layout, paint

### Q3. What is the browser main thread?

**Answer:** It performs much of the page's JavaScript execution, DOM work and rendering coordination. Long synchronous work can delay both input handling and visual updates.

**Practical example:** Avoid calculating a large report synchronously while a user types.

**Simple code example:**

```javascript
const worker = new Worker('./aggregate.js');
```

**Memory keywords:** Main thread, blocking, responsiveness

### Q4. What is DOM size and why does it matter?

**Answer:** A large document tree can increase memory, style and layout work, especially when updates affect many nodes. The actual impact depends on structure, CSS and update patterns.

**Practical example:** Render only visible table rows instead of thousands of hidden elements.

**Simple code example:**

```javascript
const visibleRows = rows.slice(start, end);
```

**Memory keywords:** DOM, node count, virtualization

### Q5. What is style recalculation?

**Answer:** The browser determines which CSS rules apply and computes styles for affected elements. Changes to classes or inherited properties can invalidate styles across portions of the tree.

**Practical example:** Change a panel's visual status without repeatedly modifying unrelated ancestors.

**Simple code example:**

```javascript
panel.classList.toggle('active', isActive);
```

**Memory keywords:** CSS, invalidation, computed style

### Q6. What is layout?

**Answer:** Layout computes element sizes and positions based on document structure and styles. Changes that affect geometry can require additional layout work.

**Practical example:** Avoid repeatedly resizing every widget while dragging a dashboard panel.

**Simple code example:**

```javascript
panel.style.width = width + 'px';
```

**Memory keywords:** Geometry, reflow, dimensions

### Q7. What is painting?

**Answer:** Painting generates visual content for elements, including text, backgrounds and borders. Expensive paint regions or effects can contribute to slow frames.

**Practical example:** Profile a large chart overlay that uses complex shadows.

**Memory keywords:** Pixels, paint, visual cost

### Q8. What is compositing?

**Answer:** Compositing combines rendered layers into the final frame. Some transformations can be handled without repeating layout or paint, but extra layers also consume resources.

**Practical example:** Animate an overlay using a transform rather than continuously changing its position in layout.

**Simple code example:**

```javascript
overlay.style.transform = 'translateX(20px)';
```

**Memory keywords:** Layers, transform, frame

### Q9. What is layout thrashing?

**Answer:** It occurs when repeated layout-dependent reads and DOM writes force unnecessary synchronous layout work. Batch reads before writes to avoid forcing layout repeatedly.

**Practical example:** Measure all panels before applying new widths.

**Simple code example:**

```javascript
const widths = panels.map(p => p.offsetWidth); panels.forEach((p,i) => { p.style.width = widths[i] + 'px'; });
```

**Memory keywords:** Forced layout, read/write, batching

### Q10. What is a long task?

**Answer:** A browser long task generally occupies the main thread for at least 50 milliseconds. Such work can delay input and rendering even if the network is fast.

**Practical example:** Find a large JSON transformation blocking an interaction.

**Simple code example:**

```javascript
new PerformanceObserver(list => console.log(list.getEntries())).observe({ type: 'longtask', buffered: true }); // supported browsers
```

**Memory keywords:** Long task, main thread, delay

### Q11. What is debouncing?

**Answer:** Debouncing waits until calls settle for a configured interval before running work. Keep immediate input state separate so typing stays responsive.

**Practical example:** Send a search request after the user stops typing.

**Simple code example:**

```javascript
clearTimeout(timer); timer = setTimeout(() => search(query), 300);
```

**Memory keywords:** Debounce, delay, input

### Q12. What is throttling?

**Answer:** Throttling limits how often work runs over a time interval. Unlike debounce, it can continue processing during sustained activity.

**Practical example:** Limit expensive scroll-related calculations.

**Simple code example:**

```javascript
let last = 0; function onScroll() { if (performance.now() - last >= 100) { last = performance.now(); update(); } }
```

**Memory keywords:** Throttle, rate, continuous events

### Q13. What is requestAnimationFrame?

**Answer:** It schedules a callback before an upcoming repaint when the browser permits. It is suitable for coordinating visual updates but is not a reliable background timer.

**Practical example:** Update a drag indicator with the latest pointer position.

**Simple code example:**

```javascript
requestAnimationFrame(() => { marker.style.transform = 'translateX(' + x + 'px)'; });
```

**Memory keywords:** Frame, animation, repaint

### Q14. What are passive event listeners?

**Answer:** Passive listeners promise not to cancel the event's default action. For suitable touch and wheel events, this can let the browser proceed with scrolling without waiting for cancellation decisions.

**Practical example:** Observe touch movement without blocking native scrolling.

**Simple code example:**

```javascript
window.addEventListener('touchmove', observeTouch, { passive: true });
```

**Memory keywords:** Scrolling, passive, event

### Q15. What is event delegation?

**Answer:** A shared ancestor listener handles events from descendants using propagation. It can simplify dynamic collections and reduce listener management, although event semantics must be respected.

**Practical example:** Handle clicks on dynamically rendered table rows.

**Simple code example:**

```javascript
table.addEventListener('click', e => { const row = e.target.closest?.('tr'); if (row && table.contains(row)) selectRow(row); });
```

**Memory keywords:** Bubbling, shared listener, dynamic DOM

### Q16. What is lazy loading?

**Answer:** Lazy loading defers optional resources or work until they are needed. Avoid lazily loading critical content when doing so would delay its appearance.

**Practical example:** Load an off-screen report image only when it approaches the viewport.

**Simple code example:**

```html
<img src="report.png" loading="lazy" width="640" height="360" alt="Report preview">
```

**Memory keywords:** Deferred resource, demand, critical content

### Q17. What is code splitting?

**Answer:** Code splitting divides JavaScript into independently loadable chunks. It can reduce initial execution and download costs but creates additional loading boundaries.

**Practical example:** Load an advanced chart editor only when opened.

**Simple code example:**

```javascript
const Editor = lazy(() => import('./Editor'));
```

**Memory keywords:** Chunk, dynamic import, startup

### Q18. What is tree shaking?

**Answer:** Tree shaking removes eligible unused code during bundling, based on static analysis and side-effect information. Import syntax alone does not guarantee that a dependency will be eliminated.

**Practical example:** Import a needed formatter without shipping unrelated helpers.

**Simple code example:**

```javascript
import { formatRate } from './formatters';
```

**Memory keywords:** Dead code, ESM, side effects

### Q19. What is minification?

**Answer:** Minification reduces source size by removing unnecessary syntax and applying safe transformations. It differs from transport compression and does not inherently eliminate all unused code.

**Practical example:** Ship a production JavaScript build instead of a development bundle.

**Memory keywords:** Minification, build, bytes

### Q20. How do gzip and Brotli improve frontend performance?

**Answer:** They compress suitable response bodies before transfer and are decoded by the client. They reduce network bytes but not necessarily the amount of JavaScript parsed or executed after decompression.

**Practical example:** Serve compressed JavaScript and CSS through a configured CDN.

**Memory keywords:** Compression, transfer size, decoding

### Q21. What is browser HTTP caching?

**Answer:** HTTP caching allows eligible responses to be reused or revalidated according to cache headers. Correct freshness and invalidation policies reduce repeated network work without serving incorrect data.

**Practical example:** Cache content-hashed JavaScript assets for a long period.

**Simple code example:**

```http
Cache-Control: public, max-age=31536000, immutable
```

**Memory keywords:** HTTP cache, freshness, hashed asset

### Q22. What is a CDN?

**Answer:** A content delivery network serves eligible resources from distributed infrastructure closer to users. Benefits depend on cacheability, geography, origin behavior and network conditions.

**Practical example:** Serve static dashboard assets from edge locations.

**Memory keywords:** Edge, latency, cache

### Q23. What is resource preloading?

**Answer:** Preload asks the browser to fetch a resource needed by the current page with an appropriate resource type. Use it selectively for genuinely critical resources to avoid competing with more important downloads.

**Practical example:** Preload a critical self-hosted font when justified.

**Simple code example:**

```html
<link rel="preload" href="/fonts/ui.woff2" as="font" type="font/woff2" crossorigin>
```

**Memory keywords:** Preload, priority, critical resource

### Q24. What is prefetching?

**Answer:** Prefetching prepares likely future resources or data before explicit demand. It trades additional bandwidth and cache usage for potentially faster navigation.

**Practical example:** Warm a device detail query when navigation is likely.

**Simple code example:**

```javascript
void queryClient.prefetchQuery(deviceOptions(id));
```

**Memory keywords:** Speculation, cache warmup, bandwidth

### Q25. What is a performance budget?

**Answer:** A performance budget sets measurable limits for important resource costs or user experience metrics. Use representative routes and devices, with explicit regression thresholds.

**Practical example:** Set limits for initial JavaScript size and dashboard interaction latency.

**Memory keywords:** Budget, baseline, regression

## Intermediate React and UI optimization (Q26–50)

### Q26. What causes React rerenders?

**Answer:** State updates, parent rendering, context changes and subscribed external-store updates can request rendering. A render is not automatically expensive or equivalent to a DOM mutation.

**Practical example:** Find a chart rendering when an unrelated search input changes.

**Simple code example:**

```javascript
const [query, setQuery] = useState('');
```

**Memory keywords:** State, parent, context

### Q27. What is React.memo used for?

**Answer:** It can skip some parent-driven renders when props compare equal, using Object.is for each prop by default. State and context updates may still render the component.

**Practical example:** Memoize a costly legend with stable item references.

**Simple code example:**

```jsx
const Legend = memo(function Legend({ items }) { return <List items={items} />; });
```

**Memory keywords:** Memo, props, bailout

### Q28. What is useMemo used for?

**Answer:** It caches a calculation result subject to its dependencies and React's cache behavior. Use it for measured expensive derivations or useful reference stability, not as a correctness mechanism.

**Practical example:** Avoid regrouping a large dataset on unrelated renders.

**Simple code example:**

```javascript
const groups = useMemo(() => groupRows(rows), [rows]);
```

**Memory keywords:** Calculation, dependencies, cache

### Q29. What is useCallback used for?

**Answer:** It preserves a function reference between renders when dependencies remain unchanged and the cache is retained. This can benefit memoized children and identity-sensitive consumers.

**Practical example:** Pass a stable selection handler to memoized rows.

**Simple code example:**

```javascript
const onSelect = useCallback(id => setSelected(id), []);
```

**Memory keywords:** Function identity, dependencies, memo

### Q30. When can memoization hurt performance?

**Answer:** Memoization introduces comparisons, retained values and complexity. It provides little benefit when computations are cheap or dependencies change continuously.

**Practical example:** Calculate a short label directly rather than wrapping it in useMemo.

**Simple code example:**

```javascript
const label = count + ' devices';
```

**Memory keywords:** Overhead, simplicity, measurement

### Q31. What is prop identity churn?

**Answer:** Creating new objects, arrays or callbacks on every render changes their identities even when contents appear equivalent. This can defeat memoization and trigger dependent effects.

**Practical example:** Avoid rebuilding chart options during unrelated input updates.

**Simple code example:**

```javascript
const options = useMemo(() => ({ region, range }), [region, range]);
```

**Memory keywords:** Reference, identity, churn

### Q32. Why should React state be colocated?

**Answer:** Keeping state near its consumers reduces the scope of updates and makes ownership clearer. Lift state only when coordination or persistence requires it.

**Practical example:** Keep tooltip visibility inside the chart instead of the dashboard root.

**Simple code example:**

```javascript
const [tooltipOpen, setTooltipOpen] = useState(false);
```

**Memory keywords:** Colocation, ownership, render scope

### Q33. How can derived state cause unnecessary rendering?

**Answer:** Storing a value that can be calculated from existing state often adds synchronization effects and extra updates. Derive it directly or memoize an expensive calculation.

**Practical example:** Calculate a filtered list without setting it from an effect.

**Simple code example:**

```javascript
const visible = rows.filter(r => r.region === region);
```

**Memory keywords:** Derived data, redundant state, render

### Q34. How should Context be optimized?

**Answer:** Split frequently changing and stable values into appropriate providers and stabilize provider objects when beneficial. Consumers of a changed context can still render even if wrapped in memo.

**Practical example:** Keep theme context separate from live traffic values.

**Simple code example:**

```javascript
const themeValue = useMemo(() => ({ theme, setTheme }), [theme]);
```

**Memory keywords:** Provider, granularity, context

### Q35. How do Redux selectors affect performance?

**Answer:** Selectors determine what subscribed components observe. Narrow selections and stable derived results reduce unnecessary work; returning a new object on every evaluation can trigger updates.

**Practical example:** Subscribe to a selected device rather than the entire Redux store.

**Simple code example:**

```javascript
const device = useSelector(s => s.devices.byId[id]);
```

**Memory keywords:** Selector, subscription, equality

### Q36. What is structural sharing?

**Answer:** Immutable updates replace changed paths while preserving references to unchanged branches. This supports efficient comparisons in Redux, React and other state or cache layers.

**Practical example:** Change one device name without recreating every record.

**Simple code example:**

```javascript
const next = { ...state, devices: { ...state.devices, [id]: updatedDevice } };
```

**Memory keywords:** Immutable, changed path, identity

### Q37. What is normalized frontend state?

**Answer:** It represents entities by ID and relationships through references rather than duplicated nested copies. It helps isolate updates and supports direct lookup where the domain requires it.

**Practical example:** Store each device once even if several widgets reference it.

**Simple code example:**

```javascript
const state = { ids: ['d1'], entities: { d1: { id: 'd1', name: 'Edge' } } };
```

**Memory keywords:** Entity, ID, duplication

### Q38. How do stable React keys improve performance and correctness?

**Answer:** Keys help React associate sibling elements with previous identities. Stable domain keys support state preservation during reordering, whereas unstable keys can cause unnecessary remounts.

**Practical example:** Keep an editable table row associated with its device after sorting.

**Simple code example:**

```jsx
rows.map(row => <Row key={row.id} row={row} />);
```

**Memory keywords:** Identity, reconciliation, remount

### Q39. What is React batching?

**Answer:** React can group multiple updates into fewer renders under supported circumstances. Batching reduces commit overhead but does not remove the cost of processing every update or all synchronous work.

**Practical example:** Set received data and loading state together.

**Simple code example:**

```javascript
setRows(data); setLoading(false);
```

**Memory keywords:** Batch, updates, commits

### Q40. What is useTransition?

**Answer:** It marks suitable state updates as nonurgent and exposes pending state. It improves scheduling opportunities but does not automatically move expensive computation off the main thread.

**Practical example:** Keep typing responsive while updating a costly result view.

**Simple code example:**

```javascript
const [pending, startTransition] = useTransition(); startTransition(() => setFilter(next));
```

**Memory keywords:** Priority, transition, pending

### Q41. What is useDeferredValue?

**Answer:** It allows a nonurgent part of the UI to lag behind a rapidly changing value during rendering. It is not a fixed-delay debounce and does not automatically prevent network requests.

**Practical example:** Let a large filtered list catch up with the latest search text.

**Simple code example:**

```javascript
const deferredQuery = useDeferredValue(query);
```

**Memory keywords:** Deferred render, priority, responsiveness

### Q42. What is React.lazy with Suspense?

**Answer:** React.lazy defers loading a component module, and Suspense displays an appropriate fallback while the component suspends. Place boundaries so unrelated content remains usable.

**Practical example:** Load an advanced visualization independently of the dashboard shell.

**Simple code example:**

```javascript
const Chart = lazy(() => import('./Chart')); // render within a Suspense boundary
```

**Memory keywords:** Lazy, Suspense, fallback

### Q43. How should effect dependencies be optimized?

**Answer:** Declare all reactive values needed by an effect and restructure logic when unnecessary identities cause repeated synchronization. Do not suppress dependencies merely to reduce executions.

**Practical example:** Reconnect a live subscription only when its relevant device changes.

**Simple code example:**

```javascript
useEffect(() => { const stop = subscribe(deviceId); return stop; }, [deviceId]);
```

**Memory keywords:** Dependency, synchronization, cleanup

### Q44. How can React effects cause memory leaks?

**Answer:** Effects that register timers, listeners or external subscriptions without appropriate cleanup can retain resources. They may also continue performing work after the owning view changes.

**Practical example:** Remove a resize listener when a chart unmounts.

**Simple code example:**

```javascript
useEffect(() => { window.addEventListener('resize', resize); return () => window.removeEventListener('resize', resize); }, [resize]);
```

**Memory keywords:** Effect cleanup, listener, retention

### Q45. What is list virtualization?

**Answer:** It renders a bounded subset of rows near the viewport rather than mounting every item. It reduces DOM and rendering costs but requires attention to sizing, focus and accessibility.

**Practical example:** Display a table containing tens of thousands of events.

**Simple code example:**

```jsx
<VirtualTable rows={rows} rowKey={r => r.id} /> // illustrative component
```

**Memory keywords:** Viewport, DOM, windowing

### Q46. What is overscan in a virtualized list?

**Answer:** Overscan renders additional items around the visible region to reduce blank areas during scrolling. Increasing it can smooth navigation but raises rendering and memory costs.

**Practical example:** Tune the number of off-screen rows rendered around a traffic table.

**Memory keywords:** Overscan, smoothness, render cost

### Q47. How does infinite scrolling differ from virtualization?

**Answer:** Infinite scrolling loads additional data as the user reaches a boundary; virtualization limits rendered elements. They solve different problems and can be combined with bounded data retention.

**Practical example:** Fetch event pages on demand and virtualize already loaded rows.

**Memory keywords:** Pagination, viewport, memory

### Q48. What is IntersectionObserver?

**Answer:** It asynchronously observes intersection changes between target elements and a root or viewport. It is useful for visibility-driven work without manually calculating every scroll position.

**Practical example:** Load another page when a sentinel becomes visible.

**Simple code example:**

```javascript
const observer = new IntersectionObserver(([entry]) => { if (entry.isIntersecting) loadNext(); }); observer.observe(sentinel);
```

**Memory keywords:** Visibility, observer, lazy load

### Q49. What is ResizeObserver?

**Answer:** It reports changes to element dimensions. Avoid resize feedback loops and disconnect it when the owning widget is disposed.

**Practical example:** Resize a chart when its dashboard panel changes size.

**Simple code example:**

```javascript
const ro = new ResizeObserver(entries => resizeChart(entries[0].contentRect)); ro.observe(panel);
```

**Memory keywords:** Element size, observer, cleanup

### Q50. How should imperative charts integrate with React?

**Answer:** Create and dispose chart instances at a clear lifecycle boundary, then update their data or options selectively. Avoid recreating the entire chart for every unrelated render.

**Practical example:** Keep an ECharts-like instance alive while replacing only its series data.

**Simple code example:**

```javascript
useEffect(() => { const chart = createChart(ref.current); chartRef.current = chart; return () => chart.dispose(); }, []);
```

**Memory keywords:** Chart instance, lifecycle, incremental update

## Senior profiling, networking and visualization (Q51–75)

### Q51. What is the React DevTools Profiler?

**Answer:** It records React rendering and commit information for selected interactions. Use it to identify costly components and update patterns, then verify effects with browser measurements.

**Practical example:** Investigate why changing one filter triggers an expensive chart render.

**Memory keywords:** React Profiler, commit, render duration

### Q52. What is Chrome DevTools Performance profiling?

**Answer:** It records browser activity such as scripting, layout, paint and network-related events. Correlate the trace with a specific user interaction rather than assuming every long stack is a bottleneck.

**Practical example:** Find whether a slow table sort is dominated by JavaScript or rendering.

**Memory keywords:** Trace, main thread, flame chart

### Q53. How do you profile frontend memory?

**Answer:** Compare memory behavior across repeated interactions and inspect heap snapshots or allocation profiles when appropriate. Retained objects and DOM nodes reveal different problems than temporary allocation peaks.

**Practical example:** Open and close a report panel repeatedly and inspect retained objects.

**Memory keywords:** Heap snapshot, retaining path, allocation

### Q54. What is a detached DOM node?

**Answer:** It is a node no longer attached to the document that remains reachable through JavaScript or another reference. Detached nodes are not automatically leaks unless unintended retention persists.

**Practical example:** Find an old chart container still referenced by an event listener.

**Memory keywords:** Detached DOM, reference, retention

### Q55. How should caches be bounded in the frontend?

**Answer:** Set appropriate lifetime and capacity policies and remove obsolete entries according to ownership. Unlimited query keys, chart history or custom maps can grow even when individual objects are small.

**Practical example:** Limit a custom recent-report cache.

**Simple code example:**

```javascript
cache.set(key, value); if (cache.size > 100) cache.delete(cache.keys().next().value); // FIFO example
```

**Memory keywords:** Capacity, eviction, retention

### Q56. What is a Web Worker?

**Answer:** A worker executes JavaScript in a separate execution context without direct DOM access. It can improve main-thread responsiveness for suitable CPU-heavy work, but messaging and initialization have costs.

**Practical example:** Compute a histogram without blocking pointer interactions.

**Simple code example:**

```javascript
const worker = new Worker(new URL('./histogram.js', import.meta.url)); worker.postMessage(samples);
```

**Memory keywords:** Worker, CPU, message

### Q57. What are transferable objects?

**Answer:** Transferable objects can move supported underlying resources between execution contexts rather than copying them. Transferring an ArrayBuffer normally detaches it from the sender.

**Practical example:** Pass a large binary data buffer to a worker efficiently.

**Simple code example:**

```javascript
worker.postMessage(buffer, [buffer]);
```

**Memory keywords:** Transfer, ownership, detached buffer

### Q58. What are typed arrays?

**Answer:** Typed arrays provide numeric views over binary buffers with specified element representations. They can reduce overhead for suitable numeric workloads but require attention to precision and range.

**Practical example:** Store a large series of numeric chart values compactly.

**Simple code example:**

```javascript
const rates = new Float64Array(10000);
```

**Memory keywords:** Binary, numeric, representation

### Q59. How should expensive calculations be chunked?

**Answer:** Break work into bounded units and yield through suitable task scheduling when workers are unnecessary or unavailable. Repeated microtasks alone may not allow rendering or input processing to proceed.

**Practical example:** Process a large result in batches while keeping interactions responsive.

**Simple code example:**

```javascript
for (let i = 0; i < rows.length; i += 500) { processRows(rows.slice(i, i + 500)); await new Promise(r => setTimeout(r, 0)); }
```

**Memory keywords:** Chunking, yield, task

### Q60. What is idle scheduling?

**Answer:** Idle scheduling attempts to run low-priority work when the browser has available time. Idle callbacks can be delayed and support varies, so do not make required interactions depend on them.

**Practical example:** Warm a nonessential formatting cache during spare time.

**Simple code example:**

```javascript
if ('requestIdleCallback' in window) requestIdleCallback(warmCache, { timeout: 2000 });
```

**Memory keywords:** Idle, optional work, scheduling

### Q61. How do you prevent asynchronous request races?

**Answer:** Cancel obsolete requests when supported and guard result application by request identity or current selection. Network completion order does not necessarily match initiation order.

**Practical example:** Prevent a previous time-range response from replacing the current chart.

**Simple code example:**

```javascript
const version = ++requestVersion; const data = await load(range); if (version === requestVersion) render(data);
```

**Memory keywords:** Race, freshness, cancellation

### Q62. How does AbortController improve frontend efficiency?

**Answer:** It signals cancellation to supported operations, reducing unnecessary client work and potentially network or server work. It does not guarantee that already started backend processing stops.

**Practical example:** Abort a fetch when the selected device changes.

**Simple code example:**

```javascript
const c = new AbortController(); fetch(url, { signal: c.signal }).catch(handle); c.abort();
```

**Memory keywords:** AbortSignal, cancellation, obsolete request

### Q63. What is request deduplication?

**Answer:** It shares compatible in-flight work for the same resource identity instead of issuing redundant requests. Keys must include all result-changing inputs and relevant authorization scope.

**Practical example:** Two widgets reuse the same cached device summary request.

**Simple code example:**

```javascript
useQuery({ queryKey: ['summary', tenantId, id], queryFn: () => loadSummary(id) });
```

**Memory keywords:** Shared request, key, cache

### Q64. What is stale-while-revalidate behavior?

**Answer:** It allows eligible cached content to be shown while newer data is fetched according to a policy. Make freshness visible where stale data could affect operational decisions.

**Practical example:** Keep the last traffic chart visible with an updating indicator.

**Simple code example:**

```javascript
const { data, isFetching } = useQuery({ ...options, staleTime: 30000 });
```

**Memory keywords:** Freshness, cached data, background refresh

### Q65. How should polling be optimized?

**Answer:** Choose refresh intervals according to product freshness requirements and backend capacity, avoid unnecessary overlapping work and stop or reduce polling when appropriate.

**Practical example:** Refresh a visible summary periodically without continually fetching hidden reports.

**Simple code example:**

```javascript
useQuery({ ...options, refetchInterval: 10000, refetchIntervalInBackground: false });
```

**Memory keywords:** Polling, visibility, capacity

### Q66. When should WebSocket or SSE replace polling?

**Answer:** Use push mechanisms when update frequency, latency or communication direction justify persistent connections. Consider reconnection, fan-out, buffering, infrastructure cost and recovery semantics.

**Practical example:** Receive device-status changes through SSE instead of repeated empty requests.

**Simple code example:**

```javascript
const source = new EventSource('/api/status/events'); source.onmessage = e => updateStatus(JSON.parse(e.data));
```

**Memory keywords:** Push, SSE, WebSocket

### Q67. How should high-frequency streaming UI updates be controlled?

**Answer:** Separate message arrival rate from visual update cadence and use bounded buffers or aggregation. Preserve required accuracy and ordering when coalescing updates.

**Practical example:** Render traffic summaries several times a second rather than rerendering for every sample.

**Simple code example:**

```javascript
latest = sample; // consume latest snapshot at a controlled render cadence
```

**Memory keywords:** Coalescing, render cadence, bounded buffer

### Q68. What is chart downsampling?

**Answer:** It reduces the number of displayed points while trying to preserve relevant visual or statistical properties. Select the method according to whether peaks, trends, extrema or exact totals must survive.

**Practical example:** Plot a long time range using a resolution suited to chart width.

**Memory keywords:** Downsampling, resolution, accuracy

### Q69. How do SVG and Canvas differ for visualization performance?

**Answer:** SVG represents elements in a retained document model, while Canvas draws pixels through an imperative API. SVG supports convenient per-element interactions; Canvas can handle dense drawing efficiently but needs explicit interaction and accessibility strategies.

**Practical example:** Use SVG for a small annotated chart and Canvas for a dense time series.

**Memory keywords:** SVG, Canvas, density

### Q70. When should WebGL be considered?

**Answer:** WebGL can use GPU-oriented rendering for large visual workloads. It introduces shader, memory, compatibility and context-loss considerations, so choose it based on measured needs rather than novelty.

**Practical example:** Render a dense interactive scatter plot when ordinary Canvas is insufficient.

**Memory keywords:** GPU, WebGL, rendering scale

### Q71. How can chart animations affect performance?

**Answer:** Animations add repeated visual and computational work and can compete with live updates. Reduce unnecessary animation for dense or rapidly changing charts and respect reduced-motion preferences.

**Practical example:** Disable animation for a frequently updated live traffic chart.

**Simple code example:**

```javascript
const options = { animation: false }; // chart-library-specific option
```

**Memory keywords:** Animation, frame cost, reduced motion

### Q72. How do you optimize image delivery?

**Answer:** Choose suitable formats, compression, dimensions and responsive sources. Reserve layout space and avoid deferring a genuinely critical image unnecessarily.

**Practical example:** Serve a smaller preview on narrow screens.

**Simple code example:**

```html
<img src="preview-640.webp" srcset="preview-640.webp 640w, preview-1280.webp 1280w" sizes="(max-width: 700px) 100vw, 640px" width="640" height="360" alt="Report">
```

**Memory keywords:** Responsive image, bytes, layout

### Q73. How should font loading be optimized?

**Answer:** Use necessary font variants, subsets and suitable font-display behavior; preload only justified critical fonts. Fallback metrics can influence layout stability during swaps.

**Practical example:** Avoid downloading unused font weights for the dashboard.

**Simple code example:**

```css
@font-face { font-family: UI; src: url('/ui.woff2') format('woff2'); font-display: swap; }
```

**Memory keywords:** WOFF2, font-display, subset

### Q74. How do you identify bundle-size regressions?

**Answer:** Compare production build outputs and dependency composition against a baseline using a bundle analyzer. Evaluate compressed transfer size and execution costs, not only raw file size.

**Practical example:** Detect a large charting dependency accidentally included in the initial route.

**Memory keywords:** Bundle analysis, regression, dependency

### Q75. How do you validate a frontend optimization?

**Answer:** Reproduce the same interaction with representative devices and data, capture a baseline, change one meaningful factor and compare user-visible results. Check correctness, accessibility and resource costs before shipping.

**Practical example:** Compare interaction latency before and after virtualizing an event table.

**Memory keywords:** Baseline, experiment, regression

## Architect-level performance and scalability (Q76–100)

### Q76. What are Core Web Vitals?

**Answer:** They are user-experience metrics covering loading, responsiveness and visual stability: LCP, INP and CLS. They provide important signals but do not replace domain-specific measurements for complex applications.

**Practical example:** Track initial dashboard loading and interaction performance in the field.

**Memory keywords:** LCP, INP, CLS

### Q77. What is Largest Contentful Paint (LCP)?

**Answer:** LCP measures when the largest eligible visible content element is rendered during initial loading, according to metric rules. A commonly used good threshold is 2.5 seconds or less at the 75th percentile.

**Practical example:** Improve the time until an important dashboard heading or image appears.

**Memory keywords:** LCP, loading, largest content

### Q78. What is Interaction to Next Paint (INP)?

**Answer:** INP evaluates interaction responsiveness using the latency from eligible input through processing and the next presentation, with metric-specific aggregation. A good field threshold is 200 milliseconds or less at the 75th percentile.

**Practical example:** Measure responsiveness when selecting a device or changing chart filters.

**Memory keywords:** INP, input delay, presentation

### Q79. What is Cumulative Layout Shift (CLS)?

**Answer:** CLS measures unexpected visual layout instability using a defined session-window aggregation. A good field threshold is 0.1 or less at the 75th percentile.

**Practical example:** Reserve space for asynchronously loaded widgets to avoid moving controls.

**Simple code example:**

```css
.chart-skeleton { min-height: 320px; }
```

**Memory keywords:** CLS, stability, reserved space

### Q80. How do field and lab performance measurements differ?

**Answer:** Field measurements come from real users and conditions, while lab tests use controlled environments for diagnosis and reproducibility. Use both because a lab score may not represent real production behavior.

**Practical example:** Reproduce a slow field interaction locally using comparable device and network conditions.

**Memory keywords:** RUM, lab, representative workload

### Q81. What is Time to First Byte (TTFB)?

**Answer:** TTFB measures the time until the first response byte under the measurement's navigation or resource definition. It includes more than backend processing alone and can influence downstream loading.

**Practical example:** Investigate a slow initial response through network timing and backend tracing.

**Memory keywords:** TTFB, network, origin

### Q82. What is real user monitoring (RUM)?

**Answer:** RUM collects selected performance measurements from actual application usage. Apply sampling, aggregation and privacy safeguards to keep monitoring useful and affordable.

**Practical example:** Compare interaction latency across dashboard routes and device classes.

**Simple code example:**

```javascript
onINP(metric => sendMetric(metric)); // web-vitals helper
```

**Memory keywords:** Field data, sampling, privacy

### Q83. What is the Performance API?

**Answer:** Browser performance interfaces expose timings, marks, measures and supported observation entries. Use standardized metrics where available and custom marks for meaningful application workflows.

**Practical example:** Measure the time spent preparing a chart dataset.

**Simple code example:**

```javascript
performance.mark('start'); transform(rows); performance.mark('end'); performance.measure('transform', 'start', 'end');
```

**Memory keywords:** Marks, measures, timing

### Q84. How should frontend telemetry be designed?

**Answer:** Capture bounded, actionable measurements with route or operation categories and correlation IDs where appropriate. Avoid sensitive URLs, payloads and uncontrolled high-cardinality labels.

**Practical example:** Link a slow chart load to its backend request without collecting the raw data.

**Simple code example:**

```javascript
report({ operation: 'loadChart', durationMs, requestId });
```

**Memory keywords:** Telemetry, correlation, cardinality

### Q85. How should frontend performance budgets be enforced in CI?

**Answer:** Track production artifact sizes and representative automated performance scenarios with explicit tolerances. Account for measurement variability and investigate regressions rather than treating a single noisy run as conclusive.

**Practical example:** Reject a large unexpected increase in initial route JavaScript.

**Memory keywords:** CI, budget, regression gate

### Q86. How do CSR and SSR affect performance?

**Answer:** Client-side rendering requires browser execution to produce UI; server-side rendering can deliver initial HTML earlier but adds server work and hydration costs. Choose according to content, interactivity and measured latency.

**Practical example:** Use a lightweight rendered shell while an authenticated dashboard fetches interactive data.

**Memory keywords:** CSR, SSR, hydration

### Q87. What is hydration cost?

**Answer:** Hydration attaches client behavior to server-rendered HTML and can require significant JavaScript parsing and execution. Visible content is not necessarily fully interactive until required client work completes.

**Practical example:** Investigate a server-rendered page that appears quickly but responds slowly.

**Memory keywords:** Hydration, interactivity, main thread

### Q88. How can Server Components affect frontend performance?

**Answer:** A supporting framework can execute suitable components on the server and avoid shipping their implementation as client JavaScript. Network payload, server execution and client boundaries still need optimization.

**Practical example:** Keep a noninteractive report section on the server and interactive controls on the client.

**Memory keywords:** Server Components, client bundle, boundary

### Q89. What is progressive rendering?

**Answer:** Progressive rendering reveals meaningful content as it becomes available instead of waiting for every dependency. Choose loading boundaries that preserve layout and user task continuity.

**Practical example:** Display the dashboard shell and available summaries while a historical chart loads.

**Simple code example:**

```jsx
<Suspense fallback={<ChartSkeleton />}><HistoricalChart /></Suspense>
```

**Memory keywords:** Progressive UI, boundary, perceived speed

### Q90. How should frontend API waterfalls be reduced?

**Answer:** Parallelize independent operations, prefetch justified dependencies and redesign unnecessarily sequential API contracts. Preserve authorization and avoid overfetching just to combine requests.

**Practical example:** Load device metadata and independent traffic summaries concurrently.

**Simple code example:**

```javascript
const [devices, traffic] = await Promise.all([loadDevices(), loadTraffic()]);
```

**Memory keywords:** Waterfall, parallelism, dependency

### Q91. How should GraphQL requests be optimized for dashboards?

**Answer:** Select required fields, bound list sizes and coordinate server-side batching and query-cost limits. Fewer HTTP requests do not necessarily mean less database or browser work.

**Practical example:** Fetch device labels and aggregated chart values rather than all raw events.

**Simple code example:**

```graphql
query Summary { devices(limit: 20) { id name } traffic { total } }
```

**Memory keywords:** Selection, bounded query, aggregation

### Q92. How should REST or GraphQL payloads be designed for performance?

**Answer:** Return data at the granularity needed by the user task, including pagination, filtering and aggregation when appropriate. Avoid requiring the browser to download and transform an entire source dataset.

**Practical example:** Return per-minute traffic buckets for a one-day overview.

**Memory keywords:** Payload, granularity, backend aggregation

### Q93. How should server-state cache policies be selected?

**Answer:** Use resource-specific freshness, retention and invalidation policies based on update frequency and consequences of stale data. Scope keys by all relevant inputs and identity boundaries.

**Practical example:** Cache device inventory longer than rapidly changing traffic measurements.

**Simple code example:**

```javascript
useQuery({ ...inventoryOptions, staleTime: 60000, gcTime: 300000 });
```

**Memory keywords:** Server state, freshness, retention

### Q94. How should a frontend handle degraded backend performance?

**Answer:** Use bounded deadlines, independent loading and error states, appropriate stale data and targeted retry policies. Avoid hiding failures or retrying indefinitely across every widget.

**Practical example:** Keep existing healthy charts visible when one report service times out.

**Memory keywords:** Degradation, isolation, retry

### Q95. How should large dashboard widgets be isolated?

**Answer:** Assign each widget a clear data and rendering boundary, and avoid unnecessary subscriptions to unrelated global updates. Use suitable error and loading boundaries while sharing genuinely common resources.

**Practical example:** Prevent a failed historical visualization from disabling the entire dashboard.

**Simple code example:**

```jsx
<WidgetBoundary><TrafficChart /></WidgetBoundary> // application-defined boundary
```

**Memory keywords:** Widget, isolation, ownership

### Q96. How should microfrontend performance be governed?

**Answer:** Define shared dependency and loading policies, coordinate route boundaries and measure the combined application rather than each module alone. Independent deployments can otherwise duplicate frameworks or introduce network waterfalls.

**Practical example:** Avoid loading several copies of common UI libraries across embedded features.

**Memory keywords:** Microfrontend, shared dependency, integration

### Q97. What is adaptive data resolution?

**Answer:** It selects a suitable level of aggregation or detail for the current viewport, time range and task. Preserve required statistical meaning and allow drill-down when finer data is needed.

**Practical example:** Use hourly buckets for a month and finer buckets for a five-minute investigation.

**Memory keywords:** Resolution, aggregation, drill-down

### Q98. How should performance optimization preserve accessibility?

**Answer:** Test keyboard behavior, focus, semantic structure, screen-reader support and reduced motion when changing rendering strategies. Faster visual rendering is not a success if essential interactions become inaccessible.

**Practical example:** Ensure a virtualized table still supports understandable navigation and focus management.

**Memory keywords:** Accessibility, keyboard, semantics

### Q99. How should performance changes be rolled out safely?

**Answer:** Use measured baselines, focused changes, staged deployment or feature flags when appropriate, and monitor both speed and functional regressions. Define rollback criteria before high-risk architectural changes.

**Practical example:** Roll out a new chart renderer to a subset of sessions and compare latency and errors.

**Simple code example:**

```javascript
const ChartImpl = flags.newRenderer ? NewChart : LegacyChart;
```

**Memory keywords:** Feature flag, rollout, rollback

### Q100. How would you architect a high-performance enterprise analytics frontend?

**Answer:** I would use cohesive feature boundaries, narrow state subscriptions, bounded server queries, adaptive chart resolution and virtualized tables. I would isolate CPU-heavy work when justified, control streaming cadence, manage cache lifetime and measure real user workflows with explicit performance budgets.

**Practical example:** Keep a large live dashboard responsive while users filter, zoom and investigate independently updating widgets.

**Memory keywords:** Architecture, scalability, RUM

