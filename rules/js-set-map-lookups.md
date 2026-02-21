---
title: Use Set/Map for O(1) Lookups
impact: LOW-MEDIUM
impactDescription: O(n) to O(1)
tags: javascript, set, map, data-structures, performance
---

## Use Set/Map for O(1) Lookups

Convert arrays to `Set` or `Map` when performing repeated membership checks or key-based lookups. `Array.includes()` and `Array.find()` scan the entire array (O(n)), while `Set.has()` and `Map.get()` are O(1).

**Incorrect (O(n) per check, O(n×m) total):**

```typescript
const allowedIds = ['a', 'b', 'c', ...]
items.filter(item => allowedIds.includes(item.id))
// For 1000 items × 500 allowed IDs = 500,000 comparisons
```

**Correct (O(1) per check, O(n+m) total):**

```typescript
const allowedIds = new Set(['a', 'b', 'c', ...])
items.filter(item => allowedIds.has(item.id))
// For 1000 items × O(1) lookup = 1,000 comparisons
```

This matters when the lookup collection is large (100+ items) or when the check runs in a hot loop. For small collections (< 10 items), the overhead of creating a Set may negate the benefit.
