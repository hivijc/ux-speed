---
name: ux-speed
description: "Audit a codebase for perceived-performance opportunities — speculative loading, optimistic UI, skeleton screens, cache-first architecture, and anticipatory design patterns that make apps feel instant."
trigger: /ux-speed
---

# /ux-speed — Perceived Performance Audit

Make your app *feel* instant. Audit for every trick that eliminates perceived latency.

## The Principle

> Users don't care about actual speed — they care about *felt* speed. A 3-second load with a skeleton screen feels faster than a 1-second load behind a spinner. The cheapest latency to eliminate is latency you never create.

**Three rules of perceived performance:**
1. **< 100ms** = feels instant (threshold of perception)
2. **< 1s** = feels responsive (user stays in flow)
3. **> 3s** = user considers leaving

## Usage

```
/ux-speed                     # Full audit of current project
/ux-speed <path>              # Audit a specific directory or file
/ux-speed --apply             # Audit AND generate implementation code
/ux-speed --category <name>   # Audit only one category (see below)
```

## Audit Categories

The audit covers **10 categories**. Each is a class of perceived-performance technique.

---

### 1. Speculative Prefetching (the Fakeload)

> When you typed your username into Gmail, they started loading your account before you entered your password. Instagram started uploading your photo while you wrote the caption. The progress bar was fake — it was already done.

**What to look for:**
- Form submissions — file uploads, data entry, multi-step wizards
- Navigation transitions — page loads, route changes, tab switches
- Authentication flows — login, signup, OAuth callbacks
- Data fetching — lists that will be filtered, detail views from list items
- Media — images, videos, documents that will be viewed

**Search patterns:**
```bash
# Form handlers, submit events, navigation
grep -rn "onSubmit\|handleSubmit\|form.*action\|router.push\|navigate(" src/
# Fetch/load patterns
grep -rn "fetch(\|axios\|useSWR\|useQuery\|getServerSideProps\|loader(" src/
# File upload handlers
grep -rn "upload\|FormData\|multipart\|presigned" src/
```

**Candidate scoring:**
| Question | If Yes → |
|----------|----------|
| Is there idle time (typing, reading, deciding)? | Start the next step's work during idle time |
| Is the next action >80% likely? | Prefetch/precompute for that action |
| Is there an upload or heavy computation? | Start on first signal of intent, not on explicit trigger |
| Is there a multi-step wizard? | Preload step N+1 while user is on step N |
| Does a list item lead to a detail view? | Prefetch on hover/focus, not on click |
| Is there a route the user will almost certainly visit? | Preload its data/code on the previous page |

Rate: `confidence × savings > cost` — only recommend when this holds.

---

### 2. Optimistic UI

> Show the result of an action immediately before the server confirms. Toggle a like, post a comment, delete a row — reflect it in the UI instantly, roll back only on failure.

**What to look for:**
- Any mutation that shows a loading spinner before updating UI
- Toggle actions (like, follow, bookmark, favorite)
- CRUD operations where success rate is >99%
- Settings changes, form saves, status updates

**Search patterns:**
```bash
# Mutations that await before updating UI
grep -rn "await.*mutate\|await.*fetch.*POST\|await.*fetch.*PUT\|await.*fetch.*DELETE" src/
# Loading states tied to mutations
grep -rn "isLoading.*submit\|isSaving\|isUpdating\|isDeleting" src/
```

**Pattern:**
```
USER CLICKS "SAVE" → UI updates instantly (optimistic)
BACKGROUND         → actual API call happens
ON SUCCESS         → nothing changes (already shown)
ON FAILURE         → roll back + show error toast
```

**Anti-pattern:** Any mutation that blocks the UI with a spinner when success rate is >99%.

---

### 3. Skeleton Screens

> Replace spinners with grey placeholder shapes matching the real layout. Users perceive load times as ~40% shorter vs blank screens with spinners.

**What to look for:**
- Any loading spinner, especially full-page ones
- Conditional renders that show nothing while loading (`if (loading) return <Spinner />`)
- Pages/components that flash blank before content appears

**Search patterns:**
```bash
# Spinners and loading indicators
grep -rn "Spinner\|Loading\|CircularProgress\|isLoading.*return\|loading ? " src/
# Conditional blank renders
grep -rn "if.*loading.*return\|loading &&\|!data &&" src/
```

**Replace with:**
- Skeleton components that match the shape of real content
- Shimmer/pulse animations on skeleton shapes
- Content-specific skeletons (not generic grey boxes)

**Anti-pattern:** Generic spinners on predictable content. Loading text that says "Loading..." with no visual shape hint.

---

### 4. Progressive Image Loading (Blur-Up)

