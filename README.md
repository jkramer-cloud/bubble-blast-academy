# Bubble Blast Academy v1.0 — Phase 15 release

Extract the entire ZIP into one folder and open `index.html` in a browser. Keep `assets/themes/` beside `index.html`. No network access is required for gameplay; the Back to PlayForge link opens the online hub.

## Player journey

- All 65 existing modes remain available in free play. The optional 16-mission campaign covers Classic, Math, ELA and Science. Campaign and daily missions begin a new board at Standard difficulty with color hints off; precision-assisted shots do not qualify for academic mission progress. Reference guides remain allowed.
- Normal successful matches earn 8 XP (12 for academic matches without color or precision assistance). Each level requires 100 XP. Campaign missions award 40 bonus XP once; the daily challenge awards 50 once per local calendar date. Daily challenges rotate among the 64 academic skills and use freshly randomized boards, not identical daily layouts.
- The player journey includes 16 achievements, normal shot/match counts for every skill, 5 launcher color designs and 7 backgrounds (including the original). The original and underwater backgrounds start unlocked; other backgrounds unlock at levels 2–6. A previously selected Phase 11 theme is grandfathered in when migrating browser settings. Launchers are cosmetic.
- Special shots do not grant XP or count as normal matches. Power use and stage clearing can earn separate achievements. Counts describe observed practice, not formal academic mastery.
- Progress is stored locally where browser storage works. This build has no accounts, no synchronization and no leaderboard server. File-based browser storage behavior can vary. Clearing browser data can erase progress; local records are editable and not appropriate for high-stakes grading.

## Classroom practice (Phase 13)

Open **Classroom practice** above the board. Select a suggested grade 5–12 preset or individual skills from all 65 modes, choose board difficulty, color hints, power-ups and incoming-row pressure, then start a new practice session. Presets are illustrative, not verified standards alignment; high school presets reuse available introductory material. The selected modes and settings are enforced by normal in-game controls until the session ends, but students can change or exit them. Campaign and daily challenges are unavailable during a classroom session. Free play remains unchanged. Classroom high scores are separated from free-play records and by pressure setting; normal matching still earns journey XP.

The optional no-incoming-rows setting does not remove the danger line. Freeze is unavailable in that setting. The session tracks per-skill game starts, resolved normal shots, successful matches, independent academic matches, resolved special shots, power charges used and stages cleared. Match rate is successful matches divided by resolved normal shots; it is a gameplay metric, not academic accuracy or mastery. Board-active time is approximate and includes time spent thinking while the board is active. No student names or accounts are requested. Session reports are held in memory only: download the CSV or use Print summary before refreshing, closing or starting another session. No data is transmitted to a teacher or server. Print output depends on the browser.

## QA and limitations

Chromium loaded-content tests passed 774 combinations of mode, difficulty, color assistance and power settings, targeted progression hook tests, one-time campaign/daily rewards, precision exclusion, simulated storage reload, theme asset loading, launcher selection and mobile dialog width. Direct browser navigation was blocked by the test environment; actual local-file loading, persistent browser storage and Chromebook device performance remain unverified. Phase 13 targeted checks passed for all eight grade presets, empty selection handling, selected skill and settings enforcement, no-row pressure, multiple-skill summary totals, CSV download, ending a session, pause/resume and mobile document width. No JavaScript errors were detected in these checks. Physical printing and actual Chromebook operation remain unverified. Previous educational content was not independently re-reviewed in this phase.

This package is a cumulative standalone release prepared for manual GitHub Pages deployment. No GitHub or PlayForge changes were made.

## Phase 14 refinements

- Aim only allows tapping/clicking to aim and inspect without launching; use the explicit Shoot button to fire. This is optional and off by default. The keyboard controls are unchanged. An outline identifies the inspected bubble in aim-only mode.
- Loaded and inspected academic clues appear directly under the board; basic arithmetic now also supports full expression inspection.
- Improved focus outlines and touch controls, dynamic reduced-motion handling (including suppressing score floats), validation of stored high scores, and a browser-dependent unsaved classroom-report warning on navigation. The warning does not save the report; export CSV before leaving.
- All six original WebP backgrounds are byte-for-byte unchanged. No academic modes, progression rewards, power mechanics, or classroom presets were intentionally removed.

See `QA-REPORT.md` for this phase's actual verification and outstanding device checks.

## Release and deployment (Phase 15)

Repository: `bubble-blast-academy`. Upload the extracted files to the repository root, with `index.html`, `README.md`, `QA-REPORT.md` and `assets/` at the same level. Enable GitHub Pages from the `main` branch and `/ (root)`. Intended address: https://jkramer-cloud.github.io/bubble-blast-academy/. The game links back to https://jkramer-cloud.github.io/.

The two promotional WebP images are in `assets/promo/`. They are separate from the six gameplay themes and are not required at runtime. Phase 15 changes only release labeling, documentation and promotional art; the Phase 14 gameplay code and theme files are otherwise unchanged. See QA-REPORT.md for remaining verification limitations.
