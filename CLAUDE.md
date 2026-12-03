# Viral Idea Radar: local collector

This folder collects real trend data for the @how_does_it_work1 idea pipeline and pushes it to a
public GitHub repo (the cloud scan can only read public repos). A cloud scheduled task ("Viral Idea Radar scan", 3x a day) reads
`signals/latest.json` from that repo, turns it into scored reel ideas, and writes them to the
Viral Idea Radar dashboard (https://claude.ai/artifact/98fJKAJz1xUpqrpcQ9TxKo).

## What's here
- `collect.py`: standard-library Python. Sources: Reddit hot posts (upvotes/hour), Google Trends
  "trending now" RSS, YouTube most-popular plus fresh Shorts outliers (needs `YOUTUBE_API_KEY`),
  and the account's own Instagram reels with insights (needs `IG_ACCESS_TOKEN` and `IG_USER_ID`).
  Also (no keys needed): Wikipedia day-over-day pageview spikes, Hacker News front page, Google Trends
  for GB/CA/AU not yet trending in the US (`google_trends_intl`), and `instagram_analysis` (outlier scores,
  rates and caption-trait lift computed from the account's own reels).
  Every source is optional and fails soft; errors are listed in `signals/latest.json`.
  The cloud scan reads `CLOUD_SCAN_ADDENDUM.md` from GitHub at the start of every run (its task holds only the
  short bootstrap line in `CLOUD_SCAN_BOOTSTRAP.txt`), so edit that file and push to change how the scan uses
  the data; nothing needs pasting. The file carries an `ADDENDUM VERSION:` string that the scan writes to each
  `runs` doc as `addendum_version`: bump it on every edit, then check the latest run to confirm it took effect.
- `topics.py`: the topic engine. Merges the same subject across sources (`topics[]`, token-overlap
  matching), tracks heat per topic in `signals/topic_history.json` (committed, compact) to label
  emerging/rising/peaking/fading, flags risky topics, and summarizes YouTube Shorts saturation.
  Lifecycle needs history: stages are low-confidence until a topic has been seen on 3+ runs.
- `insights.py`: analysis of the account's own reels (views and likes), competitor outliers, and the
  `format_playbook` the cloud scan uses to write idea packages.
- Saturation (top 3 topics, cached 6h in `.cache/`) and YouTube competitor channels
  (`config.json` > `competitors.youtube_handles`, like `"@channel"`) both need `YOUTUBE_API_KEY`.
- `competitors_manual.json`: public stats for similar Instagram accounts. Read them with
  `tools/scrape_instagram.js` through the browser pane. Views only appear on the `/reels/` tab, which
  Instagram sometimes login-walls: if so, stop; never log in or work around it.
- `tests/`: `py -m unittest discover -s tests` (keep it green before pushing).
- `config.json`: subreddits, YouTube keywords and categories, Instagram API settings. Edit freely.
- `.github/workflows/collect.yml`: the scheduled run (tests, collect, commit `signals/`, push as github-actions[bot]).
- `run.ps1`: manual local run: pull, collect, commit `signals/`, push. Writes `last-run.log`.
- `.env.example`: copy to `.env` for keys. `.env` is gitignored and must never be committed.

## First-time setup (Claude Code: do these steps for Tex, asking before anything that needs his input)
1. Check Python 3.9+ (`py --version` or `python --version`). If missing: `winget install Python.Python.3.12`.
2. Check git and GitHub CLI (`git --version`, `gh --version`). If missing: `winget install Git.Git GitHub.cli`,
   then `gh auth login` (Tex completes the browser sign-in himself).
3. Dry run: `py collect.py --dry-run`. Reddit and Google Trends should return rows with no keys.
4. Create the public repo and push (confirm `.env` is gitignored first):
   `git init -b main`, `git add .`, `git commit -m "collector"`,
   `gh repo create texdavison/viral-radar --public --source . --push`.
   Confirm `.env` is NOT in the commit.
5. Run once for real: `powershell -ExecutionPolicy Bypass -File run.ps1`, then check `last-run.log`
   and that `signals/latest.json` is on GitHub.
6. Scheduling: the collector runs on GitHub Actions every 3 hours (`.github/workflows/collect.yml`), so it
   doesn't depend on any PC being awake. It needs the repo secret `YOUTUBE_API_KEY` (set it with
   `gh secret set YOUTUBE_API_KEY --repo texdavison/viral-radar --body <key>`; pass it with `--body`, since piping
   adds a line break that makes YouTube reject the key). Run it on demand with
   `gh workflow run collect-signals --repo texdavison/viral-radar`. The old Windows task `ViralRadarCollector`
   is disabled (it never ran reliably: it only works while signed in, awake, and, by default, on AC power).
   GitHub only fires some scheduled slots (observed 3-4 of 8 a day), so extra slots sit before each scan; worst
   case if every slot fires is about 11 runs/day, still inside the YouTube quota.
   Don't re-enable it alongside Actions; both write `signals/` and would conflict. GitHub pauses scheduled
   workflows in a public repo after 60 days with no repo activity: if the file stops updating, re-enable the
   workflow in the Actions tab. `run.ps1` still works for a manual local run (it pulls first).
7. Optional, any time: help Tex create a YouTube Data API key and put it in `.env`.
   Quota math: each run uses about 750-950 units (4 charts + 6 keyword searches at 100 + up to 3 saturation
   searches at 100, cached 6h + about 30 for the ten competitor channels); 8 runs/day is roughly 6,000-7,500 of
   the free 10,000. Manual dry runs also spend quota, so don't spam them. Quota resets at midnight Pacific.
   Topics also get a `fit` score (`topics.py`): the account's winning-reel hashtags plus
   `config.json` > `profile.extra_keywords`, minus `profile.avoid_keywords`. Saturation checks go to fitting topics first.

## Instagram interim: manual stats (`ig_manual.json`)
Until the API token exists, `collect.py` reads `ig_manual.json` (public views/likes/comments scraped
from the profile) and emits them as `instagram.posts` rows with `source: "manual"`; same keys as the API
path, but no shares, saves, reach or watch time. To refresh: reopen the profile's Reels tab logged out
and update the file. Once `IG_ACCESS_TOKEN` and `IG_USER_ID` are set and `instagram.enabled` is true,
the API path takes over automatically and the manual file is ignored.

## Instagram (when the founders grant admin)
Goal: fill `IG_ACCESS_TOKEN` and `IG_USER_ID` in `.env` so each run pulls the account's reels with
views, reach, likes, comments, shares, saves and average watch time. The cloud scan copies these into
the dashboard's Results tab automatically, which is what lets the scoring model learn.
Walk Tex through: the account must be a Professional (Business or Creator) account; create an app at
developers.facebook.com using the "Instagram API with Instagram login" product; add the account and
generate a token with `instagram_business_basic` and `instagram_business_manage_insights`; exchange it
for a long-lived token; get the user id from `GET https://graph.instagram.com/v23.0/me?fields=user_id,username`.
If Meta's current flow or metric names differ from this, follow Meta's current docs and update
`config.json` / `IG_METRIC_SETS` in `collect.py`. Remind Tex that long-lived tokens expire in about 60 days.

## Rules
- Never commit `.env`, tokens or keys. Never print tokens in chat.
- Keep `collect.py` standard-library only.
- Don't change the shape of `signals/latest.json` without also updating the cloud scan's instructions
  (`CLOUD_SCAN_ADDENDUM.md`, and bump its version).
