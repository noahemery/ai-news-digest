# AI News Digest

A daily briefing on what's new in AI, committed here every morning by a GitHub Action.
Each day's file has a Claude-written TL;DR plus every headline, grouped by source type.

## Latest
<!-- LATEST:START -->
- [2026-12-19](news/2026/12/2026-12-19.md)
- [2026-12-19-2031](news/2026/12/2026-12-19-2031.md)
- [2026-12-18](news/2026/12/2026-12-18.md)
- [2026-12-17](news/2026/12/2026-12-17.md)
- [2026-12-16](news/2026/12/2026-12-16.md)
- [2026-12-16-1517](news/2026/12/2026-12-16-1517.md)
- [2026-12-15](news/2026/12/2026-12-15.md)
- [2026-12-13](news/2026/12/2026-12-13.md)
- [2026-12-12](news/2026/12/2026-12-12.md)
- [2026-12-11](news/2026/12/2026-12-11.md)
- [2026-12-10](news/2026/12/2026-12-10.md)
- [2026-12-09](news/2026/12/2026-12-09.md)
- [2026-12-08](news/2026/12/2026-12-08.md)
- [2026-12-07](news/2026/12/2026-12-07.md)
<!-- LATEST:END -->

## How It Works
- `.github/workflows/daily-ai-news.yml` runs daily (and on demand from the Actions tab)
- `scripts/fetch_news.py` pulls the feeds in `feeds.yml`, skips anything already seen, and writes `news/YYYY/MM/YYYY-MM-DD.md`
- If the `ANTHROPIC_API_KEY` secret is set, Claude writes the summary at the top; otherwise you get headlines only
- Edit `feeds.yml` to add or drop sources
