# React Query (TanStack Query v5) — 100 Conceptual Interview Questions

Always-visible answers, practical examples and short illustrative snippets. Examples assume relevant imports, surrounding application declarations and compatible v5 APIs. No output-prediction exercises.

## Fundamentals and cache lifecycle (Q1–25)

### Q1. What is TanStack Query?

**Answer:** It is an asynchronous server-state management library. It coordinates fetching, caching and synchronization of remote data instead of making every component implement its own request lifecycle.

**Practical example:** Share fetched metrics between dashboard widgets.

**Simple code example:**

```javascript
import { useQuery } from '@tanstack/react-query';
```

**Memory keywords:** Server state, cache, synchronization

### Q2. How does server state differ from client state?

**Answer:** Server state is owned externally and can become outdated independently of the UI. Client state describes local choices such as an open panel or selected tab.

**Practical example:** Keep chart mode in local state and retrieve traffic records through a query.

**Simple code example:**

```javascript
const [mode, setMode] = useState('line');
```

**Memory keywords:** Ownership, freshness, UI state

### Q3. What problem does React Query solve compared with useEffect fetching?

**Answer:** It provides a common model for request status, cache reuse, retries and synchronization. Effects can fetch data, but equivalent production behavior requires additional coordination and cleanup.

**Practical example:** Replace duplicated loading and error handling in several chart components.

**Simple code example:**

```javascript
const result = useQuery({ queryKey: ['devices'], queryFn: fetchDevices });
```

**Memory keywords:** Lifecycle, deduplication, cache

### Q4. What is QueryClient?

**Answer:** QueryClient provides the central API for managing queries and mutations, their caches and defaults. Use a stable client instance for the intended application boundary.

**Practical example:** Create the client once for a browser application.

**Simple code example:**

```javascript
const queryClient = new QueryClient();
```

**Memory keywords:** Client, cache, defaults

### Q5. What is QueryClientProvider?

**Answer:** It supplies a QueryClient to React descendants through context. Hooks obtain the client from this provider unless an explicit supported client argument is supplied.

**Practical example:** Wrap an application so its widgets share cache state.

**Simple code example:**

```jsx
<QueryClientProvider client={queryClient}><App /></QueryClientProvider>
```

**Memory keywords:** Provider, context, client

### Q6. What is useQuery?

**Answer:** useQuery observes an asynchronous query identified by a key and exposes its data and lifecycle state. Its query function is responsible for retrieving or computing the promised value.

**Practical example:** Read a device list in a table component.

**Simple code example:**

```javascript
const { data, error } = useQuery({ queryKey: ['devices'], queryFn: fetchDevices });
```

**Memory keywords:** Observer, query, data

### Q7. What is a query key?

**Answer:** A query key is an array describing the identity of cached data. Include every variable that changes the result so different requests do not accidentally share a cache entry.

**Practical example:** Identify traffic data by device and selected range.

**Simple code example:**

```javascript
const key = ['traffic', deviceId, range];
```

**Memory keywords:** Identity, dependency, key

### Q8. What is a query function?

**Answer:** A query function returns data or a promise resolving to data, or throws/rejects to report failure. Successful data must not be undefined.

**Practical example:** Request a metrics endpoint and return parsed records.

**Simple code example:**

```javascript
const fetchMetrics = async () => { const r = await fetch('/api/metrics'); if (!r.ok) throw Error('Request failed'); return r.json(); };
```

**Memory keywords:** Promise, rejection, response

### Q9. How do query keys handle objects?

**Answer:** The default key hashing is deterministic for supported serializable keys, including object property order normalization. Array element order still matters.

**Practical example:** Use a filter object as part of a key without depending on its reference identity.

**Simple code example:**

```javascript
const key = ['metrics', { region, range }];
```

**Memory keywords:** Hashing, serialization, order

### Q10. What is the query status?

**Answer:** In v5 the status describes pending, error or success. It represents the data lifecycle rather than whether network activity is occurring at this moment.

**Practical example:** Show a recoverable error after a failed initial request.

**Simple code example:**

```jsx
if (query.isError) return <ErrorMessage error={query.error} />;
```

**Memory keywords:** Pending, success, error

### Q11. What is fetchStatus?

**Answer:** fetchStatus describes fetching, paused or idle activity independently of the data status. A successful query can be fetching again in the background.

**Practical example:** Show a refresh indicator while existing data remains visible.

**Simple code example:**

```javascript
const refreshing = query.fetchStatus === 'fetching';
```

**Memory keywords:** Fetching, paused, idle

### Q12. How do isPending, isLoading and isFetching differ?

**Answer:** isPending indicates pending status; isFetching indicates active fetching; isLoading in v5 combines pending with fetching. A disabled query can be pending without loading.

**Practical example:** Distinguish an initial spinner from background refresh.

**Simple code example:**

```javascript
const { isPending, isLoading, isFetching } = useQuery(options);
```

**Memory keywords:** Status, activity, loading

### Q13. What is staleTime?

**Answer:** staleTime defines how long successful data is treated as fresh under the relevant observer configuration. Stale data is still usable and may be refreshed when a trigger occurs.

**Practical example:** Keep device configuration fresh for one minute.

**Simple code example:**

