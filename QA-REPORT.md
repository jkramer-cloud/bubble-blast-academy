# Phase 14 QA — v0.14 release candidate

## Checks performed on final build

| Check | Result |
|---|---|
| Initialization and canvas rendering | 774 mode/difficulty/assistance/power configurations passed (65 modes) |
| Advanced math expression evaluation | 14,580 generated expressions evaluated against target values; zero mismatches |
| ELA and science catalog structure | 2,699 clue occurrences across skill pools (not unique clues); no empty groups or identical label/context assigned to conflicting groups within a skill |
| Algebra | Correct and incorrect solution matching passed |
| Power mechanics | 22 targeted checks passed, including charge earning, all 8 powers, opposite-word rule, pause/resume and separate score settings |
| Shot and inspection | Controlled board: actual pointer aiming/inspection without firing, explicit Shoot, connected academic pop and stage clear passed |
| Progression | Campaign, daily rewards, precision exclusion, cosmetic unlocks, simulated reload passed |
| Classroom | Grade presets, allowed modes, pressure, summary totals, CSV download, session exit passed |
| Accessibility | Dynamic reduced motion, mobile width at 390 px, explicit shoot button, keyboard/focus styling |
| Theme files | 6 WebP images verified by Pillow, 1599 × 900, unchanged SHA-256 relative to v0.13; all six loaded as embedded WebP in Chromium |
| JavaScript | No page errors observed during these tests |

The random initial board did not offer an immediate matching trajectory in one regression helper; the separate controlled-board physical shooting test passed. This is not a proof that all randomly generated boards are solvable, nor an exhaustive balance or playthrough test. Catalog checks are structural, not an independent factual/curriculum review. Grade presets are suggested, not standards-certified. Match rates are gameplay outcomes, not academic mastery.

## Remaining checks

Chromium direct file navigation was blocked by the environment (ERR_BLOCKED_BY_ADMINISTRATOR). The browser tests loaded HTML content, with real image assets embedded where necessary; storage was simulated for persistence tests. Verify the extracted package on an actual Chromebook, including offline loading, actual persistent storage, small-screen text and touch interaction, printing and sustained performance. No secure assessment lock, synchronization or teacher server exists. Independent educational content review and classroom playtesting remain outstanding.

No GitHub or PlayForge changes were made. Phase 15 repository packaging and hub integration are separate.
