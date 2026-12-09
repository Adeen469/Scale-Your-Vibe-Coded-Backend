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

## Report the state

- List every piece of state with its kind and where it lives.
- List the server-state queries with their cache keys and invalidation rules.
- List the mistakes found and the fix for each.
- End with a verdict, meaning the state is simple and predictable, or the list of state that is in the wrong place.

## Available connectors

- Use the GitHub connector for repo reads when the app lives on GitHub.