```javascript
useQuery({ ...options, staleTime: 60000 });
```

**Memory keywords:** Freshness, stale, refetch

### Q14. What is gcTime?

**Answer:** gcTime controls how long unused query data is retained before garbage collection. It is not the duration for which an active query remains fresh.

**Practical example:** Keep inactive report data available for ten minutes.

**Simple code example:**

```javascript
useQuery({ ...options, gcTime: 600000 });
```

**Memory keywords:** Inactive, retention, eviction

### Q15. How do staleTime and gcTime differ?

**Answer:** One governs freshness decisions and the other governs unused-cache lifetime. Increasing gcTime does not by itself prevent a stale query from refetching.

**Practical example:** Reuse a cached report on navigation while deciding separately whether it needs refresh.

**Simple code example:**

```javascript
useQuery({ ...options, staleTime: 30000, gcTime: 300000 });
```

**Memory keywords:** Freshness, lifecycle, retention

### Q16. What is an active query?

**Answer:** An active query has an enabled observer, while cached entries can also exist without active observers. Activity affects automatic refetching and invalidation behavior.

**Practical example:** A mounted enabled device table observes its query.

**Simple code example:**

```javascript
const result = useQuery({ ...options, enabled: true });
```

**Memory keywords:** Observer, active, cache

### Q17. What is background refetching?

**Answer:** A query may retrieve a newer result while continuing to expose already cached data. This avoids unnecessarily replacing usable content with a full-page loading state.

**Practical example:** Refresh traffic while the previous chart remains visible.

**Simple code example:**

```jsx
return <><Chart data={data} />{isFetching && <small>Refreshing</small>}</>;
```

**Memory keywords:** Refresh, cached data, UX

### Q18. What is useMutation?

**Answer:** useMutation manages the state and execution of an operation, commonly a server write. It does not automatically infer which related query caches need updating.

**Practical example:** Submit a new device name and handle its result.

**Simple code example:**

```javascript
const mutation = useMutation({ mutationFn: renameDevice });
```

**Memory keywords:** Mutation, write, lifecycle

### Q19. How do queries and mutations differ?

**Answer:** Queries represent reusable asynchronous data reads or computations; mutations represent explicitly triggered operations with their own execution lifecycle. Writes require deliberate cache reconciliation.

**Practical example:** Retrieve a device list with a query and create a device with a mutation.

**Simple code example:**

```javascript
mutation.mutate({ name: 'Edge' });
```

**Memory keywords:** Read, write, reconciliation

### Q20. What is useQueryClient?

**Answer:** It retrieves the QueryClient associated with a component's provider. It is useful when an event or mutation needs to interact with cached data.

**Practical example:** Refresh related queries after saving configuration.

**Simple code example:**

```javascript
const client = useQueryClient();
```

**Memory keywords:** Context, client API, invalidation

### Q21. What is query invalidation?

**Answer:** Invalidation marks matching cached data as invalid, normally allowing active eligible queries to fetch again. It is a way to reconcile data after a known server change.

**Practical example:** Refresh device lists after creating a device.

**Simple code example:**

```javascript
await client.invalidateQueries({ queryKey: ['devices'] });
```

**Memory keywords:** Invalidation, matching, refresh

### Q22. What is refetch?

**Answer:** refetch explicitly requests another fetch for an existing observed query. It should not be used to pass arbitrary new query parameters; change the key for a different data identity.

**Practical example:** Provide a manual refresh button.

**Simple code example:**

```jsx
<button onClick={() => query.refetch()}>Refresh</button>
```

**Memory keywords:** Manual fetch, existing key, trigger

### Q23. What is enabled?

**Answer:** enabled controls whether a query observer automatically runs or refetches. It is useful for prerequisites, rather than as the default approach to all data fetching.

**Practical example:** Wait until a device ID is available.

**Simple code example:**

```javascript
useQuery({ queryKey: ['device', id], queryFn: () => fetchDevice(id), enabled: Boolean(id) });
```

**Memory keywords:** Prerequisite, observer, dependency

### Q24. What is select?

**Answer:** select transforms the data exposed to a particular query observer without replacing the underlying cached query result. Keep transformations pure and efficient.

**Practical example:** Expose only device names to a dropdown.

**Simple code example:**

```javascript
useQuery({ ...deviceOptions, select: rows => rows.map(r => r.name) });
```

**Memory keywords:** Projection, observer, cache

### Q25. What are Query Devtools?

**Answer:** They provide a development interface for inspecting query keys, cached values, activity and lifecycle states. Use them alongside network and browser profiling tools.

**Practical example:** Investigate why a report unexpectedly fetches again.

**Simple code example:**

```jsx
<ReactQueryDevtools initialIsOpen={false} />
```

**Memory keywords:** Debugging, cache inspection, lifecycle

## Intermediate query behavior and cache operations (Q26–50)

### Q26. How should dependent queries be implemented?

**Answer:** Give the downstream query a key containing its actual dependency and enable it only when that dependency exists. This avoids requests with invalid arguments.

**Practical example:** Retrieve interfaces after loading a selected device.

**Simple code example:**

```javascript
useQuery({ queryKey: ['interfaces', device?.id], queryFn: () => fetchInterfaces(device.id), enabled: Boolean(device?.id) });
```

