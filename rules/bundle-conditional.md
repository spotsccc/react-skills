---
title: Conditional Module Loading
impact: HIGH
impactDescription: loads large data only when needed
tags: bundle, conditional-loading, lazy-loading
---

## Conditional Module Loading

Load large data or modules only when a feature is activated. This keeps them out of the initial bundle entirely, reducing Time to Interactive.

**Incorrect (always loaded in the bundle, even if feature is off):**

```tsx
import { frames } from './animation-frames.js'
// animation-frames.js is 500KB and included in initial bundle

function AnimationPlayer({ enabled }: { enabled: boolean }) {
  if (!enabled) return null
  return <Canvas frames={frames} />
}
```

**Correct (loaded only when feature is activated):**

```tsx
function AnimationPlayer({ enabled, setEnabled }: { enabled: boolean; setEnabled: React.Dispatch<React.SetStateAction<boolean>> }) {
  const [frames, setFrames] = useState<Frame[] | null>(null)

  useEffect(() => {
    if (enabled && !frames) {
      import('./animation-frames.js')
        .then(mod => setFrames(mod.frames))
        .catch(() => setEnabled(false))
    }
  }, [enabled, frames, setEnabled])

  if (!frames) return <Skeleton />
  return <Canvas frames={frames} />
}
```

Use dynamic `import()` for any module that is large (> 50KB) and not needed immediately: feature flags, admin panels, chart libraries, animation data, or locale files.
