---
name: ux-speed
version: 2.0.0
description: "Audit, measure, fix, and guard perceived performance — speculative loading, optimistic UI, skeleton screens, cache-first architecture, anticipatory design, with Lighthouse measurement, auto-fix code generation, CI integration, and competitive benchmarking."
trigger: /ux-speed
---

# /ux-speed v2 — Perceived Performance Audit, Fix & Guard

Make your app *feel* instant. Audit for every trick that eliminates perceived latency, measure real impact, generate fixes, and guard against regressions.

## The Principle

> Users don't care about actual speed — they care about *felt* speed. A 3-second load with a skeleton screen feels faster than a 1-second load behind a spinner. The cheapest latency to eliminate is latency you never create.

**Three rules of perceived performance:**
1. **< 100ms** = feels instant (threshold of perception)
2. **< 1s** = feels responsive (user stays in flow)
3. **> 3s** = user considers leaving

## Usage

```
/ux-speed                           # Full audit of current project
/ux-speed <path>                    # Audit a specific directory or file
/ux-speed --category <name>         # Audit only one category (see categories below)
/ux-speed --measure                 # Measure real Web Vitals / Lighthouse scores
/ux-speed --apply                   # Audit AND generate implementation code
/ux-speed --apply --category <name> # Generate fixes for one category only
/ux-speed --benchmark <url>         # Compare your app against a competitor URL
/ux-speed --ci                      # Generate CI/CD guard config (GitHub Actions)
/ux-speed --before-after            # Measure → apply fixes → measure again → diff
```

---

## Part 1: Audit (10 Categories)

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

## Part 2: Measure (`--measure`)

Don't guess — prove it. Run real performance measurement on the project.

### Step 1: Detect the stack

Identify the framework and determine the measurement approach:
- **Web apps** (Next.js, React, Vue, Svelte, Remix) → Lighthouse CLI + Web Vitals
- **React Native** → Perf monitor, Flipper metrics, `InteractionManager` timing
- **Flutter** → DevTools timeline, `WidgetsBinding` frame timing

### Step 2: Run Lighthouse (web apps)

```bash
# Install if needed
npm list -g lighthouse || npm install -g lighthouse

# Run against dev server or production URL
lighthouse <url> --output=json --output-path=./ux-speed-baseline.json \
  --only-categories=performance \
  --chrome-flags="--headless --no-sandbox"
```

Extract key metrics:
```bash
# Parse the JSON report
node -e "
  const r = require('./ux-speed-baseline.json');
  const a = r.audits;
  console.table({
    'LCP': { value: a['largest-contentful-paint'].displayValue, score: a['largest-contentful-paint'].score },
    'FID/INP': { value: (a['interaction-to-next-paint'] || a['max-potential-fid']).displayValue, score: (a['interaction-to-next-paint'] || a['max-potential-fid']).score },
    'CLS': { value: a['cumulative-layout-shift'].displayValue, score: a['cumulative-layout-shift'].score },
    'TBT': { value: a['total-blocking-time'].displayValue, score: a['total-blocking-time'].score },
    'Speed Index': { value: a['speed-index'].displayValue, score: a['speed-index'].score },
    'TTI': { value: a['interactive'].displayValue, score: a['interactive'].score },
  });
"
```

### Step 3: Measure per-route (multi-page apps)

Identify all routes from the codebase, then measure each:

```bash
# Collect routes
grep -rn "path.*:" src/ | grep -oP "path:\s*['\"]([^'\"]+)" | sort -u

# Loop and measure key routes
for route in / /dashboard /profile /settings; do
  lighthouse "http://localhost:3000${route}" \
    --output=json --output-path="./ux-speed-${route//\//_}.json" \
    --only-categories=performance --chrome-flags="--headless"
done
```

### Step 4: Generate baseline report

```markdown
# UX Speed Baseline — {Project Name}
## Measured {date}

| Route | LCP | INP | CLS | TBT | Speed Index | Score |
|-------|-----|-----|-----|-----|-------------|-------|
| /           | 2.4s | 180ms | 0.12 | 450ms | 3.1s | 62 |
| /dashboard  | 1.8s | 95ms  | 0.05 | 220ms | 2.2s | 78 |
| /profile    | 3.1s | 210ms | 0.18 | 680ms | 4.0s | 45 |

## Worst performers (fix these first):
1. /profile — LCP 3.1s, CLS 0.18 (no skeleton, large unoptimized images)
2. /           — TBT 450ms (synchronous third-party scripts)
```