**Memory keywords:** Dependency, enabled, key

### Q27. What is useQueries?

**Answer:** useQueries observes a dynamic collection of queries in one hook. Each query should have a meaningful identity; handle duplicated keys and combined results deliberately.

**Practical example:** Load independent summaries for selected devices.

**Simple code example:**

```javascript
const results = useQueries({ queries: ids.map(id => ({ queryKey: ['summary', id], queryFn: () => fetchSummary(id) })) });
```

**Memory keywords:** Dynamic queries, parallelism, observers

### Q28. How can independent queries run in parallel?

**Answer:** Separate non-suspending useQuery calls can initiate independent work during the same rendering lifecycle. When using Suspense, use suitable parallel suspense APIs or separate boundaries to avoid sequential suspension.

**Practical example:** Load traffic and routing summaries independently.

**Simple code example:**

```javascript
const traffic = useQuery(trafficOptions); const routes = useQuery(routeOptions);
```

**Memory keywords:** Parallel, independent, waterfall

### Q29. What is a request waterfall?

**Answer:** A waterfall occurs when one request starts only after another completes. Dependencies may require it, but unnecessary sequencing increases end-to-end latency.

**Practical example:** Combine or parallelize independently available dashboard requests.

**Memory keywords:** Latency, sequence, dependency

### Q30. How does request deduplication work?

**Answer:** Observers of the same query identity within the same client generally share its in-flight fetch rather than creating independent fetches. Different clients and keys do not share that work automatically.

**Practical example:** Two panels request the same device summary.

**Simple code example:**

```javascript
useQuery({ queryKey: ['summary', id], queryFn: () => fetchSummary(id) });
```

**Memory keywords:** In-flight, key, shared promise

### Q31. What is QueryFunctionContext?

**Answer:** It provides request-related information to the query function, including queryKey, signal and, for infinite queries, pageParam. Using these inputs can make query functions reusable and cancellation-aware.

**Practical example:** Read an ID directly from a query key.

**Simple code example:**

```javascript
const load = ({ queryKey, signal }) => fetchDevice(queryKey[1], signal);
```

**Memory keywords:** Context, signal, key

### Q32. How does query cancellation work?

**Answer:** TanStack Query supplies an AbortSignal to query functions. Consume it in supported I/O so cancellation can stop the request; otherwise abandoned work may still finish and populate cache.

**Practical example:** Abort a fetch after switching the selected filter.

**Simple code example:**

```javascript
useQuery({ queryKey: ['metrics', range], queryFn: ({ signal }) => fetchMetrics(range, signal) });
```

**Memory keywords:** AbortSignal, cooperative, lifecycle

### Q33. What does cancelQueries do?

**Answer:** It cancels matching query work at the client level and can propagate an abort to supporting query functions. It is useful before applying optimistic cache changes.

**Practical example:** Prevent an ongoing fetch from overwriting a planned optimistic update.

**Simple code example:**

```javascript
await client.cancelQueries({ queryKey: ['devices'] });
```

**Memory keywords:** Cancel, matching, optimistic update

### Q34. How should query retries be configured?

**Answer:** Retry only appropriate failures and bound the number of attempts. Permanent validation and authorization errors generally should not be retried automatically.

**Practical example:** Retry transient service failures but not a known invalid request.

**Simple code example:**

```javascript
retry: (count, error) => count < 2 && error.status >= 500
```

**Memory keywords:** Retry, transient, bounded

### Q35. What is retryDelay?

**Answer:** retryDelay controls the delay between retry attempts. Use a bounded backoff strategy with jitter where needed to reduce synchronized load.

**Practical example:** Spread retries during a temporary API outage.

**Simple code example:**

```javascript
retryDelay: attempt => Math.min(1000 * 2 ** attempt, 30000) * (0.5 + Math.random())
```

**Memory keywords:** Backoff, jitter, delay

### Q36. How does refetchOnWindowFocus work?

**Answer:** It controls whether an eligible query refetches when the app regains focus, typically when data is stale. Choose the policy according to the data's actual freshness requirements.

**Practical example:** Refresh operational data after returning to a tab.

**Simple code example:**

```javascript
useQuery({ ...options, refetchOnWindowFocus: true });
```

**Memory keywords:** Focus, freshness, refresh

### Q37. How does refetchOnReconnect work?

**Answer:** It controls eligible refetches when connectivity is restored, usually for stale data. This helps recover from temporary connection disruptions.

**Practical example:** Update a previously opened report after reconnecting.

**Simple code example:**

```javascript
useQuery({ ...options, refetchOnReconnect: true });
```

**Memory keywords:** Reconnect, stale, recovery

### Q38. How does refetchOnMount work?

**Answer:** It controls whether a mounting observer triggers an eligible refetch. Cached data freshness and the configured option influence this behavior.

**Practical example:** Reuse a recently loaded list when navigating back.

**Simple code example:**

```javascript
useQuery({ ...options, refetchOnMount: true });
```

**Memory keywords:** Mount, cache, freshness

### Q39. How is polling configured?

**Answer:** refetchInterval requests periodic refreshes for an enabled observer; freshness settings do not replace its interval policy. Tune the interval to service capacity and product needs.

**Practical example:** Refresh a live traffic summary every ten seconds.

