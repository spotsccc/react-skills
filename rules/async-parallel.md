---
title: Promise.all() for Independent Operations
impact: CRITICAL
impactDescription: 2-10× improvement
tags: async, parallelization, promises, waterfalls
---

## Promise.all() for Independent Operations

**Impact: CRITICAL (2-10× improvement)**

When async operations have no interdependencies, execute them concurrently using `Promise.all()`. Sequential awaits force each operation to wait for the previous one to finish, adding the full network latency of every call. With 3 operations of 200ms each, sequential takes ~600ms while parallel takes ~200ms.

**Incorrect (sequential execution, 3 round trips):**

```typescript
const user = await fetchUser()
const posts = await fetchPosts()
const comments = await fetchComments()
// Total time: ~600ms (200ms + 200ms + 200ms)
```

**Correct (parallel execution, 1 round trip):**

```typescript
const [user, posts, comments] = await Promise.all([
  fetchUser(),
  fetchPosts(),
  fetchComments()
])
// Total time: ~200ms (all start simultaneously)
```

**Use `Promise.allSettled()` when failures should not cancel other operations:**

```typescript
const results = await Promise.allSettled([
  fetchUser(),
  fetchPosts(),
  fetchComments()
])
// Each result has { status: 'fulfilled', value } or { status: 'rejected', reason }
```

**Key difference:** `Promise.all()` rejects immediately if any promise fails (fail-fast). Use `Promise.allSettled()` when you want all operations to complete regardless of individual failures.
