---
title: Prefetch Data on User Intent
impact: MEDIUM-HIGH
impactDescription: eliminates loading states on navigation
tags: client, swr, react-query, prefetch, hover, data-fetching
---

## Prefetch Data on User Intent

Prefetch data when the user signals intent (hover, focus) to eliminate loading states on the next page or view. This is the client-side equivalent of `bundle-preload`.

**Incorrect (fetches only after navigation):**

```tsx
function PostList({ posts }: { posts: Post[] }) {
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>
          <Link href={`/posts/${post.id}`}>{post.title}</Link>
        </li>
      ))}
    </ul>
  )
}

// User clicks -> navigates -> sees loading spinner -> data arrives
```

**Correct (prefetches on hover, data ready on navigation):**

```tsx
import { preload } from 'swr'

const fetcher = (url: string) => fetch(url).then(r => r.json())

function PostList({ posts }: { posts: Post[] }) {
  return (
    <ul>
      {posts.map(post => (
        <li key={post.id}>
          <Link
            href={`/posts/${post.id}`}
            onMouseEnter={() => preload(`/api/posts/${post.id}`, fetcher)}
            onFocus={() => preload(`/api/posts/${post.id}`, fetcher)}
          >
            {post.title}
          </Link>
        </li>
      ))}
    </ul>
  )
}

// User hovers -> data starts loading -> clicks -> data already cached -> instant render
```

Users typically hover 100-300ms before clicking. Use that time to start fetching data. The target page's `useSWR` call will find the data already in cache.

Reference: [SWR Prefetching](https://swr.vercel.app/docs/prefetching)
