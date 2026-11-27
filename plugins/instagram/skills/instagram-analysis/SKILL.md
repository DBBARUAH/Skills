---
name: instagram-analysis
description: Analyse an Instagram account's performance and turn it into a concrete content plan. Use when the user asks to analyse, audit, or review their Instagram, asks what content works best, when to post, why reach dropped, or how to grow or get more clients from Instagram.
---

# Instagram Analysis

Turn real account data into a short, decisive report. Never invent numbers.

## 1. Get the data (pick the first that's available)

1. **Graph API** (Business/Creator account, token in `.env`), via the `instagram` skill:
   ```bash
   set -a && source .env && set +a
   python3 <instagram-skill-dir>/scripts/ig_api.py export_recent --limit 50 --out ig_export.json
   python3 <instagram-skill-dir>/scripts/ig_api.py get_account_insights --period days_28
   ```
2. **Instagram data export** the user uploads (Settings → Accounts Center → Your information and permissions → Download your information → JSON). Read posts/reels from `your_instagram_activity/content/` and any `insights` folders present.
3. **Screenshots or CSV** of Insights. Transcribe into a table first and confirm with the user.

Also ask (or read `data/account.md` if it exists) for: niche, goal (reach / followers / client inquiries / sales), target audience, location.

Never print or commit tokens. Keep exports out of git (add to `.gitignore`).

## 2. Compute

Per post, with `followers` = current follower count:
- **Engagement rate** = total_interactions ÷ reach (fall back to (likes+comments+saved+shares) ÷ reach)
- **Save rate** = saved ÷ reach, **Share rate** = shares ÷ reach (strongest signals of value and of reach growth)
- **Reach ratio** = reach ÷ followers (above 1 means it reached non-followers)

Then group by: format (Reel / carousel / image), topic or theme (infer from caption), weekday and hour posted, caption length, hook style (first line). Use medians, not means, and note small sample sizes (< 5 posts in a group = "weak signal").

## 3. Report (keep it to one screen)

1. **Snapshot**: followers, posts analysed, date range, median reach, median engagement rate.
2. **Top 3 and bottom 3 posts**: link, the metric that stands out, and *why* (hook, subject, format, timing). Label reasons as inferences.
3. **What works**: 3–5 patterns backed by numbers ("Reels showing a location reveal from altitude: 2.4× median reach, n=6").
4. **What to stop or change**: 2–3 items.
5. **Best posting windows**: only if there are enough posts per slot; otherwise say so.
6. **Next 2 weeks**: a concrete plan (post type, topic, hook, day) that doubles down on the winners, plus one experiment.
7. **Goal check**: for business goals (e.g. getting booked), assess bio, link, highlights, and call to action against that goal.

## Rules
- Cite only numbers from the data. Say "not available" rather than guess.
- Recommend; don't just list options.
- Benchmarks are context, not targets; prefer comparing the account against its own median.
- Never publish, comment, or DM as part of an analysis.
