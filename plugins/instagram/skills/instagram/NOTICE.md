# Attribution

Adapted from [moboutrig/instagram-claude-skill](https://github.com/moboutrig/instagram-claude-skill)
(commit of 2026-02-24), which its README declares MIT-licensed.

Changes in this copy:
- Replaced default insight metrics retired by Meta in 2025 (`impressions`, `engagement`)
  with current ones (`views`, `reach`, `likes`, `comments`, `saved`, `shares`, `total_interactions`).
- Account insights now send `metric_type=total_value`, required by the current API.
- Sends the token in the Authorization header as well as the query string (GET on graph.instagram.com needs the query string).
- Added `export_recent` to pull the last N posts with per-post insights into one JSON file.
