# 🛰️ Repo Radar

Finds **large, fast-growing GitHub repos** in five focus areas — marketing
skills, agentic workflows, vibe-code video games, video editing via Claude
workflows, and Grok bot integration workflows. Runs itself weekly and hands you a
ranked digest. Edit `interests.yml` anytime to retune.

## How it works

1. A scheduled GitHub Action (`.github/workflows/repo-radar.yml`) runs
   **every Monday at 08:00 AEST** (22:00 UTC; and on-demand from the Actions tab).
2. `radar.py` reads `interests.yml`, runs each lane's search queries against the
   GitHub Search API, filtered to repos **created in the last 365 days** above a
   **large** star floor (`min_stars: 500`, with lower per-lane overrides for young
   niches).
3. Results are **ranked by size + momentum**, and each lane adds a
   **🚀 Fastest-growing** pair — the biggest 7-day star gains.
4. Each digest opens with **🔥 Breakouts this week** — repos born in the last 14
   days past ≥500⭐, **plus any-age repos that gained ≥300⭐ in ~7 days**. Fastest first.
5. Anything already in `seen.json` is dropped, so each digest shows only repos
   you haven't been shown before.
6. The digest is written to `digests/YYYY-MM-DD.md` (+ `digests/latest.md`),
   committed back to the repo, and **emailed to you**.

## Email delivery (set up once)

The Action emails the digest via Gmail SMTP. Add three repo secrets
(**Settings → Secrets and variables → Actions**):

| Secret | Value |
|---|---|
| `GMAIL_USERNAME` | your full Gmail address |
| `GMAIL_APP_PASSWORD` | a Google **App Password** — create at <https://myaccount.google.com/apppasswords> (requires 2-Step Verification). Not your normal password. |
| `EMAIL_TO` | *(optional)* where to send; defaults to `GMAIL_USERNAME` |

Until those are set the email step just logs "not configured" and skips — the
digest is still committed to `digests/`. Prefer a GitHub issue instead of (or as
well as) email? Set `CREATE_ISSUE: "true"` in the workflow and restore
`issues: write` under `permissions`.

## Tuning it — `interests.yml`

```yaml
settings:
  created_within_days: 120   # how "new" a repo must be
  min_stars: 50              # noise floor — raise to be pickier
  per_theme: 6               # how many repos per theme per digest
  languages: []              # e.g. [Python, TypeScript] to restrict
  exclude_owners: [MJB1000]  # skip your own repos
  exclude_keywords: [awesome, roadmap, ...]   # kill listicles/courses

themes:
  - name: AI agents & LLM tooling
    queries:
      - "topic:mcp"
      - "claude anthropic in:name,description,readme"
      # add/remove queries freely — GitHub repo-search syntax
```

Each query gets `created:>=<date> stars:>=<min_stars>` appended automatically.

## Running it yourself

```bash
pip install pyyaml
GITHUB_TOKEN=<your_token> python repo-radar/radar.py     # writes a digest
python repo-radar/radar.py --selftest                    # offline sanity check
```

`GITHUB_TOKEN` is optional for searching (it just raises rate limits). To test
email locally: `SEND_EMAIL=true SMTP_USER=you@gmail.com SMTP_PASS=<app-pw> python repo-radar/radar.py`.

## Files

| File | Purpose |
|---|---|
| `interests.yml` | What to hunt for. **This is the knob you turn.** |
| `radar.py` | The search + rank + digest engine (stdlib + PyYAML only). |
| `seen.json` | Memory of repos already surfaced — prevents repeats. |
| `digests/` | Dated digests; `latest.md` always mirrors the newest. |

## Want another delivery channel?

Email is wired in. The engine produces clean markdown, so pushing the same
digest to a Notion "Repo Radar" page or a Slack channel is a small follow-up —
say the word and I'll add it.