**Simple code example:**

```javascript
useQuery({ ...options, refetchInterval: 10000 });
```

**Memory keywords:** Polling, interval, capacity

### Q40. What is refetchIntervalInBackground?

**Answer:** It allows interval-based refreshes while the tab is in the background when the environment permits. Browser throttling can still affect timing and unnecessary polling wastes resources.

**Practical example:** Disable background polling for a report that is not currently visible.

**Simple code example:**

```javascript
useQuery({ ...options, refetchInterval: 10000, refetchIntervalInBackground: false });
```

**Memory keywords:** Visibility, polling, resources

### Q41. What is initialData?

**Answer:** initialData supplies real starting data for a query cache entry when it has not already been populated. Its freshness interpretation depends on staleTime and any supplied update timestamp.

**Practical example:** Seed a device detail from a known complete cached record.

**Simple code example:**

```javascript
useQuery({ ...deviceOptions, initialData: knownDevice });
```

**Memory keywords:** Seed, cache, freshness

### Q42. What is placeholderData?

**Answer:** placeholderData supplies temporary observer data while a query is pending and does not persist it as the query's authoritative cache result. It supports smoother transitions.

**Practical example:** Keep a table layout visible while its next page loads.

**Simple code example:**

```javascript
useQuery({ ...options, placeholderData: previous => previous });
```

**Memory keywords:** Placeholder, observer, transition

### Q43. How do initialData and placeholderData differ?

**Answer:** Initial data populates the query cache when appropriate; placeholder data is temporary presentation data for an observer. Use initial data only when it can legitimately represent the requested resource.

**Practical example:** Use a complete existing detail record as initial data and prior-page rows as placeholder data.

**Memory keywords:** Cache, temporary, authoritative

### Q44. What is initialDataUpdatedAt?

**Answer:** It communicates the actual age of initial data so freshness checks do not treat older seed data as newly fetched. This is especially useful when seeding from another cached query.

**Practical example:** Seed details using a list cache's update timestamp.

**Simple code example:**

```javascript
initialDataUpdatedAt: () => client.getQueryState(['devices'])?.dataUpdatedAt
```

**Memory keywords:** Timestamp, seed, freshness

### Q45. What is queryOptions?

**Answer:** queryOptions is a helper for defining reusable query configurations with TypeScript inference. The same key and function can be shared by hooks and prefetching APIs.

**Practical example:** Centralize a device detail query definition.

**Simple code example:**

```javascript
const deviceOptions = id => queryOptions({ queryKey: ['device', id], queryFn: () => fetchDevice(id) });
```

**Memory keywords:** Options factory, inference, reuse

### Q46. How should query key factories be designed?

**Answer:** Use consistent domain prefixes and explicit parameters to support targeted cache operations. Keep factories close to the feature that owns the remote resource.

**Practical example:** Separate device collection and individual-device keys.

**Simple code example:**

```javascript
const keys = { all: ['devices'], detail: id => ['devices', 'detail', id] };
```

**Memory keywords:** Factory, namespace, matching

### Q47. What is partial query-key matching?

**Answer:** Client cache operations can match a key prefix or use stricter filters. This enables invalidating a related group without manually enumerating every cached combination.

**Practical example:** Invalidate all device-related queries after a topology change.

**Simple code example:**

```javascript
client.invalidateQueries({ queryKey: ['devices'] });
```

**Memory keywords:** Prefix, filter, invalidation

### Q48. What is exact query matching?

**Answer:** The exact filter restricts matching to the specified key identity rather than all keys sharing its prefix. Use it when broader operations would cause unnecessary work.

**Practical example:** Refresh just the collection entry, not every device detail.

**Simple code example:**

```javascript
client.invalidateQueries({ queryKey: ['devices'], exact: true });
```

**Memory keywords:** Exact, scope, key

### Q49. How does getQueryData work?

**Answer:** It synchronously retrieves existing cached data for a specific key, returning undefined if no data is present. It does not subscribe the caller or initiate network work.

**Practical example:** Read a cached record while preparing an optimistic change.

**Simple code example:**

```javascript
const previous = client.getQueryData(['device', id]);
```

**Memory keywords:** Synchronous, cache read, snapshot

### Q50. How does setQueryData work?

**Answer:** It synchronously writes data for a specific cache key and can create an entry when given defined data. Updater functions should preserve immutability and avoid unrelated writes.

**Practical example:** Apply a server-confirmed device update to its detail cache.

**Simple code example:**

```javascript
client.setQueryData(['device', id], updatedDevice);
```

**Memory keywords:** Cache write, updater, immutable

## Senior mutations, pagination and troubleshooting (Q51–75)

### Q51. What is setQueriesData?

**Answer:** It applies an updater to existing queries matching a filter rather than creating new cache entries. Use it when a confirmed change affects several cached representations.

**Practical example:** Update a renamed device in multiple cached device lists.

**Simple code example:**

```javascript
client.setQueriesData({ queryKey: ['devices', 'list'] }, old => old?.map(d => d.id === updated.id ? updated : d));
```

**Memory keywords:** Bulk update, matching, immutability

### Q52. What is fetchQuery?

**Answer:** It retrieves query data imperatively, using the cache when its configured freshness allows and otherwise fetching. It returns data or rejects on failure.

