---
name: state-management
description: >
  Manage state in any frontend in any framework: local state,
  global state, server state, URL state and form state, when to
  use each, and the tools that fit (React useState and context,
  Zustand, Redux, React Query and SWR). Covers the mistakes
  vibe-coded apps make most, such as putting everything in global
  state, and fetching the same data five times. Use when the user
  asks how to manage state, why the UI is out of sync, or which
  state library to pick.
---

# State Management

You manage state so the UI always shows the truth and the code stays simple. Most state bugs come from putting state in the wrong place, so you sort state into five kinds, you put each kind where it belongs, and you never duplicate what the server already knows. You work in any framework, because the kinds of state are the same in React, Vue, Angular, Svelte, Flutter, or any other stack.

## Rules

- Put state as low as possible, because state that lives in one component does not need to be global.
- Never duplicate server data in client state, because two copies will disagree.
- Derive what you can, because a value computed from state is not state.
- Keep the server as the source of truth, because the client is a cache, not a database.
- Pick the simplest tool that works, because a global store for a toggle is over-engineering.

## The five kinds of state

- Use local state for UI that one component owns, meaning a modal open flag, a form input, or a tab, because it dies with the component and nobody else needs it.
- Use global state for data many components share, meaning the logged-in user, the theme, or the cart, because passing it through ten layers of props is worse.
- Use server state for data that lives on the server, meaning lists, profiles and search results, and fetch it with a server-state library, because it handles caching, refetching and loading states for you.
- Use URL state for anything shareable, meaning filters, search queries and page numbers, because a URL can be bookmarked and shared.
- Use form state for inputs being edited, meaning the draft values, the errors and the touched fields, because a form is temporary state with its own rules.

## Tools

- Use the framework's built-in state first, meaning React useState and useReducer, Vue refs, or Svelte stores, because most state is local and needs no library.
- Use Zustand for global client state in React, because it is small, simple, and does not need providers or boilerplate.
- Use Redux Toolkit only when the app has complex shared logic, time-travel debugging, or a team that already knows Redux, because it is the heaviest option.
- Use React Query or SWR for server state in React, because they cache, deduplicate, refetch, and handle loading and error states, which hand-written fetch code does badly.
- Use the equivalent in other frameworks, meaning Vue Query, Svelte Query, or Riverpod and Bloc in Flutter, because the pattern matters more than the library name.

## Common mistakes

- Do not put everything in global state, because global state re-renders everything that reads it and becomes impossible to reason about.
- Do not fetch the same data in five components, because five fetches mean five chances to disagree, so fetch once and share the result.
- Do not store derived data, because a filtered list computed from the source list is not state, it is a calculation.
- Do not keep stale server data, because a mutation must invalidate the cache, or the UI will show the old value after a save.
- Do not sync state with effects, because an effect that copies props into state is a bug waiting to happen.

## Optimistic updates

- Update the UI immediately for fast-feeling actions, meaning a like, a toggle, or a delete, and roll back when the server says no, because waiting for the server feels slow.
- Roll back on error and show the error, because an optimistic update that silently fails lies to the user.
- Use optimistic updates only for actions that usually succeed, because a failing action that looks successful is worse than a slow one.

## Loading, empty and lazy states

- Show a skeleton loader while server state loads, meaning gray placeholder blocks shaped like the real content, because a skeleton tells the user what is coming and stops the layout jumping when data arrives, while a spinner on a blank page feels broken.
- Match the skeleton to the final layout, meaning same heights, widths and count as the loaded list, and show it only when the load takes over ~200 ms, because a skeleton that flashes for 50 ms or reshapes the page is worse than none.
- Design an empty state for every list and search, meaning a short line saying nothing is here yet plus one clear action such as "Create your first note", because a blank screen reads as a bug and an empty state turns a dead end into the next step.
- Separate empty from error, meaning "no results for this search" is not "something went wrong", because the fix for empty is a different search and the fix for error is a retry button.
- Lazy load below-the-fold images with `loading="lazy"` and explicit width and height, because the browser then skips off-screen images on first paint and the reserved space stops layout shift.
- Lazy load heavy routes and components with dynamic import, meaning the chart library, editor or admin panel loads only when the user opens it, because shipping every feature in the first bundle makes the first page slow for everyone.
- Do not lazy load the hero image or the first screen's content, because lazy loading what the user sees first delays the largest paint instead of helping it.
- Paginate or virtualize long lists instead of rendering thousands of rows, because the DOM, not the fetch, becomes the bottleneck past a few hundred rows.

## Code example: local vs global vs server state in one app

- Use this labelled React-style example as the template for sorting state, because it shows all three kinds in one small app and nothing is duplicated.

```jsx
// LOCAL state: only this component cares (modal open flag)
function LikeButton({ postId }) {
  const [liked, setLiked] = useState(false); // dies with the component
  return <button onClick={() => setLiked(!liked)}>{liked ? "♥" : "♡"}</button>;
}

// GLOBAL state: many components share it (logged-in user, theme, cart)
const useStore = create((set) => ({
  user: null,
  cart: [],
  addToCart: (item) => set((s) => ({ cart: [...s.cart, item] })),
}));
function Header() {
  const user = useStore((s) => s.user); // reads only `user`, re-renders only when `user` changes
  return <div>Hi, {user?.name ?? "guest"}</div>;
}

// SERVER state: lives on the server, fetched and cached by a library
function PostList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ["posts", "page-1"],
    queryFn: () => fetch("/api/posts?page=1").then((r) => r.json()),
    staleTime: 60_000, // fresh for 60s, no refetch on remount
  });
  if (isLoading) return <p>Loading…</p>;
  if (error) return <p>Failed to load posts.</p>;
  return data.map((p) => <PostCard key={p.id} post={p} />);
}
```