---

## Part 3: Auto-Fix (`--apply`)

Generate pull-ready code for each finding. The skill generates framework-native implementations.

### Skeleton Generator

Analyze the component's rendered structure and generate a matching skeleton:

```
INPUT:  A component that renders a user card with avatar, name, bio, and stats
OUTPUT: A <UserCardSkeleton> component with matching shapes and shimmer animation
```

**For React / Next.js:**
```tsx
// Generated: src/components/UserCardSkeleton.tsx
export function UserCardSkeleton() {
  return (
    <div className="animate-pulse flex space-x-4 p-4">
      <div className="rounded-full bg-gray-200 h-12 w-12" />
      <div className="flex-1 space-y-3 py-1">
        <div className="h-4 bg-gray-200 rounded w-3/4" />
        <div className="h-3 bg-gray-200 rounded w-full" />
        <div className="flex space-x-4">
          <div className="h-3 bg-gray-200 rounded w-1/4" />
          <div className="h-3 bg-gray-200 rounded w-1/4" />
          <div className="h-3 bg-gray-200 rounded w-1/4" />
        </div>
      </div>
    </div>
  );
}
```

**For Flutter:**
```dart
// Generated: lib/widgets/user_card_skeleton.dart
class UserCardSkeleton extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Shimmer.fromColors(
      baseColor: Colors.grey[300]!,
      highlightColor: Colors.grey[100]!,
      child: Row(children: [
        CircleAvatar(radius: 24, backgroundColor: Colors.white),
        SizedBox(width: 16),
        Expanded(child: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Container(height: 14, width: 150, color: Colors.white),
            SizedBox(height: 8),
            Container(height: 12, width: double.infinity, color: Colors.white),
          ],
        )),
      ]),
    );
  }
}
```

### Optimistic Mutation Wrapper

Wrap existing mutations with optimistic updates:

**For React Query / TanStack Query:**
```tsx
// Generated: wraps existing useMutation with optimistic update
const toggleLike = useMutation({
  mutationFn: (postId: string) => api.toggleLike(postId),
  onMutate: async (postId) => {
    await queryClient.cancelQueries({ queryKey: ['posts', postId] });
    const previous = queryClient.getQueryData(['posts', postId]);
    queryClient.setQueryData(['posts', postId], (old: Post) => ({
      ...old,
      liked: !old.liked,
      likeCount: old.liked ? old.likeCount - 1 : old.likeCount + 1,
    }));
    return { previous };
  },
  onError: (_err, postId, context) => {
    queryClient.setQueryData(['posts', postId], context?.previous);
  },
  onSettled: (_data, _err, postId) => {
    queryClient.invalidateQueries({ queryKey: ['posts', postId] });
  },
});
```

### Prefetch Wiring

Add hover/focus prefetch to navigation links:

**For Next.js:**
```tsx
// Generated: wraps <Link> with onMouseEnter prefetch
import { useRouter } from 'next/navigation';

function PrefetchLink({ href, children, ...props }: LinkProps) {
  const router = useRouter();
  return (
    <Link
      href={href}
      onMouseEnter={() => router.prefetch(href)}
      {...props}
    >
      {children}
    </Link>
  );
}
```

**For SvelteKit** — add to layout:
```html
<!-- Generated: add to src/routes/+layout.svelte or individual pages -->
<a href="/dashboard" data-sveltekit-preload-data="hover">Dashboard</a>
```

### Speculation Rules Injection

Generate browser-native prerender config:

```html
<!-- Generated: add to <head> or layout -->
<script type="speculationrules">
{
  "prerender": [
    {
      "where": { "href_matches": ["/dashboard", "/profile/*", "/settings"] },
      "eagerness": "moderate"
    }
  ],
  "prefetch": [
    {
      "where": { "selector_matches": "a[href]" },
      "eagerness": "conservative"
    }
  ]
}
</script>
```

### Stale-While-Revalidate Wiring

Wrap bare fetches with cache strategy:

