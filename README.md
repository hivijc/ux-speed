# /ux-speed — Perceived Performance Audit for Claude Code

A [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that audits your codebase for perceived-performance opportunities — the tricks that make Instagram, Gmail, and Spotify feel instant.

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

It also flags **anti-patterns** that make apps feel slower than they are (spinners on predictable routes, uploads that wait for submit, waterfall requests, etc.).

## Install

Copy the skill into your Claude Code skills directory:

```bash
# Global (all projects)
mkdir -p ~/.claude/skills/ux-speed
cp SKILL.md ~/.claude/skills/ux-speed/SKILL.md

# Or project-level (single project)
mkdir -p .claude/skills/ux-speed
cp SKILL.md .claude/skills/ux-speed/SKILL.md
```

## Usage

Inside Claude Code:

```
/ux-speed                     # Full audit of current project
/ux-speed <path>              # Audit a specific directory or file
/ux-speed --apply             # Audit AND generate implementation code
/ux-speed --category <name>   # Audit only one category
```

## Output

Generates a structured markdown report with:
- Opportunities found per category
- File paths and line numbers
- Confidence / savings / cost rating per finding
- Quick wins (< 1 hour) vs high-impact improvements
- Framework-specific recommendations (Next.js, React, Vue, Svelte, Flutter, React Native)

## The psychology

- **< 100ms** = feels instant
- **< 1s** = feels responsive
- **> 3s** = user considers leaving
- Spinners *increase* perceived wait; skeletons *decrease* it

## License

MIT
