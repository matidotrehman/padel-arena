# Chart

Stack: Svelte 5 + Vite + Tailwind 4
Platforms: web (mobile-first PWA-style, responsive desktop dashboard at lg:)
Visits: on

## Top tasks
1. Check who's leading and your own stats — Board (Leaderboard) tab
2. Run an Americano mixer session and log scores — Mixer tab
3. Log or edit a one-off match — History tab

## Users and context
A small friend group (6 named players) tracking padel matches and an Americano-style
rotation. Opened mostly one-handed on a phone, often courtside between games; a desktop
dashboard view also exists for browsing stats at a desk.

## Brand
- Color: "Trackside" palette — electric cyan `--accent-fg`/`--accent-bright` (#00E5FF-ish),
  neon volt `--accent-volt` for headline stats, reserved gold `--accent-gold` for rank-1/hero
  moments only, obsidian/navy page (`--page-solid`). Chosen deliberately across 7 prior
  redesign passes (see project memory) — do not reintroduce a different accent without asking.
- Type: Fraunces (display/headings), Inter (body), JetBrains Mono (scores/stats, `.mono`).
- Keep: per-player avatar emoji + color identity (`NEON_PALETTE`/`DEFAULT_ANIMALS`) and the
  🥇🥈🥉 rank medal emoji — user-chosen identity data, not decorative chrome.
- Style: none (bespoke "Trackside" system, not one of the skill's named styles).

## Accepted
- `tracked-caps-label`: the small uppercase/tracked field-caption style (stat units like
  "pts/game", "rank by", section eyebrows) is this app's established, consistently-applied
  type system from prior redesign passes, not scattered generated noise — kept app-wide.
  Decided 2026-12-03 during this visit's treat pass.
- `glass-everywhere` on modal/sheet backdrops: correct use per the rule — system material
  belongs on bars and sheets; content surfaces elsewhere are opaque.
- `default-lucide` in `achievements.js`: icons there are semantic per-achievement meanings
  (Crown, Shield, Target…), not generic placeholder "feature" icons.
- `hover-scale` / `transition-all` on desktop-only `:hover` rules and tap `active:scale`
  affordances: invisible on touch (mobile is the primary surface), low value to chase.

## Off limits
- None known.
