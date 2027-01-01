# Changelog

## v1.2.1 — 2027-01-01

Breakouts now also catch **established repos that suddenly surge**, not just new ones.

### Changed
- **🔥 Breakouts this week** now includes two kinds: **NEW** (created in the last
  `breakout_within_days` with `≥ breakout_min_stars`) and **SURGE** (any age, gained
  `≥ breakout_surge_7d` (300) stars over ~7 days via real `stars.json` deltas, total
  `≥ breakout_min_stars`). Each row tags which (`🔥 N/day · 3d old` vs `📈 +N⭐/7d · 2y old`).
- New setting `breakout_surge_7d`. Surges appear once ~a week of history exists.

## v1.2.0 — 2027-01-01

Added a **Breakouts this week** section — the fix for surfacing recent hits.

### Added
- **🔥 Breakouts this week** at the top of every digest: a cross-lane list of
  repos **born in the last `breakout_within_days` (14)** already past
  **`breakout_min_stars` (500)**, ranked by stars/day (fastest first),
  `breakout_count` (6) shown. Isolates the week's serious new hits from the
  established giants that dominate the lane rankings.
- New settings: `breakout_within_days`, `breakout_min_stars`, `breakout_count`.


## v1.1.0 — 2027-01-01

Refocused on **large, fast-growing** repos in five areas.

### Changed
- **Lanes → 5 focus areas:** Marketing skills · Agentic workflows · Vibe-code
  video games · Video editing via Claude workflows · Grok bot integration
  workflows. (Replaces the previous 14 broad lanes.)
- **"Large" floor:** `min_stars` 150 → **500** globally; young niches (vibe-code
  games, video editing, Grok) keep lower per-lane floors so they aren't starved.
- **Wider window:** `created_within_days` 120 → **365**, so established large
  repos qualify, not just brand-new ones.
- **"Fastest-growing" group:** the second per-lane group is now about *growth,
  not smallness* — the biggest 7-day star gains (no small-size cap;
  `rising_max_stars` raised to 50000).
- **Cadence:** daily → **weekly** (Mondays 08:00 AEST). Curation routine moves to
  Mondays 09:00 AEST.

## v1.0.0 — 2026-06-20

First packaged release. A self-running GitHub trend radar that scouts new,
fast-rising repos in your interest areas and emails you a digest.

### Features
- **Daily scout** — a GitHub Action runs `radar.py` every day at 08:00 AEST
  (22:00 UTC), commits a dated digest to `digests/`, and emails it.
- **14 interest lanes** — AI agents, multimodal, marketing/analytics, web stack,
  self-development, Claude/agent craft, community/social, customer-service AI,
  Meta inbox & omnichannel, wildcard, ads & paid growth, short-form video,
  e-commerce & Shopify, and brand systems. Edit `interests.yml` to retune.
- **5 picks per lane:**
  - **🚀 Top momentum** — top `per_theme` (3) by stars/day since creation.
  - **🌱 Rising fast** — 2 *small* repos (≤ `rising_max_stars`) gaining stars over
    a ~7-day window, from the `stars.json` rolling history. A cold-start proxy
    surfaces brand-new small repos until 7 days of history accrue.
- **Branded digest** — banner image header, momentum/7-day labels, one-line
  blurbs (lean, skimmable email + markdown).
- **De-duped** — `seen.json` ensures each digest shows only repos you haven't
  been shown before.
- **Optional curation routine** — a Claude Code session (see `ROUTINE.md`) trims
  each digest to the handful that matter and drafts the email.
- **Dependency-free** — Python stdlib + PyYAML only.

### Config (`interests.yml` → `settings`)
`created_within_days`, `min_stars` (+ per-lane override), `per_theme`,
`rising_count`, `rising_max_stars`, `rising_within_days`, `header_image`,
`languages`, `exclude_owners`, `exclude_keywords`.

### State files (owned by the Action — don't hand-edit)
`seen.json` (de-dupe memory) · `stars.json` (7-day star history) · `digests/`.
