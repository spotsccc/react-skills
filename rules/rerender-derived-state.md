---
title: Subscribe to Derived State
impact: MEDIUM
impactDescription: reduces re-render frequency
tags: rerender, derived-state, media-query, optimization
---

## Subscribe to Derived State

Subscribe to derived boolean state instead of continuous values to reduce re-render frequency. When a component only needs a boolean decision from a continuous value, subscribing to the raw value causes unnecessary re-renders on every change.

**Incorrect (re-renders on every pixel change):**

```tsx
function Sidebar() {
  const width = useWindowWidth()  // fires on every resize pixel: 769, 768, 767, 766...
  const isMobile = width < 768
  return <nav className={isMobile ? 'mobile' : 'desktop'} />
}
// Resizing from 900px to 700px = ~200 re-renders
```

**Correct (re-renders only when boolean changes):**

```tsx
function Sidebar() {
  const isMobile = useMediaQuery('(max-width: 767px)')
  return <nav className={isMobile ? 'mobile' : 'desktop'} />
}
// Resizing from 900px to 700px = 1 re-render (when crossing 768px threshold)
```

This pattern applies broadly: subscribe to `isOnline` instead of `connectionSpeed`, `isOverBudget` instead of `totalAmount`, `hasItems` instead of `items.length`. Push the derivation into the subscription hook so the component only re-renders when the derived value actually changes.
