# LinkedIn Weekly Watchlist

A Codex skill that turns selected LinkedIn posts into a Google Sheets watchlist. It captures the post's takeaway, an idea to write about or test, and standout comment discussions with a suggested contribution.

## Use the skill

Open this repository in Codex and invoke `$linkedin-weekly-watchlist` with a Google Sheet. To use it in another repository, copy the [skill folder](.agents/skills/linkedin-weekly-watchlist) into that repository's `.agents/skills/` directory.

You decide which posts to include. The skill can follow the authors in your Sheet, narrow the selection by topic, keyword, post type, or date, or review the exact links you provide.

- “Use $linkedin-weekly-watchlist to refresh the last two completed weeks in this Sheet. Include original research and practical examples about customer retention.”
- “Use $linkedin-weekly-watchlist to summarize just these LinkedIn post links and flag any comments worth joining.”
- “Use $linkedin-weekly-watchlist to refresh this Sheet every Monday at 9 a.m. in my timezone.”

Provide the Sheet link and any browser profile restrictions in your task. The skill uses an authorized LinkedIn session when available and can check public sources when access is limited. It adds suggested replies to the Sheet for your review.

[Read the skill instructions](.agents/skills/linkedin-weekly-watchlist/SKILL.md).
