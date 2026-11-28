# ALT-Scann8 — FX-551 Digital Perforation Sensor (DPS) branch

ALT-Scann8 is an enhanced user interface and controller for the [T-Scann 8](http://tscann8.torulf.com/index.html) Super 8/Regular 8 film scanner by Torulf Holmström, designed for Raspberry Pi OS.

This repository is a **custom branch** of [ALT-Scann8](https://github.com/jareff-g/ALT-Scann8), adapted for **digital perforation detection** with a sensor such as the **FX-551** instead of the upstream analog UV/photodiode approach.

**Upstream base:** UI version **1.20.14**.  
**License:** [MIT License](LICENSE) — Copyright Juan Remirez de Esparza (original ALT-Scann8). This branch keeps the same license; see **Attributions** below.

## What this branch does

- **Binary PT signal:** The controller and plotter use the **0–1023** scale. In normal operation, **low level (~0) means film** and **high level (~1023) means perforation**, as configured for FX-551 in `ALT-Scann8-Controller.ino`.
- **Frames and transport:** In the default **PFD** (Phototransistor Frame Detection) mode, the Arduino still uses the PT signal for frame detection; logic is digital level based, not analog variance.
- **Plotter (manual monitoring and while scanning):**
  - **Plotter Area** shows a **digital step trace** (0/1023) with *Perf.* (top) and *Film* (bottom) labels.
  - **While scanning (PFD):** values from the controller update the plotter when scrolling is active; a click in the plotter area **pauses/resumes** scrolling.
  - **When not scanning:** in expert mode, **Plotter ON** starts **manual FX-551 readout** and enables plotter scrolling; **Plotter OFF** stops it.
  - **Simulated run (`-s`):** no I2C to the Arduino; the plotter is fed a **simulated square wave** (film/perf segments) for development and testing.
- **Frame align / PT level in the UI:** Legacy analog PT Level and Fine Tune controls are removed; the UI syncs the controller with a **binary threshold**.

<a href="ALT-Scann8-DPS.png" target="_blank" rel="noopener noreferrer">
  <img src="ALT-Scann8-DPS.png" alt="Beskrivning av bilden" width="400" />
</a>


Always use **this branch of both the UI and Controller** together—they are not compatible with original T-Scann 8 software or upstream ALT-Scann8 without the FX-551 adaptations.

## HOWTO
To use the DPS on your T-Scann 8, you need a completely new FilmGate:
https://www.printables.com/model/1870315-t-scann8-filmgate-fiber-optic-sensor
Updated 2026-11-28: Changed to a mirror as a reflector.

## Community and upstream

- [Discord](https://discord.gg/r2UGkH7qg2)
- [ALT-Scann8 Wiki](https://github.com/jareff-g/ALT-Scann8/wiki)

This README documents **branch-specific** changes; the full ALT-Scann8 1.20 feature set is described in upstream documentation and the wiki.

## Attributions

### ALT-Scann8 and T-Scann 8

- **ALT-Scann8:** Juan Remirez de Esparza, [MIT License](LICENSE).
- **T-Scann 8 UI (original):** Torulf Holmström, T-Scann8-UserInterface v2.1 ([CC BY-NC 4.0](http://creativecommons.org/licenses/by-nc/4.0/)).
- **Arduino control (original):** Torulf Holmström, Arduino to Card Control T-Scann 8 v1.61; further developed in the controller sources in this repository.