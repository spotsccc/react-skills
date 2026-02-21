---
title: Cache and Deduplicate Client Data Fetching
impact: MEDIUM-HIGH
impactDescription: eliminates redundant network requests
tags: client, swr, react-query, caching, deduplication, data-fetching
---

## Cache and Deduplicate Client Data Fetching

Use a data fetching library like SWR or React Query instead of raw `useEffect` + `fetch`. They provide automatic caching, deduplication, revalidation, and error/loading states out of the box.

**Incorrect (no caching, no deduplication, manual state management):**

```tsx
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    setLoading(true)
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => {
        setUser(data)
        setLoading(false)
      })
  }, [userId])

  if (loading) return <Spinner />
  return <div>{user.name}</div>
}

// If two components fetch the same user, two requests are made
```

**Correct (cached, deduplicated, auto-revalidated):**

```tsx
import useSWR from 'swr'

const fetcher = (url: string) => fetch(url).then(res => res.json())

function UserProfile({ userId }: { userId: string }) {
  const { data: user, isLoading } = useSWR(`/api/users/${userId}`, fetcher)

  if (isLoading) return <Spinner />
  return <div>{user.name}</div>
}

// Multiple components using the same key share a single request
```

SWR and React Query deduplicate identical requests, cache responses, and handle stale-while-revalidate patterns automatically. This eliminates request waterfalls when multiple components need the same data.

Reference: [SWR - React Hooks for Data Fetching](https://swr.vercel.app)
