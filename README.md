# /ux-speed v2 — Perceived Performance Audit, Fix & Guard

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that audits your codebase for perceived-performance opportunities, measures real impact with Lighthouse, generates pull-ready fixes, and guards against regressions in CI.

The tricks that make Instagram, Gmail, and Spotify feel instant — applied to your codebase.

## What's new in v2

| Feature | v1 | v2 |
|---------|----|----|
| **Detection** | Static grep | Static + Lighthouse measurement |
| **Output** | Report | Report + generated code |
| **Proof** | "This could be slow" | "LCP is 2.4s → here's the fix → now it's 0.8s" |
| **Integration** | One-off audit | CI guard + performance budget |
| **Prefetch logic** | Heuristic | Data-driven from route analysis |
| **Benchmarking** | — | Compare against competitor URLs |

## What it audits

| # | Category | The trick |
|---|----------|-----------|
| 1 | **Speculative Prefetching** | Start loading before the user asks (the Instagram upload trick) |
| 2 | **Optimistic UI** | Show results before the server confirms |
| 3 | **Skeleton Screens** | Grey placeholders instead of spinners (~40% faster perceived) |
| 4 | **Progressive Image Loading** | Blur-up placeholders, swap in full image |
| 5 | **Stale-While-Revalidate** | Show cached data instantly, refresh in background |
| 6 | **Anticipatory Design** | Predict what the user needs using context signals |
| 7 | **Instant Navigation** | Prerender the next page before the user clicks |
| 8 | **Passive-to-Active Waiting** | If you must wait, make it useful or entertaining |
| 9 | **Lazy Loading with Priority Lanes** | Critical first, nice-to-have during idle |
| 10 | **Offline-First Architecture** | Cache by default, network as enhancement |

Plus **anti-pattern detection** — spinners on predictable routes, uploads that wait for submit, waterfall requests, bare fetches without cache strategy, etc.

## Install

```bash
# Global (all projects)
mkdir -p ~/.claude/skills/ux-speed
curl -o ~/.claude/skills/ux-speed/SKILL.md \
  https://raw.githubusercontent.com/hivijc/ux-speed/main/SKILL.md

# Or project-level (single project)
mkdir -p .claude/skills/ux-speed
curl -o .claude/skills/ux-speed/SKILL.md \
  https://raw.githubusercontent.com/hivijc/ux-speed/main/SKILL.md
```

## Usage

Inside Claude Code:

```
/ux-speed                           # Full audit of current project
/ux-speed <path>                    # Audit a specific directory or file
/ux-speed --category <name>         # Audit only one category
/ux-speed --measure                 # Measure real Lighthouse / Web Vitals scores
/ux-speed --apply                   # Audit AND generate implementation code
/ux-speed --before-after            # Measure → apply fixes → measure again → show diff
/ux-speed --benchmark <url>         # Compare your app against a competitor
/ux-speed --ci                      # Generate GitHub Actions guard + perf budget
```

## Output

### Audit report
- Opportunities found per category with file paths and line numbers
- Confidence / savings / cost rating per finding
- Quick wins (< 1 hour) vs high-impact improvements
- Framework-specific recommendations

### Measurement (`--measure`)
- Per-route Lighthouse scores (LCP, INP, CLS, TBT, Speed Index)
- Baseline snapshot saved for comparison

### Auto-fix (`--apply`)
- Skeleton components matching your actual UI layout
- Optimistic mutation wrappers (React Query, SWR)
- Prefetch wiring (hover prefetch, Speculation Rules API)
- Stale-while-revalidate configuration
- Image optimization (`<Image>` with blur placeholders)

### Before/after (`--before-after`)
```
Route          LCP before → after    Perceived gain
/dashboard     2.4s → 0.8s          -1.6s (skeleton + prefetch)
/profile/:id   1.8s → 0.3s          -1.5s (hover prefetch + cache)
```

### CI guard (`--ci`)
- GitHub Actions workflow with Lighthouse CI
- Performance budget JSON (LCP < 2.5s, CLS < 0.1, TBT < 300ms)
- Anti-pattern checks (spinner count, bare fetches)

### Competitive benchmark (`--benchmark`)
- Side-by-side scores vs competitor
- Gap analysis with specific recommendations

## Supported frameworks

Next.js, React, React Query/SWR, Remix, Vue/Nuxt, Svelte/SvelteKit, Flutter, React Native, Supabase

## The psychology

- **< 100ms** = feels instant
- **< 1s** = feels responsive
- **> 3s** = user considers leaving
- Spinners *increase* perceived wait; skeletons *decrease* it

## License

MIT