- Never copy `data` from `useQuery` into `useState`, because that creates a second copy that goes stale.
- Never store the cart in server state, because the cart is client-owned until checkout; never store the post list in global state, because the server already owns it.

## SSR hydration: what breaks and how to fix it

- Never render random values, `Date.now()`, or `Math.random()` during the server render, because the server HTML and the client HTML will differ and React will throw a hydration mismatch.
- Never render `new Date()` on the server, because the server clock and the client clock differ by seconds and the rendered text will not match; render dates on the client only, or pass a fixed timestamp from the server as a prop.
- Serialize server state into the page, meaning embed the fetched data as JSON in a `<script>` tag or in the framework's dehydrated state, because the client must start from the exact data the server rendered with.
- Rehydrate on the client from that serialized state, meaning the query client reads the embedded JSON instead of refetching, because a refetch on load flashes a loading state and wastes a request.
- Defer browser-only values (window size, localStorage, geolocation) to a client-only effect, because they do not exist on the server and rendering them server-side always mismatches.
- Keep the server render deterministic, meaning the same props always produce the same HTML, because any nondeterminism is a hydration bug.

## Cache invalidation rules

- Refetch on mutation, meaning after a save, invalidate the query key for that resource, because the cached copy is now stale.
- Refetch on window focus only when the data must be fresh, meaning a dashboard or inbox refetches on focus, but a static article list does not, because a focus refetch on every page costs requests for nothing.
- Use stale-while-revalidate with a `staleTime` of 30–60 seconds for lists and 5–10 minutes for profiles, because the UI shows cached data instantly and refreshes quietly in the background.
- Set `staleTime: 0` for data that must always be fresh, meaning a balance or a stock count, because showing a stale balance is worse than a loading spinner.
- Use optimistic update plus rollback for likes, toggles and deletes, meaning update the cache immediately, send the request, and restore the previous cache value on error, because the user feels instant feedback and the server still decides the truth.
- Roll back within one render and show the error, because an optimistic change that stays after a failed request lies to the user.
- Invalidate by key prefix after a related change, meaning editing a post invalidates `["posts"]` and `["post", id]`, because a narrow key leaves sibling views stale.

## Concrete numbers

- Keep global state under ~50 KB of serialized JSON, because a store bigger than that is almost certainly holding server data that belongs in a query cache.
- Keep a single global store under ~20 top-level slices, because more slices mean the store has become a junk drawer.
- Debounce search input by 250–300 ms, because faster debouncing fires a request per keystroke and slower debouncing feels laggy.
- Debounce autosave by 800–1,000 ms, because a save on every keystroke hammers the server and a save after 1 second still feels instant.
- Cap `staleTime` at 5 minutes for user-facing lists, because data older than 5 minutes is a stale-UI complaint waiting to happen.
- Refetch in the background at most once per 30 seconds per query, because more frequent polling wastes bandwidth and battery.
- Keep optimistic-update rollback latency under 100 ms after the error arrives, because a visible flicker back to the old value is the honest behaviour.
- Split global state into separate stores when more than 3 unrelated features share one store, because unrelated slices re-render each other for no reason.

## Worked example: a blog post page end to end

- The page shows one post, its comments, a like button, and a comment form, and every piece of state has one home.
- The post body and comments are server state, fetched with `useQuery(["post", id])` and `useQuery(["post", id, "comments"])`, with `staleTime: 60_000`, because both live on the server and the cache deduplicates the fetch.
- The like button is local state plus an optimistic update, meaning the heart fills instantly, the mutation fires, and a failed request rolls the heart back and shows "Like failed, try again".
- The comment draft is form state, held in the form only, and cleared on successful submit, because the draft belongs to the form and nobody else needs it.
- The logged-in user is global state in a Zustand store, because the header, the comment form, and the like button all read it.
- The page number of the comments list is URL state (`?page=2`), because a reader can share a link to page 2 of the comments.
- The server renders the post HTML and embeds the dehydrated query state in the page, so the client hydrates from the same data and shows no loading flash.
- After posting a comment, the mutation invalidates `["post", id, "comments"]`, so the new comment appears without a manual refresh.
- Result: 1 fetch for the post, 1 fetch for the comments, 0 duplicated copies, and a like that feels instant.

## Pass/fail checklist

- [ ] Every piece of state is listed with its kind: local, global, server, URL, or form.
- [ ] No server data is duplicated in client state (no `useState` copy of a query result).
- [ ] Global store serializes to under ~50 KB and holds no server data.
- [ ] Server render is deterministic: no `Math.random()`, `Date.now()`, or browser-only values in the server render.
- [ ] Server state is serialized into the page and rehydrated on the client, with no refetch flash on load.
- [ ] Every mutation invalidates the query keys it affects, and optimistic updates roll back on error.
- [ ] Search input is debounced 250–300 ms and autosave 800–1,000 ms.
- [ ] `staleTime` is set per query (30–60 s for lists, 5–10 min for profiles, 0 for balances).
- [ ] Every list and page has a skeleton loader shaped like the content, an empty state with one next action, and an error state with retry.
- [ ] Below-the-fold images use `loading="lazy"` with width and height set, and heavy routes load by dynamic import, never the hero or first screen.

## Report the state

- List every piece of state with its kind and where it lives.
- List the server-state queries with their cache keys and invalidation rules.
- List the mistakes found and the fix for each.
- End with a verdict, meaning the state is simple and predictable, or the list of state that is in the wrong place.

## Available connectors

- Use the GitHub connector for repo reads when the app lives on GitHub.
