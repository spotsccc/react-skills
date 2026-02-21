---
title: Use Optimistic Updates for Perceived Speed
impact: MEDIUM
impactDescription: eliminates perceived latency for mutations
tags: client, swr, react-query, optimistic-update, mutation, ux
---

## Use Optimistic Updates for Perceived Speed

Update the UI immediately when the user performs a mutation, then reconcile with the server response. This eliminates perceived latency for common actions like toggling, liking, or editing.

**Incorrect (waits for server response before updating UI):**

```tsx
function LikeButton({ postId }: { postId: string }) {
  const { data: post, mutate } = useSWR(`/api/posts/${postId}`)

  async function handleLike() {
    await fetch(`/api/posts/${postId}/like`, { method: 'POST' })
    mutate() // refetch after server confirms
  }

  return <button onClick={handleLike}>{post.likes} Likes</button>
}
```

**Correct (updates UI immediately, rolls back on error):**

```tsx
function LikeButton({ postId }: { postId: string }) {
  const { data: post, mutate } = useSWR(`/api/posts/${postId}`)

  async function handleLike() {
    mutate(
      async (current) => {
        await fetch(`/api/posts/${postId}/like`, { method: 'POST' })
        return { ...current, likes: current.likes + 1 }
      },
      {
        optimisticData: { ...post, likes: post.likes + 1 },
        rollbackOnError: true,
        revalidate: false,
      }
    )
  }

  return <button onClick={handleLike}>{post.likes} Likes</button>
}
```

Optimistic updates make the app feel instant. The UI updates immediately while the request is in flight. If the server request fails, SWR automatically rolls back to the previous state.