> Show a tiny blurred placeholder (< 1KB LQIP), then swap in the full image. User sees content shape instantly without blocking on full download.

**What to look for:**
- `<img>` tags without placeholder/blur/LQIP
- Image-heavy pages (galleries, feeds, product listings)
- Large hero images that block LCP
- User-uploaded content displayed without optimization

**Search patterns:**
```bash
# Plain image tags without blur/placeholder
grep -rn "<img\|<Image\|background-image" src/
# Missing lazy loading
grep -rn "img.*src=" src/ | grep -v "lazy\|loading="
```

**Techniques:**
- **LQIP** — Low Quality Image Placeholder (tiny base64 inline)
- **BlurHash** — encode image as compact blur string, decode client-side
- **Progressive JPEG** — renders low-res first, sharpens progressively
- **`<Image>` components** — Next.js Image, Cloudinary, imgix with auto blur

---

### 5. Stale-While-Revalidate (Cache-First)

> Show cached data immediately, then silently refresh in the background. User sees content instantly; fresh data appears seamlessly.

**What to look for:**
- Data fetches that block rendering until complete
- Pages that go blank on refresh/revisit
- API calls without caching strategy
- Lists/dashboards that re-fetch every visit

**Search patterns:**
```bash
# Fetches without cache config
grep -rn "fetch(\|axios\.get\|useQuery\|useSWR" src/ | grep -v "cache\|stale\|revalidate"
# Missing cache headers
grep -rn "Cache-Control\|max-age\|s-maxage" src/
```

**Pattern:**
```
PAGE LOAD    → show cached version instantly (even if stale)
BACKGROUND   → revalidate with fresh API call
ON RESPONSE  → seamlessly merge fresh data (no flash/flicker)
NEXT VISIT   → cached version is now fresh
```

**Framework support:**
- React Query / TanStack Query: `staleTime`, `gcTime`
- SWR: `revalidateOnFocus`, `revalidateOnReconnect`
- Next.js: ISR, `revalidate` in fetch options
- Service Workers: Cache-first with background sync

---

### 6. Anticipatory Design

> Use context signals to predict what the user needs before they ask. Surface the right action at the right time.

**What to look for:**
- Static navigation that doesn't adapt to usage patterns
- Search that doesn't pre-populate likely queries
- Settings/preferences not used to customize the experience
- Time-of-day or location signals ignored

**Signals to leverage:**
| Signal | Prediction |
|--------|-----------|
| Time of day | Morning = dashboard/inbox, evening = settings/profile |
| Previous session | Pre-load last-viewed content |
| User role/type | Pre-fetch role-specific data |
| Frequency patterns | Pre-cache most-visited routes |
| Scroll position | Pre-fetch next page of infinite scroll |
| Typing in search | Pre-fetch top result |

---

### 7. Instant Navigation / Page Prerendering

> Prerender the next likely page entirely in a hidden context. When clicked, swap instantly with 0ms perceived load.

**What to look for:**
- Page transitions that show loading states
- Multi-page apps without prefetch on links
- High-traffic navigation paths (dashboard → detail, list → item)

**Search patterns:**
```bash
# Links without prefetch
grep -rn "<Link\|<a href\|router.push\|navigate(" src/ | grep -v "prefetch"
# Route definitions (identify high-traffic paths)
grep -rn "Route.*path=\|createRoute\|defineRoute" src/
```

**Techniques:**
- **Speculation Rules API** (web): `<script type="speculationrules">` for browser-native prefetch/prerender
- **Link prefetch on hover**: Start loading ~200ms before click lands
- **Route-based code splitting** with eager preload for likely next routes

---

### 8. Passive-to-Active Waiting

> If you *must* make users wait, convert passive waiting (staring at spinner) to active waiting (doing something useful or entertaining).

**What to look for:**
- Any wait > 2 seconds with just a spinner
- File processing, AI generation, report building
- Onboarding flows with setup/provisioning time

**Techniques:**
- **Progress steps** — show what's happening ("Analyzing... Optimizing... Finalizing...")
- **Useful content** — tips, tutorials, recent activity during waits
- **Animated progress** — non-linear easing (fast start, slow middle, fast finish) feels shorter
- **Estimated time** — "Usually takes about 10 seconds" reduces anxiety
- **Background with notification** — let user leave, notify when done

**Anti-pattern:** Linear progress bars. Spinners with no context. "Please wait..." with no indication of progress.

---

### 9. Lazy Loading with Priority Lanes

> Load above-the-fold content first, defer everything below. Assign priority lanes — critical content loads first, nice-to-have during idle time.