**Practical example:** Load required data before entering a report route.

**Simple code example:**

```javascript
const data = await client.fetchQuery(deviceOptions(id));
```

**Memory keywords:** Imperative, freshness, promise

### Q53. What is prefetchQuery?

**Answer:** It warms a query cache before a consumer needs it and returns no data to the caller. Unlike fetchQuery, it does not propagate fetch errors in the same way.

**Practical example:** Prefetch a likely next report when the user hovers over its link.

**Simple code example:**

```javascript
void client.prefetchQuery(deviceOptions(id));
```

**Memory keywords:** Prefetch, cache warmup, navigation

### Q54. What is ensureQueryData?

**Answer:** It returns existing cached data when available and fetches when missing; optional stale revalidation can occur in the background. It is useful for route loaders.

**Practical example:** Ensure device data exists before rendering an investigation.

**Simple code example:**

```javascript
const device = await client.ensureQueryData(deviceOptions(id));
```

**Memory keywords:** Ensure, loader, cache

### Q55. How do invalidateQueries and refetchQueries differ?

**Answer:** Invalidation marks matching entries invalid and normally refreshes eligible active queries; refetchQueries explicitly requests fetching for eligible matches. Choose according to whether a resource changed or an immediate fetch is desired.

**Practical example:** Invalidate related resources after a successful write.

**Simple code example:**

```javascript
await client.invalidateQueries({ queryKey: ['reports'] });
```

**Memory keywords:** Invalidation, refetch, eligibility

### Q56. How do removeQueries and resetQueries differ?

**Answer:** Removal deletes matching entries from cache. Reset returns matching queries to their initial state and can refetch active queries; account for mounted consumers and in-flight work when using either.

**Practical example:** Discard sensitive cached reports after leaving an account.

**Simple code example:**

```javascript
client.removeQueries({ queryKey: ['privateReports'] });
```

**Memory keywords:** Removal, reset, lifecycle

### Q57. What is QueryCache?

**Answer:** QueryCache manages query objects and exposes cache-level events and callbacks. Application components usually use QueryClient and hooks rather than manipulating internal query objects.

**Practical example:** Centralize error reporting for failed queries.

**Simple code example:**

```javascript
const cache = new QueryCache({ onError: error => reportError(error) });
```

**Memory keywords:** Cache, events, callbacks

### Q58. What is MutationCache?

**Answer:** MutationCache stores mutation records and lifecycle information. It can provide centralized handling of mutation outcomes without relying solely on component-level callbacks.

**Practical example:** Record failed write operations with safe diagnostics.

**Simple code example:**

```javascript
const mutationCache = new MutationCache({ onError: error => reportWriteError(error) });
```

**Memory keywords:** Mutation record, lifecycle, diagnostics

### Q59. How do mutate and mutateAsync differ?

**Answer:** mutate starts a mutation and is convenient with lifecycle callbacks; mutateAsync returns a promise that can be awaited and rejects on failure. Await and catch that promise when using imperative orchestration.

**Practical example:** Save a form before navigating away.

**Simple code example:**

```javascript
try { await mutation.mutateAsync(form); navigate('/devices'); } catch (e) { showError(e); }
```

**Memory keywords:** Promise, mutation, error handling

### Q60. What is onMutate?

**Answer:** It runs before the mutation function and can prepare optimistic state or return rollback information. Keep the returned context relevant to the particular mutation execution.

**Practical example:** Save the prior device detail before an optimistic rename.

**Simple code example:**

```javascript
onMutate: async () => { await client.cancelQueries({ queryKey: key }); return { previous: client.getQueryData(key) }; }
```

**Memory keywords:** Before mutation, snapshot, context

### Q61. What is onSuccess in a mutation?

**Answer:** It runs after a successful mutation and is an appropriate place to reconcile returned data or invalidate affected queries. Returning an awaited promise from hook-level lifecycle callbacks can extend pending work.

**Practical example:** Update the cache using the server-confirmed record.

**Simple code example:**

```javascript
onSuccess: device => client.setQueryData(['device', device.id], device)
```

**Memory keywords:** Success, cache, reconciliation

### Q62. What is onError in a mutation?

**Answer:** It handles mutation failure and can use rollback information returned by onMutate. It should distinguish user-recoverable problems from unexpected failures.

**Practical example:** Restore the previous device record when a rename fails and rollback is safe.

**Simple code example:**

```javascript
onError: (error, variables, snapshot) => { if (snapshot?.previous !== undefined) client.setQueryData(key, snapshot.previous); }
```

**Memory keywords:** Failure, rollback, context

### Q63. What is onSettled in a mutation?

**Answer:** It runs when a mutation finishes successfully or unsuccessfully. It can trigger reconciliation when either outcome might leave cached views out of date.

**Practical example:** Refresh device lists once a save attempt ends.

**Simple code example:**

```javascript
onSettled: () => client.invalidateQueries({ queryKey: ['devices'] })
```

**Memory keywords:** Completion, invalidation, reconciliation

### Q64. What is optimistic UI?

**Answer:** Optimistic UI displays a proposed successful change before server confirmation. It improves perceived responsiveness but requires a clear recovery strategy.

**Practical example:** Display a pending device name immediately after submission.