**For React Query:**
```tsx
// Generated: wrap existing useQuery with SWR config
const { data } = useQuery({
  queryKey: ['dashboard'],
  queryFn: fetchDashboard,
  staleTime: 5 * 60 * 1000,     // 5 min — show cached for this long
  gcTime: 30 * 60 * 1000,       // 30 min — keep in cache
  refetchOnWindowFocus: true,     // refresh when user comes back
  placeholderData: keepPreviousData, // no flash on refetch
});
```

### Image Optimization

Replace bare `<img>` with optimized components:

**For Next.js:**
```tsx
// Generated: replace <img> with <Image> + blur placeholder
import Image from 'next/image';

<Image
  src={user.avatar}
  alt={user.name}
  width={48}
  height={48}
  placeholder="blur"
  blurDataURL={user.avatarBlurHash}  // or generate at build time
  loading="lazy"
/>
```

---

## Part 4: Before/After Proof (`--before-after`)

The most compelling output: proof that the fixes work.

### Workflow

```
1. Run --measure          → save as baseline
2. Run --apply            → generate and apply fixes
3. Run --measure again    → save as after
4. Diff the two           → output comparison table
```

### Output format

```markdown
# UX Speed Before/After — {Project Name}

## Summary
- Routes measured: 5
- Average LCP improvement: -1.2s (2.4s → 1.2s)
- Average CLS improvement: -0.08 (0.12 → 0.04)
- Perceived speed score: 62 → 84

## Route-by-Route

| Route | Metric | Before | After | Delta | Fix Applied |
|-------|--------|--------|-------|-------|-------------|
| / | LCP | 2.4s | 0.8s | **-1.6s** | Skeleton screen + prefetch |
| / | CLS | 0.12 | 0.02 | **-0.10** | Image dimensions + skeleton |
| /profile/:id | LCP | 3.1s | 1.1s | **-2.0s** | Hover prefetch + blur-up images |
| /profile/:id | INP | 210ms | 85ms | **-125ms** | Optimistic mutation |
| /dashboard | LCP | 1.8s | 0.6s | **-1.2s** | Stale-while-revalidate |

## Fixes Applied
1. Added `<DashboardSkeleton>` — `src/components/DashboardSkeleton.tsx` (new)
2. Wrapped like mutation with optimistic update — `src/hooks/useLike.ts:15`
3. Added stale-while-revalidate to dashboard query — `src/hooks/useDashboard.ts:8`
4. Added blur placeholders to all `<Image>` — 12 files modified
5. Added Speculation Rules to layout — `src/app/layout.tsx:22`
```

---

## Part 5: CI/CD Guard (`--ci`)

Generate config that prevents perceived-performance regressions.

### GitHub Actions workflow

```yaml
# Generated: .github/workflows/ux-speed-guard.yml
name: UX Speed Guard

on:
  pull_request:
    branches: [main]

jobs:
  ux-speed:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Build
        run: npm run build

      - name: Start server
        run: npm start &
        env:
          PORT: 3000

      - name: Wait for server
        run: npx wait-on http://localhost:3000 --timeout 30000

      - name: Run Lighthouse
        uses: treosh/lighthouse-ci-action@v12
        with:
          urls: |
            http://localhost:3000/
            http://localhost:3000/dashboard
            http://localhost:3000/profile/1
          budgetPath: ./ux-speed-budget.json
          uploadArtifacts: true

      - name: Check for anti-patterns
        run: |
          # Fail if new spinners added without skeletons
          SPINNERS=$(grep -rn "Spinner\|CircularProgress" src/ --include="*.tsx" --include="*.jsx" | wc -l)
          SKELETONS=$(grep -rn "Skeleton\|skeleton" src/ --include="*.tsx" --include="*.jsx" | wc -l)
          if [ "$SPINNERS" -gt "$SKELETONS" ]; then
            echo "::warning::More spinners ($SPINNERS) than skeletons ($SKELETONS). Consider replacing spinners with skeleton screens."
          fi

          # Warn if fetch without cache strategy
          BARE_FETCHES=$(grep -rn "useQuery\|useSWR" src/ --include="*.ts" --include="*.tsx" | grep -v "staleTime\|cache\|revalidate" | wc -l)
          if [ "$BARE_FETCHES" -gt 0 ]; then
            echo "::warning::$BARE_FETCHES queries without explicit cache/stale strategy found."
          fi
```

