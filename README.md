# Qwen Studio GUI Review Package

Date: 2026-12-22  
Source checkout: `C:\Data\SD` (`master`, HEAD `54878bc`)

This repository contains real GUI review artifacts for the latest Qwen Studio build:

- [GUI_AUDIT.md](GUI_AUDIT.md) — visual/interaction audit with P1–P3 findings, evidence, impact and recommendations.
- [GUI_TEST_REPORT.md](GUI_TEST_REPORT.md) — test environment, data, automated tests, screenshot index, recording notes and security checks.
- [screenshots/](screenshots/) — 15 real 1440×920 screenshots + 1 command-palette search-error evidence screenshot.
- [responsive/](responsive/) — 8 responsive screenshots at 1440×920, 1280×800 and 1040×700.
- [recordings/](recordings/) — real ~4 minute walkthrough recording (`qwen_studio_walkthrough.mp4` / `.webm`).

All artifacts were captured from a real running Studio + isolated FastSD review backend. No mockups or synthetic UI were used. No API tokens, model weights or production results are included.

## Quick links

- Audit: [GUI_AUDIT.md](GUI_AUDIT.md)
- Test report: [GUI_TEST_REPORT.md](GUI_TEST_REPORT.md)
- Screenshots: [screenshots/01_dashboard.png](screenshots/01_dashboard.png) … [screenshots/15_settings.png](screenshots/15_settings.png)
- Walkthrough video: [recordings/qwen_studio_walkthrough.mp4](recordings/qwen_studio_walkthrough.mp4)

## Top findings

1. **P1** — Ctrl+K global search returns 404 through the Studio proxy (`/search` missing from `work/qwen_studio.py` GET whitelist); direct backend `/search` works.
2. **P1** — Dashboard “最近作品” and “最近项目” cards overlap at 1440×920 due to conflicting CSS grid placement.
3. **P1** — Dashboard “摄影企划” card always shows empty state because `_dashboard_sync` reads `photoshoots.get("items")` while `workspace_db.list_photoshoots` returns `photoshoots`.
4. **P2** — Stale result from the previous workspace remains visible in the right-side “成品” panel after switching modes.
5. **P2** — 1440 five-column Generator layout makes the prompt/parameter column too narrow; 1040 responsive header badge is clipped.
6. **P2** — Gallery filter bar is very dense (2–3 rows of controls); secondary metadata typography is often 10–11.5px.