**Simple code example:**

```javascript
const shownName = mutation.isPending ? mutation.variables.name : device.name;
```

**Memory keywords:** Optimism, pending, recovery

### Q65. How do cache-based optimistic updates differ from UI-based ones?

**Answer:** Cache-based updates affect consumers sharing the edited cache entry; UI-based optimism displays pending mutation variables in a particular view without changing shared query data. Choose based on scope and concurrency needs.

**Practical example:** Show a temporary row in one list or update every detail consumer.

**Simple code example:**

```javascript
client.setQueryData(key, old => old ? { ...old, name } : old);
```

**Memory keywords:** Shared cache, pending variables, scope

### Q66. How should overlapping optimistic mutations be handled?

**Answer:** A naive rollback can undo a newer successful edit. Track mutation identity, serialize where appropriate or reconcile against authoritative server data after failure.

**Practical example:** Handle two rename operations for the same device without restoring an obsolete name.

**Memory keywords:** Concurrency, rollback, authoritative state

### Q67. What is mutationKey?

**Answer:** mutationKey identifies a category of mutations for defaults, filtering and observation. It does not make repeated writes automatically deduplicate like shared reads.

**Practical example:** Observe all pending device rename operations.

**Simple code example:**

```javascript
useMutation({ mutationKey: ['devices', 'rename'], mutationFn: renameDevice });
```

**Memory keywords:** Mutation identity, filters, defaults

### Q68. What is useMutationState?

**Answer:** It selects information from matching mutation-cache records, including mutations initiated elsewhere. This can support cross-component optimistic presentation or status indicators.

**Practical example:** Display pending additions in a device list.

**Simple code example:**

```javascript
const pending = useMutationState({ filters: { mutationKey: ['devices', 'add'], status: 'pending' }, select: m => m.state.variables });
```

**Memory keywords:** Mutation cache, pending, selection

### Q69. How do useIsFetching and useIsMutating differ?

**Answer:** They expose counts of matching active fetches and pending mutations respectively. Filters allow a global indicator to focus on relevant operations.

**Practical example:** Show a background network activity badge for report requests.

**Simple code example:**

```javascript
const fetching = useIsFetching({ queryKey: ['reports'] });
```

**Memory keywords:** Activity count, filter, indicator

### Q70. How should paginated queries be keyed?

**Answer:** Include page or cursor parameters in the key so cached results correspond to the requested segment. Other filters that alter results must also be included.

**Practical example:** Cache device table pages independently.

**Simple code example:**

```javascript
useQuery({ queryKey: ['devices', { page, region }], queryFn: () => fetchPage(page, region) });
```

**Memory keywords:** Page, key, filter

### Q71. What is keepPreviousData in v5?

**Answer:** It is a helper used with placeholderData to retain the previous observer result while the new query is pending. It replaces the older boolean keepPreviousData option pattern.

**Practical example:** Avoid flashing an empty table during page navigation.

**Simple code example:**

```javascript
useQuery({ ...pageOptions, placeholderData: keepPreviousData });
```

**Memory keywords:** Previous data, placeholder, pagination

### Q72. What is useInfiniteQuery?

**Answer:** It manages multiple related pages within a single query cache entry, exposing page data and operations for fetching more. Page parameter logic must agree with the API's pagination contract.

**Practical example:** Implement an endless list of investigation results.

**Simple code example:**

```javascript
useInfiniteQuery({ queryKey: ['events'], queryFn: ({ pageParam }) => fetchEvents(pageParam), initialPageParam: 0, getNextPageParam: last => last.nextCursor ?? undefined });
```

**Memory keywords:** Pages, cursor, infinite query

### Q73. How do getNextPageParam and initialPageParam work?

**Answer:** initialPageParam specifies the first page input, while getNextPageParam determines the following input from available page information. Returning null or undefined indicates no additional next page.

**Practical example:** Use an opaque cursor returned by the server.

**Simple code example:**

```javascript
getNextPageParam: lastPage => lastPage.nextCursor ?? undefined
```

**Memory keywords:** Cursor, page parameter, termination

### Q74. What is maxPages in an infinite query?

**Answer:** It limits how many pages are retained in the infinite-query data structure. Configure appropriate next and previous page behavior when supporting bidirectional navigation.

**Practical example:** Bound memory for a continuously browsed event stream.

**Simple code example:**

```javascript
useInfiniteQuery({ ...infiniteOptions, maxPages: 5 });
```

**Memory keywords:** Memory, pages, retention

### Q75. How should concurrent infinite-query fetches be managed?

**Answer:** A single infinite-query entry shares its fetch lifecycle across pages. Guard load-more triggers and coordinate background refreshes to avoid competing requests or unexpected overwrites.

**Practical example:** Disable repeated load-more clicks during an active fetch.

**Simple code example:**

```javascript
if (hasNextPage && !isFetching) void fetchNextPage();
```

**Memory keywords:** Concurrency, page loading, guard

## Architect-level performance and server-state design (Q76–100)

### Q76. What is structural sharing in TanStack Query?

**Answer:** It can preserve references to unchanged portions of suitable JSON-compatible query results. This helps observers and memoized UI avoid unnecessary updates without requiring identical response object identities.

**Practical example:** Keep unchanged device rows stable after a refresh.

