# 🛰️ Repo Radar · v1.2.1

Self-running GitHub trend radar. Finds **large, fast-growing repos** in five focus
areas, leads each digest with the week's **🔥 breakouts** (young repos with serious
traction), writes a **weekly** digest, emails it — and (optionally) has a Claude
Code routine curate it down to what matters for you. See `CHANGELOG.md` for
what's in this release.

## Interest lanes

Configured in `interests.yml` (edit anytime):

1. **Marketing skills** — marketing-automation, AI marketing/content/SEO/copywriting skills.
2. **Agentic workflows** — AI agents, multi-agent, orchestration, workflow automation.
3. **Vibe-code video games** — vibe-coded / AI-generated games, browser & three.js games.
4. **Video editing via Claude workflows** — AI video editing, ffmpeg pipelines, Claude video tooling.
5. **Grok bot integration workflows** — Grok / xAI bots, APIs, and integrations.

## How it works

1. A scheduled GitHub Action (`.github/workflows/radar.yml`) runs
   **every Monday at 08:00 AEST** (22:00 UTC; and on-demand from the Actions tab).
2. `radar.py` reads `interests.yml`, runs each lane's search queries against the
   GitHub Search API, filtered to repos **created in the last 365 days** above a
   star floor (global `min_stars: 500` for "large", or a lower per-lane override
   for young niches like Grok bots and vibe-code games).
3. Each lane shows **5 repos**: the top `per_theme` (3) by **size + momentum**,
   plus a **🚀 Fastest-growing** group of 2 with the **biggest 7-day star gains**.
   The 7-day signal comes from `stars.json`, a rolling star-count history the
   Action commits each run; until it accrues, the newest high-velocity repos fill
   those slots.
4. Anything already in `seen.json` is dropped, so each digest is only new repos.
5. Each digest opens with **🔥 Breakouts this week** — a cross-lane section of the
   week's serious hits: repos **born** in the last `breakout_within_days` (14) with
   `≥ breakout_min_stars` (500), **plus any-age repos that surged** `≥ breakout_surge_7d`
   (300) stars over ~7 days (real `stars.json` deltas). Fastest first.
6. The digest is written to `digests/YYYY-MM-DD.md` (+ `digests/latest.md`),
   committed back, and **emailed to you**.
7. *(Optional)* A Claude Code routine reads the fresh digest and emails you a
   curated, opinionated shortlist. See **`ROUTINE.md`**.

## Set up email (once)

Add three repo secrets (**Settings → Secrets and variables → Actions**):

| Secret | Value |
|---|---|
| `GMAIL_USERNAME` | your full Gmail address |
| `GMAIL_APP_PASSWORD` | a Google **App Password** — <https://myaccount.google.com/apppasswords> (needs 2-Step Verification). Not your normal password. |
| `EMAIL_TO` | *(optional)* where to send; defaults to `GMAIL_USERNAME` |

Until set, the email step logs "not configured" and skips; the digest is still
committed to `digests/`.

## Run it yourself

```bash
pip install -r requirements.txt
GITHUB_TOKEN=<your_token> python radar.py     # writes a digest
python radar.py --selftest                    # offline sanity check
```

`GITHUB_TOKEN` is optional for searching (raises rate limits); the GitHub Action
supplies one automatically.

## Files

| File | Purpose |
|---|---|
| `interests.yml` | What to hunt for. **The knob you turn.** |
| `radar.py` | Search + rank + digest engine (stdlib + PyYAML only). |
| `seen.json` | Memory of repos already surfaced — prevents repeats. |
| `digests/` | Dated digests; `latest.md` mirrors the newest. |
| `ROUTINE.md` | The Claude Code curation routine — prompt + setup. |