### Performance budget

```json
// Generated: ux-speed-budget.json
[
  {
    "path": "/*",
    "timings": [
      { "metric": "largest-contentful-paint", "budget": 2500 },
      { "metric": "interactive", "budget": 3800 },
      { "metric": "total-blocking-time", "budget": 300 },
      { "metric": "cumulative-layout-shift", "budget": 0.1 }
    ],
    "resourceSizes": [
      { "resourceType": "script", "budget": 300 },
      { "resourceType": "image", "budget": 200 },
      { "resourceType": "total", "budget": 800 }
    ]
  }
]
```

---

## Part 6: Competitive Benchmarking (`--benchmark <url>`)

Compare your perceived performance against a competitor.

### Workflow

```
1. Measure your app         → your scores
2. Measure competitor URL   → their scores
3. Diff                     → gap analysis
```

### Run competitor measurement

```bash
lighthouse <competitor-url> --output=json --output-path=./ux-speed-competitor.json \
  --only-categories=performance --chrome-flags="--headless --no-sandbox"
```

### Output format

```markdown
# Competitive Benchmark — {Your App} vs {Competitor}

| Metric | You | Competitor | Gap | Verdict |
|--------|-----|-----------|-----|---------|
| LCP | 2.4s | 1.1s | +1.3s | They prefetch aggressively |
| INP | 180ms | 60ms | +120ms | They use optimistic UI |
| CLS | 0.12 | 0.02 | +0.10 | They use skeleton screens + image placeholders |
| TBT | 450ms | 150ms | +300ms | They lazy-load third-party scripts |
| Score | 62 | 91 | -29 | Significant gap |

## What they're doing that you're not:
1. **Skeleton screens** — visible on every route transition
2. **Hover prefetch** — links preload on mouse enter
3. **Image blur-up** — all images have LQIP placeholders
4. **Optimistic mutations** — likes/saves update instantly

## Closing the gap:
Run `/ux-speed --apply` to generate fixes targeting these specific gaps.
```

---

## Part 7: User Flow Analysis

Analyze actual navigation patterns to make prefetch decisions data-driven instead of guessed.

### From analytics (if available)

```bash
# Search for analytics/tracking to find real user paths
grep -rn "analytics\|gtag\|mixpanel\|posthog\|amplitude\|segment" src/
```

If analytics is present, ask the user for top navigation paths and use them to prioritize prefetch.

### From route structure (always available)

Analyze the route tree to infer likely navigation flows:

```bash
# Map all routes
grep -rn "path\|route\|href" src/ --include="*.tsx" --include="*.ts" --include="*.vue" --include="*.svelte"

# Map all internal links to find most-linked-to routes
grep -rn "href=\|to=\|push(\|navigate(" src/ | grep -oP "['\"]\/[^'\"]*['\"]" | sort | uniq -c | sort -rn
```

### Output: Prefetch priority map

```markdown
## Navigation Flow Analysis

### Most linked-to routes (likely high-traffic):
1. /dashboard (linked from 12 places) → PRERENDER candidate
2. /profile/:id (linked from 8 places) → PREFETCH on hover
3. /settings (linked from 4 places) → PREFETCH on hover
4. /billing (linked from 2 places) → no prefetch needed

### Inferred user flows:
- Login → /dashboard (99% confidence) → PRERENDER after auth
- /dashboard → /project/:id (high confidence) → PREFETCH on hover
- /project/:id → /settings (medium confidence) → PREFETCH on hover
- /settings → /billing (low confidence) → no prefetch
```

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
| **Flutter** | `precacheImage`, `FutureBuilder` with cache, optimistic state, `Shimmer` |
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
- Lighthouse baseline score: {n}/100 (if --measure used)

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

## Measurements (if --measure)
- {route-by-route Lighthouse scores}

## Before/After (if --before-after)
- {comparison table with deltas}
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
- [ ] (If --measure) Lighthouse/Web Vitals baseline captured
- [ ] (If --apply) Implementation code generated and reviewed
- [ ] (If --before-after) Before and after measurements compared
- [ ] (If --ci) GitHub Actions workflow and budget file generated
- [ ] (If --benchmark) Competitor comparison table generated