**Simple code example:**

```javascript
useQuery({ ...options, structuralSharing: true });
```

**Memory keywords:** Reference, unchanged data, optimization

### Q77. How do tracked query properties improve rendering?

**Answer:** The React integration can track which result properties a consumer accesses and limit relevant notifications accordingly. Broad object rest destructuring can defeat this optimization.

**Practical example:** Subscribe to data and error without reacting to unrelated flags.

**Simple code example:**

```javascript
const { data, error } = useQuery(options);
```

**Memory keywords:** Tracking, observer, notification

### Q78. How should expensive select transformations be optimized?

**Answer:** Keep the selection function stable when beneficial and ensure it only derives the required result. Move very heavy transformations closer to the server or a suitable worker when necessary.

**Practical example:** Derive chart values from an already aggregated response.

**Simple code example:**

```javascript
const selectRates = rows => rows.map(r => r.rate); // define outside the component
```

**Memory keywords:** Projection, stable function, profiling

### Q79. How do query observers relate to the cache?

**Answer:** A query represents shared cached state, while observers expose that state according to consumer-specific options. Multiple observers can share data while having different presentation needs.

**Practical example:** A table and summary card observe the same resource with different selections.

**Memory keywords:** Observer, cache, subscription

### Q80. How do you diagnose repeated or unexpected query requests?

**Answer:** Inspect query keys, client lifetime, freshness settings, observer mounts and focus/reconnect triggers. Use network traces and Devtools rather than guessing which setting caused the fetch.

**Practical example:** Find a report that refetches on every navigation.

**Memory keywords:** Devtools, key, freshness

### Q81. How should QueryClient lifetime be managed?

**Answer:** Keep a stable client for its intended browser application boundary. Recreating it during rendering discards cache continuity; server request lifetimes require separate isolation.

**Practical example:** Initialize a browser client once in an app shell.

**Simple code example:**

```javascript
const [client] = useState(() => new QueryClient());
```

**Memory keywords:** Lifetime, stable instance, isolation

### Q82. How should cache memory be controlled?

**Answer:** Choose retention according to navigation patterns, bound high-cardinality keys and infinite-page history, and prefer aggregated responses. Measure actual memory rather than treating gcTime as a global byte limit.

**Practical example:** Avoid retaining every arbitrary time-range query for hours.

**Memory keywords:** Retention, cardinality, memory budget

### Q83. How should query errors integrate with error boundaries?

**Answer:** Use throwOnError selectively for errors that should reach an appropriate React boundary. Expected validation and recoverable network problems often deserve local UI instead.

**Practical example:** Isolate an unexpected chart failure without hiding the entire dashboard.

**Simple code example:**

```javascript
useQuery({ ...options, throwOnError: error => error.status >= 500 });
```

**Memory keywords:** Boundary, error policy, recovery

### Q84. What is QueryErrorResetBoundary?

**Answer:** It coordinates retry/reset behavior for queries used with error boundaries. Pair it with a boundary's reset callback so retry attempts can proceed correctly.

**Practical example:** Offer a Retry action after a suspended report fails.

**Simple code example:**

```jsx
<QueryErrorResetBoundary>{({ reset }) => <ErrorBoundary onReset={reset}><Report /></ErrorBoundary>}</QueryErrorResetBoundary>
```

**Memory keywords:** Reset, boundary, retry

### Q85. What is useSuspenseQuery?

**Answer:** It provides a suspense-enabled query interface that can suspend rendering until required data is available. Use a surrounding Suspense boundary and account for its different options and error behavior.

**Practical example:** Show a report skeleton while required data loads.

**Simple code example:**

```jsx
<Suspense fallback={<Skeleton />}><SuspendedReport /></Suspense>
```

**Memory keywords:** Suspense, required data, fallback

### Q86. How does server-side rendering use dehydration and hydration?

**Answer:** A supporting server flow prefetches queries into a request-scoped client, serializes appropriate cache state, and restores it through a hydration boundary on the client. Only safe data should cross that boundary.

**Practical example:** Render an initial report with already loaded data.

**Simple code example:**

```jsx
<HydrationBoundary state={dehydratedState}><Report /></HydrationBoundary>
```

**Memory keywords:** SSR, dehydrate, hydrate

### Q87. Why should SSR use request-scoped query clients?

**Answer:** A shared server singleton could mix cached data from different users or requests. Creating a request-scoped client preserves isolation and predictable cache lifetime.

**Practical example:** Prefetch authenticated reports separately for each request.

**Simple code example:**

```javascript
const requestClient = new QueryClient(); // inside request scope
```

**Memory keywords:** SSR, tenant isolation, lifetime

### Q88. How does cache persistence differ from normal caching?

**Answer:** Persistence stores selected cache state outside memory for later restoration. It requires expiration, version compatibility, privacy decisions and coordination with startup fetching.

**Practical example:** Restore non-sensitive reference data after a page reload.

**Memory keywords:** Persistence, restore, expiration

### Q89. What are offline mutation considerations?

**Answer:** Offline writes may be paused and resumed depending on network mode and persistence configuration. Resuming persisted mutations requires suitable registered functions and the server must tolerate retry behavior.

**Practical example:** Queue a safe preference update while offline and reconcile when connectivity returns.

