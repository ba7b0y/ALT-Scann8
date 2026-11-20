# Changelog

## 2026-11-20

- Updated ALT-Scann8.py: accept FX-551 plotter PT values 0–1023 instead of rejecting 1023 via MaxPT*10 check.
- Updated .gitignore: ignore `.cursor/` IDE local files.

## 2026-11-19

- Updated ALT-Scann8-Controller.ino and .gitignore: switch perforation detection from analog UV/photodiode to digital FX-551.
- Added dependencies in requirements.txt.
- Updated ALT-Scann8-Controller.ino: fix FilmInFilmgate for FX-551 digital sensor on rewind/FF guard.