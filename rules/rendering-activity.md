---
title: Use Activity Component for Show/Hide
impact: MEDIUM
impactDescription: preserves state/DOM
tags: rendering, activity, visibility, state-preservation, experimental
---

## Use Activity Component for Show/Hide

> **Experimental API:** `<Activity>` is an experimental React API and is not available in stable React releases. Only use this in projects that opt into React's experimental channel. The API may change or be removed before reaching stable. For stable React, use CSS `display: none` with state preservation as a fallback.

Use React's `<Activity>` to preserve state/DOM for expensive components that frequently toggle visibility.

**Usage (requires React experimental channel):**

```tsx
import { Activity } from 'react'

function Dropdown({ isOpen }: Props) {
  return (
    <Activity mode={isOpen ? 'visible' : 'hidden'}>
      <ExpensiveMenu />
    </Activity>
  )
}
```

**Stable alternative (CSS-based):**

```tsx
function Dropdown({ isOpen }: Props) {
  return (
    <div style={{ display: isOpen ? 'block' : 'none' }}>
      <ExpensiveMenu />
    </div>
  )
}
```

The CSS approach preserves DOM and state but does not unmount effects. `<Activity>` additionally manages effect cleanup and re-activation when visibility changes.

Avoids expensive re-renders and state loss.

Reference: [React Activity (experimental)](https://react.dev/reference/react/Activity)
