# AI News Digest

A daily briefing on what's new in AI, committed here every morning by a GitHub Action.
Each day's file has a Claude-written TL;DR plus every headline, grouped by source type.

## Latest
<!-- LATEST:START -->
- [2026-12-11](news/2026/12/2026-12-11.md)
- [2026-12-10](news/2026/12/2026-12-10.md)
- [2026-12-09](news/2026/12/2026-12-09.md)
- [2026-12-08](news/2026/12/2026-12-08.md)
- [2026-12-07](news/2026/12/2026-12-07.md)
- [2026-12-06](news/2026/12/2026-12-06.md)
- [2026-12-05](news/2026/12/2026-12-05.md)
- [2026-12-04](news/2026/12/2026-12-04.md)
- [2026-12-03](news/2026/12/2026-12-03.md)
- [2026-12-02](news/2026/12/2026-12-02.md)
- [2026-11-30](news/2026/11/2026-11-30.md)
- [2026-11-29](news/2026/11/2026-11-29.md)
- [2026-11-28](news/2026/11/2026-11-28.md)
- [2026-11-27](news/2026/11/2026-11-27.md)
<!-- LATEST:END -->

## How It Works
- `.github/workflows/daily-ai-news.yml` runs daily (and on demand from the Actions tab)
- `scripts/fetch_news.py` pulls the feeds in `feeds.yml`, skips anything already seen, and writes `news/YYYY/MM/YYYY-MM-DD.md`
- If the `ANTHROPIC_API_KEY` secret is set, Claude writes the summary at the top; otherwise you get headlines only
- Edit `feeds.yml` to add or drop sources