**What to look for:**
- Pages that load everything upfront (bundle bloat)
- Heavy components below the fold loaded eagerly
- Third-party scripts blocking the main thread
- Images/media loaded before they're in viewport

**Search patterns:**
```bash
# Large imports loaded eagerly
grep -rn "^import.*from\|require(" src/ | head -50
# Missing lazy/dynamic imports
grep -rn "React.lazy\|dynamic(\|import(" src/
# Third-party scripts
grep -rn "<script.*src=\|loadScript" src/
```

**Priority order:**
1. **Critical** — above-fold content, interactive elements → load immediately
2. **Important** — below-fold content → load on scroll/intersection
3. **Enhancement** — analytics, chat widgets, social → load on `requestIdleCallback`
4. **Deferred** — rarely used features → load on demand only

---

### 10. Offline-First / Cache-First Architecture

> Design the app to work from cache by default. Network is an enhancement, not a requirement.

**What to look for:**
- App that shows blank/error screens when offline
- No service worker or offline fallback
- Data not persisted locally between sessions
- Critical flows that fail without connectivity

**Search patterns:**
```bash
# Service worker registration
grep -rn "serviceWorker\|navigator.serviceWorker\|workbox" src/
# Local storage / IndexedDB usage
grep -rn "localStorage\|IndexedDB\|idb\|localforage\|AsyncStorage" src/
# Offline detection
grep -rn "navigator.onLine\|offline\|NetInfo" src/
```

**Tiers of offline support:**
1. **Read-only offline** — cached content viewable without network
2. **Optimistic offline** — mutations queued, synced when online
3. **Full offline** — complete functionality, conflict resolution on sync

---

## Anti-Patterns to Flag

Always flag these — things that make the app feel *slower* than it needs to:

- Loading spinners on predictable routes (should be prefetched)
- Upload starts only on form submit (should start on file select)
- Full page reload on navigation (should be client-side transition)
- Waterfall requests (sequential fetches that could be parallel)
- No skeleton/placeholder UI (blank screens while loading)
- Blocking the main thread (heavy computation not in workers)
- Re-fetching data already in cache on every navigation
- Unused JavaScript loaded upfront (code-split it)
- Synchronous third-party scripts in `<head>`
- No image optimization (no lazy loading, no responsive sizes, no WebP/AVIF)

---

## Framework-Specific Features

| Framework | Built-in Perceived Perf Support |
|-----------|-------------------------------|
| **Next.js** | `<Link prefetch>`, `router.prefetch()`, `<Image>` blur, Server Components streaming, ISR |
| **React** | `React.lazy` + `Suspense`, `startTransition`, `useDeferredValue`, `useOptimistic` |
| **React Query / SWR** | `prefetchQuery`, `staleTime`, stale-while-revalidate, optimistic mutations |
| **Remix** | `prefetch="intent"` on `<Link>`, loader prefetching, optimistic UI utils |
| **Vue/Nuxt** | `<NuxtLink prefetch>`, `useFetch` with `lazy`, `<Suspense>` |
| **Svelte/SvelteKit** | `data-sveltekit-preload-data="hover"`, streaming |
| **Flutter** | `precacheImage`, `FutureBuilder` with cache, optimistic state |
| **React Native** | `Image.prefetch()`, `InteractionManager`, optimistic updates |
| **Supabase** | Realtime subscriptions (data arrives before request) |

---

## Report Format

Output a markdown report:

```markdown
# UX Speed Audit — {Project Name}

## Summary
- Flows analyzed: {n}
- Opportunities found: {n} across {categories used} categories
- Estimated perceived latency reduction: {x}ms avg

## Findings by Category

### {Category Name}

#### {n}. {Flow Name} — {Technique}
**Where:** `src/path/to/file.ts:42`
**Current behavior:** {what happens now}
**Proposed:** {what should happen instead}
**Category:** {which of the 10 categories}
**Confidence:** {high/medium} — {why}
**Savings:** ~{x}ms perceived
**Cost if wrong:** {what's wasted}
**Implementation:** {brief approach}

## Anti-Patterns Found
- {list of anti-patterns with file locations}

## Quick Wins (< 1 hour each)
- {list of easy fixes}

## High Impact (> 1 day, significant improvement)
- {list of larger improvements}
```

## Checklist

Before completing the audit:
- [ ] All user-facing flows identified
- [ ] Each flow analyzed across all 10 categories
- [ ] Candidates rated by confidence/cost/savings
- [ ] Anti-patterns flagged with file locations
- [ ] Framework-specific features checked
- [ ] Report generated with file paths and line numbers
- [ ] Findings sorted into Quick Wins vs High Impact
- [ ] (If --apply) Implementation code generated and reviewed
