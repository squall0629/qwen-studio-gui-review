# Qwen Studio GUI Review Package

Date: 2026-12-22  
Source checkout: `C:\Data\SD` (`master`, HEAD `2bab602`)

This repository contains real GUI review artifacts for the latest Qwen Studio build:

- [ROUND2_REPORT.md](ROUND2_REPORT.md) — round-2 fixes (all 3 P1 + P2/P3), light + dark theme screenshots, tests and security recheck.
- [GUI_AUDIT.md](GUI_AUDIT.md) — first-round visual/interaction audit with P1–P3 findings, evidence, impact and recommendations.
- [GUI_TEST_REPORT.md](GUI_TEST_REPORT.md) — first-round test environment, data, automated tests, screenshot index, recording notes and security checks.
- [round2/light/](round2/light/) — round-2 light theme: 16 screenshots + 8 responsive screenshots.
- [round2/dark/](round2/dark/) — round-2 dark theme: 16 screenshots + 8 responsive screenshots.
- [screenshots/](screenshots/) — first-round 15 real 1440×920 screenshots + 1 command-palette search-error evidence screenshot.
- [responsive/](responsive/) — first-round 8 responsive screenshots at 1440×920, 1280×800 and 1040×700.
- [recordings/](recordings/) — real ~4 minute walkthrough recording (`qwen_studio_walkthrough.mp4` / `.webm`).

All artifacts were captured from a real running Studio + isolated FastSD review backend. No mockups or synthetic UI were used. No API tokens, model weights or production results are included.

## Quick links

- Round-2 report (fixes + dark theme): [ROUND2_REPORT.md](ROUND2_REPORT.md)
- Round-2 dark screenshots: [round2/dark/screenshots/01_dashboard.png](round2/dark/screenshots/01_dashboard.png) … [round2/dark/screenshots/16_command_palette_search.png](round2/dark/screenshots/16_command_palette_search.png)
- Round-2 light screenshots: [round2/light/screenshots/01_dashboard.png](round2/light/screenshots/01_dashboard.png) … [round2/light/screenshots/16_command_palette_search.png](round2/light/screenshots/16_command_palette_search.png)
- First-round audit: [GUI_AUDIT.md](GUI_AUDIT.md)
- First-round test report: [GUI_TEST_REPORT.md](GUI_TEST_REPORT.md)
- First-round screenshots: [screenshots/01_dashboard.png](screenshots/01_dashboard.png) … [screenshots/15_settings.png](screenshots/15_settings.png)
- Walkthrough video: [recordings/qwen_studio_walkthrough.mp4](recordings/qwen_studio_walkthrough.mp4)

## Status after round 2

All 3 P1 findings from round 1 are fixed and verified in real UI: Studio `/search` proxy, Dashboard card overlap, Dashboard photoshoots card. P2/P3 items were addressed (cross-workspace result isolation, collapsible context panel, progressive Gallery filters, 12px secondary typography, 1040 layout, compare metadata, dynamic API label, readable activity summaries, consistent context visibility, narrow-column wrapping). An additional command-palette row-clipping issue found during round-2 capture was fixed.

Round-2 verification: `411 passed, 2 warnings`; targeted proxy/dashboard tests `16 passed`; light and dark captures completed with no JS errors; production FastSD remains on `0.0.0.0:8008` with LAN `/health` OK.

## First-round findings (all fixed in round 2)

1. **P1** — Ctrl+K global search returned 404 through the Studio proxy (`/search` missing from `work/qwen_studio.py` GET whitelist); fixed.
2. **P1** — Dashboard “最近作品” and “最近项目” cards overlapped at 1440×920 due to conflicting CSS grid placement; fixed.
3. **P1** — Dashboard “摄影企划” card always showed empty state because `_dashboard_sync` read `photoshoots.get("items")` while `workspace_db.list_photoshoots` returns `photoshoots`; fixed.
4. **P2** — Stale result from the previous workspace remained visible after switching modes; fixed with workspace isolation notice.
5. **P2** — 1440 five-column Generator layout made the prompt/parameter column too narrow; 1040 responsive header badge was clipped; fixed.
6. **P2** — Gallery filter bar was dense; secondary metadata typography was small; compare metadata was clipped; fixed.
