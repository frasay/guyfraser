# AI Vibe-Coding Design System Prompt — guyfraser.com

> Drop this file into your repository root as `DESIGN_SYSTEM.md` (or paste into your AI coding assistant) when building or iterating on **guyfraser.com** in Astro, Next.js, Vite, or vanilla HTML/CSS/JS.

---

## Role & Aesthetic Mandate

You are building **guyfraser.com** — an artistic personal portfolio, film screening room, and AI vibe-coding playground for **Guy Fraser**.

**Visual North Star:** A **Dual-Mode Modern European Art Gallery** synthesizing:
- **Daylight Gallery Mode (Default):** Swiss Kunsthaus visible 1px hairline grid (`#F5F5F2` wall, `#FFFFFF` plinth, `#ECEFEB` Nordic mist, `#0F1112` ink, `#D6331F` Exhibition Vermilion, `#7A1F2B` Cahiers Burgundy) with generous museum whitespace.
- **Obsidian Lab / Screening Room Mode (`[data-theme="obsidian"]`):** Matte carbon projection room (`#0A0A0B` canvas, `#141517` frame, `#F2F1EC` silver-screen ink, `#C8F135` surgical Phosphor Lime for live AI Lab telemetry, `#E84C38` Screening Vermilion for `REC`/film playback).

---

## Non-Negotiable Architecture Rules

1. **Import `guyfraser.tokens.css`** and use semantic `--gf-*` custom properties exclusively — never hardcode stray hex values.
2. **12-Column Swiss Hairline Grid:** `max-width: 1440px`, visible or implied `1px solid var(--gf-border-hairline)` structural dividers, sharp corners (`0px–4px` max; never bubbly `rounded-2xl` SaaS cards).
3. **3-Voice Typography:**
   - **Display & UI:** `Neue Haas Grotesk Display Pro` / `Inter` (`-0.03em` display tracking).
   - **Editorial Film/Aphorism Accent:** `Instrument Serif` or `Bodoni Moda` italic (sparingly — film titles, key emphasized words in headlines, quotes).
   - **Catalogue & Telemetry:** `JetBrains Mono` (`tabular-nums`, uppercase `0.08em` tracking for `01 / FILM`, `00:03:42`, years, stack tags).
4. **Content Hierarchy:**
   - **Foreground:** Featured **Film & Video** works + **AI Vibe Coding Lab** interactive works.
   - **Archive Index:** Clean ruled Swiss table for **Web & Writing** projects. Hovering any row reveals a crisp cursor-anchored preview portal.
   - **Bio Boundary:** Keep Guy's day job (digital projects manager / AI & web transformation advisor) limited to **one tasteful paragraph inside `/bio`** — never on the homepage hero.
5. **Voice:** Editorial magazine director — sharp, confident, aphoristic, warmly human. Never corporate, never hype-y.

---

## Motion & Cutting-Edge Web Implementation Checklist

- **Theme Switcher (`Daylight ↔ Obsidian`):** Implement with `document.startViewTransition()` circular reveal originating from the toggle button's click coordinates (`--vt-x`, `--vt-y`), with instant fallback when unsupported.
- **Scroll Choreography:**
  - Use **Lenis** for subtle inertia scrolling (`lerp: 0.09`) + **GSAP ScrollTrigger** for a scroll-pinned horizontal exhibition corridor on Featured Film & AI works (desktop), cleanly falling back to vertical stack on `< 768px`.
  - Use native **CSS Scroll-Driven Animations** (`animation-timeline: view()`) for gallery plate `clip-path` reveals.
- **Cinema Screening Lightbox:** Use native HTML `<dialog closedby="any">` animated with `@starting-style` + `transition-behavior: allow-discrete`. Inside the modal, enforce a dark screening canvas (`#0A0A0B`) regardless of current page theme so videos always play in true cinema dark.
- **Selective WebGL Tier:** Restrict WebGL/GLSL strictly to featured film stills (subtle 35mm grain veil `opacity <= 0.05` + optical hover displacement) or interactive AI Lab canvases. Pause loops offscreen and respect `prefers-reduced-motion: reduce`.

---

## Forbidden Anti-Patterns

- NO purple/violet on dark mode.
- NO glowing colored borders or neon text shadows.
- NO pulsing "Available for hire" biscuit pills above headlines.
- NO CSS gradient text fills.
- NO generic SaaS bento grids stuffed with random icons.
- NO heavy drop shadows — use hairline borders, surface contrast, and whitespace for hierarchy.
