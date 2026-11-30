# Changelog

## 2026-11-30

- Updated ALT-Scann8.py: lock FFWD/RWD button size (`width=3`, grid column/row minsize) so stop/play icon toggles do not shift adjacent UI.
- Updated ALT-Scann8.py: Focus View red outline on `draw_capture_frame` (fixed `highlightthickness=3`) around sprocket markers and preview canvas; toggle only `highlightbackground` in `cmd_set_real_time_display()` / `update_real_time_display()`.
- Updated CHANGELOG.md: document Tkinter layout fixes for FFWD/RWD and Focus View frame.

## 2026-11-26

- Updated README.md: document FX-551 DPS branch purpose, upstream 1.20.14 base, and branch-specific behavior.
- Updated ALT-Scann8.py: +DPS version metadata (1.20.14+DPS), maintainer/credits, version highlight for Digital Perforation Sensor.
- Updated ALT-Scann8-Controller.ino: +DPS version metadata (1.1.16+DPS), maintainer/credits, version highlight for FX-551 binary PT.
- Updated CHANGELOG.md: document README and +DPS version metadata commit.
- Updated ALT-Scann8.jpg: DPS branch splash artwork.
- Added ALT-Scann8-DPS.png: README plotter/screenshot reference image.

## 2026-11-22

- Updated ALT-Scann8.py: Frame align UI for FX-551 — removed PT Level and Fine Tune controls, callbacks, and auto-fine-tune from captured frames; always sync controller with CMD_SET_PT_LEVEL 0 (binary threshold).
- Updated ALT-Scann8.py: strip legacy PTLevel/FrameFineTune config keys on load; simulated scan detects perforation at 0/1023; plotter uses FX551_BINARY_PERF_THRESHOLD (512).
- Updated CHANGELOG.md: document Frame align GUI cleanup for digital sensor.

## 2026-11-21

- Updated ALT-Scann8.py: simulated scan plotter uses FX-551 digital square wave (0/1023) instead of analog Simulated_PT_Levels ramp.
- Updated ALT-Scann8-Controller.ino: FX-551 end-of-reel via LastFilmBlockTime, EndOfReelCondition(), and film-before-hole frame detection; RSP_SCAN_ENDED only when AutoStopEnabled.
- Updated ALT-Scann8-Controller.ino: FilmInFilmgate() uses PT_BINARY_FILM/HOLE; remove analog film_detected() variance logic.
- Updated ALT-Scann8.py: honor RSP_SCAN_ENDED only when Auto-stop if No film is enabled.
- Updated ALT-Scann8-Controller.ino: set FX551_HOLE_IS_LOW to false so mirror-behind-film optics map perforation to PT 1023 and solid film to PT 0.
- Updated ALT-Scann8.py: Plotter Area digital step-plot for FX-551 (0/1023), fixed Y scale, Perf./Film labels, hold-time timer for pulse width, continuous scroll only with pause/resume on click; removed sweep/cursor mode.
- Updated ALT-Scann8.py: remove UV brightness UI and CMD_SET_UV_LEVEL; Plotter ON drives manual FX-551 monitor; Plotter Area click toggles scroll only during scan; stop plotter scroll/hold timer when scan ends.
- Updated ALT-Scann8-Controller.ino: clarify manual sensor monitor (Sts_ManualUvLed); gate RSP_REPORT_PLOTTER_INFO to active scan or manual monitor after stop.

## 2026-11-20

- Updated ALT-Scann8.py: accept FX-551 plotter PT values 0–1023 instead of rejecting 1023 via MaxPT*10 check.
- Updated ALT-Scann8-Controller.ino: perforation thresholds and CMD_SET_PT_LEVEL for FX-551 binary 0/1023 scale; removed obsolete analog dynamic PT logic.
- Updated ALT-Scann8-Controller.ino: clarify IsHoleDetected() for FX-551 binary PT signal; removed outdated analog frame-detection comments.

## 2026-11-19

- Updated ALT-Scann8-Controller.ino: switch perforation detection from analog UV/photodiode to digital FX-551.
- Updated ALT-Scann8-Controller.ino: fix FilmInFilmgate for FX-551 digital sensor on rewind/FF guard.