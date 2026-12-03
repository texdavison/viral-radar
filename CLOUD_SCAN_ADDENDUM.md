# Viral Idea Radar scan: extra signals and how to use them

The "Viral Idea Radar scan" cloud task fetches this file from GitHub at the start of every run and follows
it, so edits made here take effect on the next scan with nothing to paste. The task's own instructions hold only a
short bootstrap line (see `CLOUD_SCAN_BOOTSTRAP.txt`). The collector adds these optional keys to
`signals/latest.json`; existing keys are unchanged. If a key is missing or empty, ignore it and carry on.

```
ADDENDUM VERSION: 2026-12-03-a
Write this exact string into the runs doc for this scan as addendum_version, so the owner can see which
version of these instructions actually ran.

FRESHNESS OF signals/latest.json (generated_at):
  - A file up to about 30 hours old is usable. topics, lifecycle, fit, risk_flags, competitor_outliers,
    format_playbook and instagram_analysis all change slowly. Use them.
  - The fast-moving lists (google_trends, google_trends_intl, hackernews) are only trustworthy for about 8 hours.
    When they are older, use live web search for what is trending right now, and still use topics for context.
  - Always say the file's age in the run's data_source (for example "collector file 5h old"). Never call a file
    under 30 hours old "stale". If the file is older than 30 hours, say so and fall back to web search only.

EXTRA SIGNALS (new in signals/latest.json; all optional)

1. topics[]  <- START HERE. The collector has already merged the same subject across sources, so score
   topics, not raw rows. Each topic has:
   - topic, sources[], source_count: how many independent sources show it (Google Trends US, Google
     Trends GB/CA/AU, Wikipedia, Hacker News, Reddit, YouTube). 2+ sources is a much stronger signal
     than one spike; 3+ is rare and valuable.
   - fit (0-100) and fit_reasons[]: how closely the topic touches subjects this account has already won with
     (hashtags of its winning reels plus a few configured keywords). 0 means nothing in common with past
     winners, not that it is bad: it is just unproven for this account, so require stronger evidence
     elsewhere (more sources, rising, open competition). 68+ means a strong match; say which fit_reasons in
     the idea's why_now. Topics are already sorted multi-source first, then by fit, then heat.
   - lifecycle: emerging | rising | peaking | fading, with lifecycle_confidence (low until the topic has
     been seen on 3+ scans; topic_meta.history_depth_hours says how much history exists). window_hint is
     advice for that stage. Prefer rising and emerging; avoid fading unless the idea is evergreen. Treat
     peaking as "needs a fresh angle". Don't over-trust low-confidence stages. Most topics appear only once
     (typical lifetime is about 16 hours), so "emerging" is the usual state and carries little information.
   - signals{}: the raw numbers per source. evidence[]: the actual headlines/titles/links to cite.
   - risk_flags[]: nicotine, gambling, politics_war, death_tragedy, adult. A flag means "needs care", not
     "forbidden": either find a safe angle or mark the idea as risky and say why. Never hide a flag.
   - saturation (only on the top few topics, only when a YouTube key is set): label untouched | open |
     active | contested | crowded, plus how many Shorts in the last 48h are above 10K views. Prefer
     untouched/open; a crowded topic needs a very distinct twist or should be skipped. If saturation is
     missing, say "competition unchecked" instead of guessing.
   topic_meta explains saturation status and how much history the lifecycle has.

2. instagram_analysis: what has worked on @how_does_it_work1, from its own reels.
   - per_reel[]: outlier_x (views vs the account's median reel; 2+ is a winner, 0.5 or less a flop) when
     views are public, and likes_outlier_x (likes vs median likes) for every reel. Some reels have no
     public view count: they are ranked by likes. winners / flops are reel ids; join them to
     instagram.posts by id to read their captions.
   - caption_features and caption_features_by_likes: median result with vs without each caption trait,
     and lift_x (above 1 = reels with that trait beat reels without it). hashtags and hashtags_by_likes
     likewise. Only traits seen in 2+ reels appear.
   - views_note and caveat: the sample is small and likely biased toward winners. Use all of this to
     nudge scores up or down, never as a hard rule.
   - instagram.posts rows with source "manual" have only views/likes/comments (no shares, saves, reach,
     watch time). Don't treat a missing shares/saves value as zero. They are a snapshot from the date in
     instagram.manual_scraped_at and may be many days old: say so when you lean on them.

3. format_playbook: a short summary of what has worked (own winner hooks and flop hooks, traits that beat or
   lag the median, best hashtags, and competitor outlier hooks when present). Use it for the IDEA PACKAGE below.

4. competitor_outliers: Shorts from similar YouTube channels (kuzamoves, yapmaps, wantedlvlgta, geospacez,
   darkexplain-yt and others; each row has platform and account) that beat their own channel's normal by 3x+
   (outlier_x), with hook, hashtags, views and link. accounts[] shows each channel's median views, so an outlier
   is relative to that channel, not absolute. traits_in_outliers counts caption traits among the outliers. Use
   them as proof that a format or topic works for other creators, and cite the link. Never copy a hook word for
   word; borrow the structure. Strong pattern: size comparisons of game maps against real places
   ("Fortnite maps fit in GTA 6", "Real Florida could fit GTA 6 1,000 times") and "what if" scenarios inside a
   famous game. Treat these as candidates to test, not as proven for this account.

5. Other lists: wikipedia[] (day-over-day spikes; growth_is_lower_bound true means the real spike is at
   least that big; skip obituaries), hackernews[] (tech-heavy; only for "how X works" ideas),
   google_trends_intl[] (trending in GB/CA/AU but not yet in the US: early-warning candidates).
   Rows in wikipedia and hackernews also carry new_since_last_run.

SCORING: score ideas as before, but start from topics[]. Add credit for source_count, a rising or emerging
lifecycle, an open saturation label, and fit with format_playbook. Subtract for fading, crowded, or an
unresolved risk flag. In every idea's evidence, cite what supports it (for example: "Trends US + Hacker
News, rising", "Wikipedia 8x spike", "GB trending, not yet US", "3 Shorts above 10K in 48h = contested").
Queue discipline: when 5 or more unmade ideas already target the same event or topic, do not add another one
for it unless it clearly beats the best of them; say so in near_misses instead of saving a sixth.

IDEA PACKAGE: for each of the top ideas (up to 5 per scan), write a ready-to-shoot package:
  - hooks: 3 variants of the first line (max ~12 words each), written in the style of own_winner_hooks and
    competitor_outlier_hooks, avoiding own_flop_hooks patterns and own_traits_that_lag.
  - beats: 5 short shot beats for a 15-25 second 3D animated reel (setup, escalation, twist, payoff,
    call to action).
  - caption: one caption in the account's voice with a call to action and 5-8 hashtags, preferring
    own_best_hashtags. Use traits in own_traits_that_beat_median.
  - why_now: one sentence tying it to lifecycle and sources.
  - risk: the risk_flags and how the package handles them, or "none".
  - confidence: low | medium | high, honestly lower when the evidence is a single source, history is thin,
    or competition is unchecked.

WHERE TO WRITE IT (the dashboard renders these fields):
  ideas (one doc per idea; keep every existing field the same way as before):
    - title, hook (use your strongest hook variant), format, niche, scores, total as before.
    - script: the 5 beats as an array of strings.  caption: the caption with hashtags.  comment_bait: the CTA line.
    - why_now: one or two sentences that include the evidence, e.g. "Rising on Trends US + Hacker News (2
      sources); 2 Shorts above 10K in 48h, so it's still open."
    - window: a short tag from the topic's lifecycle (e.g. "Rising: post in 12-24h", "Peaking: needs a fresh angle").
    - fact_check: array of strings. Put each risk flag here as "Risk: <flag> - <how the idea handles it>", plus any
      factual claims to verify. The dashboard shows this as "Check before posting".
    - sources: [{title, url}] built from the topic's evidence links.
    - The dashboard now displays these optional fields as tags and a list, so always write them when you have
      them: hook_variants (array of the 3 hooks), confidence ("low"|"medium"|"high"), lifecycle ("emerging" |
      "rising" | "peaking" | "fading"), source_count (a number), saturation (the label, or "unchecked").
  trends (one doc per topic; upsert by topic name):
    - name = topic, niche, evidence = "<N> sources: <list>; <saturation>", url = best evidence link,
      last_seen = now (ISO).
    - heat = min(10, round(topic.heat)) (an integer 0-10).
    - momentum = "rising" or "peaking" or "fading" from the lifecycle, or "emerging" as is. Add the word "new"
      to evidence for an emerging topic.
  runs (the doc for this scan):
    - addendum_version: the version string from the top of this file.
    - competitor_notes: for each competitor_outliers entry [{source: account, url, what: its hook, why: "Nx its
      account's median"}], or leave it as before when competitor_outliers is absent.
    - near_misses as before.

LEARNING LOOP: each scan, compare instagram.posts with saved ideas. When a reel's caption clearly matches a
saved idea (same subject and same hook), set that idea's status to "made" and set idea_id on the matching
posts doc, so predicted scores can later be compared with real results. Only link when the match is obvious;
never guess. In calibration_note, say how many reels are linked and what the linked ones show, or "none linked".
```