**Memory keywords:** Offline, resume, idempotency

### Q90. What is networkMode?

**Answer:** It influences whether queries or mutations run and retry when the network manager reports offline status. Choose the policy based on whether the operation truly requires connectivity.

**Practical example:** Allow a local asynchronous computation even when offline.

**Simple code example:**

```javascript
useQuery({ ...localOptions, networkMode: 'always' });
```

**Memory keywords:** Network mode, offline, execution

### Q91. How can streaming data integrate with TanStack Query?

**Answer:** Own the external subscription at a deliberate lifecycle boundary and update or invalidate relevant cache entries as events arrive. Bound history and handle sequence gaps rather than treating the cache as an unlimited stream buffer.

**Practical example:** Merge live device status into a cached detail record.

**Simple code example:**

```javascript
client.setQueryData(['device', id], old => old ? { ...old, status } : old);
```

**Memory keywords:** Stream, cache update, lifecycle

### Q92. How should WebSocket reconnection affect cached data?

**Answer:** After reconnecting, recover missing events or refetch authoritative snapshots. Define sequence handling and avoid opening duplicate subscriptions for every consumer.

**Practical example:** Refresh device details after a detected event gap.

**Simple code example:**

```javascript
void client.invalidateQueries({ queryKey: ['device'] });
```

**Memory keywords:** Reconnect, gap recovery, snapshot

### Q93. How should tenant identity be represented in query architecture?

**Answer:** Include tenant scope in keys whenever it affects results and coordinate cancellation and cache cleanup when switching contexts. Server authorization remains mandatory regardless of key design.

**Practical example:** Separate traffic caches for different workspaces.

**Simple code example:**

```javascript
const key = ['tenant', tenantId, 'traffic', range];
```

**Memory keywords:** Tenant, cache scope, authorization

### Q94. How should logout be handled?

**Answer:** Stop account-specific work, remove sensitive query and mutation data, and reset relevant UI and persistence boundaries. Prevent late results from a previous account from becoming visible.

**Practical example:** Clear private cache state during a session transition.

**Simple code example:**

```javascript
await client.cancelQueries(); client.clear(); // also stop account-specific subscriptions and writes
```

**Memory keywords:** Logout, isolation, cleanup

### Q95. How should TypeScript query functions be typed?

**Answer:** Give API adapters meaningful return types and validate external payloads before exposing trusted domain values. Let useQuery infer data from the function where practical.

**Practical example:** Return a validated array of device records.

**Simple code example:**

```typescript
async function fetchDevices(): Promise<Device[]> { return parseDevices(await fetchJson('/devices')); }
```

**Memory keywords:** Inference, runtime validation, contract

### Q96. How should query hooks be tested?

**Answer:** Use a fresh QueryClient per test, wrap consumers in a provider and control network responses. Disable retries when testing expected errors unless retry behavior is itself under test.

**Practical example:** Verify a failed fetch displays a local retry action.

**Simple code example:**

```javascript
const testClient = new QueryClient({ defaultOptions: { queries: { retry: false } } });
```

**Memory keywords:** Test isolation, provider, network mock

### Q97. How should mutation behavior be tested?

**Answer:** Assert observable success, failure, pending and reconciliation behavior with controlled service responses. Include overlapping operations when optimistic changes can interact.

**Practical example:** Verify that a failed optimistic rename restores or refreshes the authoritative device.

**Simple code example:**

```javascript
await user.click(screen.getByRole('button', { name: 'Save' }));
```

**Memory keywords:** Mutation test, rollback, behavior

### Q98. When should TanStack Query be combined with Redux?

**Answer:** Use TanStack Query for remote-state ownership and Redux for coordinated client-state transitions when needed. Avoid copying every query result into Redux because duplicated ownership complicates synchronization.

**Practical example:** Keep workspace filters in Redux and cached traffic data in QueryClient.

**Memory keywords:** Ownership, Redux, server state

### Q99. How should a large team organize TanStack Query code?

**Answer:** Group query option factories, typed API adapters, mutation policies and key namespaces by feature ownership. Centralize shared defaults but allow justified feature-specific behavior.

**Practical example:** Share a device query definition between routes, prefetching and widgets.

**Memory keywords:** Feature, key factory, governance

### Q100. How would you architect server-state management for an enterprise analytics dashboard?

**Answer:** I would design scoped query identities, validated API contracts, sensible freshness and retention policies, cancellation, bounded pagination and targeted invalidation. I would measure backend load and UI latency while ensuring tenant isolation and independent failure recovery.

**Practical example:** Use aggregated traffic queries, separate detail caches and controlled live updates rather than downloading all raw records.

**Memory keywords:** Architecture, scalability, reliability


## Further reading

- [TanStack Query v5 documentation](https://tanstack.com/query/v5/docs/framework/react/overview)
- [Important defaults](https://tanstack.com/query/v5/docs/framework/react/guides/important-defaults)
- [Query keys](https://tanstack.com/query/v5/docs/framework/react/guides/query-keys)
- [Optimistic updates](https://tanstack.com/query/v5/docs/framework/react/guides/optimistic-updates)
- [Migrating to v5](https://tanstack.com/query/v5/docs/framework/react/guides/migrating-to-v5)
