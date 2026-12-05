<div align="center">
<h1>Warframe Tracker</h1>
<p><strong>Single-player utility for warframe tracker</strong></p>
<p>Relic inventory, Prime checklists, farming math and resource goals as you play.</p>

<a href="https://radiusnyudecoder.github.io/warframe-tracker/#download"><img src="https://img.shields.io/badge/get-the%20build-607527?style=flat-square" alt="Get the build"></a>
<a href="https://radiusnyudecoder.github.io/warframe-tracker/"><img src="https://img.shields.io/badge/landing-page-607527?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-607527?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-607527?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://radiusnyudecoder.github.io/warframe-tracker/"><img src="assets/hero.svg" alt="Warframe Tracker panel preview" width="920"></a>
</div>

## Why it stays small

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Readable state.** Every toggle shows its current value without a second window.
- **Local data.** Entries never leave the machine.
- **Reversible.** Any change can be undone before the next launch.

## Overview

Warframe Tracker is built around one job: **warframe tracker**. It is a small Windows utility for offline and single-player use, with local files, no telemetry and no background service. The interface stays compact, the settings are readable, and every feature below exists so you can spend less time tuning and more time playing.

## Inside the panel

| Feature | What it does |
|---|---|
| **Relic inventory by era and refinement** | Enter each relic by era and refinement, and the inventory shows which Prime parts sit inside it. Sorting by vault status keeps older relics from being forgotten. |
| **Prime part checklist per set** | A checklist per Prime frame and weapon splits into blueprint, chassis, neuroptics and systems, with a bar that fills as parts arrive and marks sets that are complete. |
| **Farming calculator for drop chances** | Choose a target part, and the calculator divides its drop chance by expected runs and relics opened, so you see how many radiant shares a farm actually needs. |
| **Resource planner against blueprint costs** | Set goals for alloy plate, argon crystals, orokin cells and other materials, and the planner subtracts what you already hold from the total a blueprint demands. |
| **Rotation timer for reward tables** | Rotation timers cover survival, defence and interception, counting down each A, B and C window and warning a minute before the reward table flips. |
| **Progress snapshot between sessions** | A saved snapshot records relic counts, missing Prime parts and open resource goals, so the next session starts from the same state instead of a fresh spreadsheet. |

## First run

1. **Add your relics.** Type or paste the relics you own, set each refinement level, and the inventory links them to the Prime parts they can drop.
2. **Mark what you need.** Open a Prime set, tick the parts already built, and the checklist highlights the remaining blueprints with the relics that carry them.
3. **Plan the farm.** Send a missing part to the farming calculator, compare run counts across relics, and set the resource goals the finished blueprint will consume.

The panel does not need to stay open: values are stored as you set them and reloaded the next time.

## Release channel

Downloads come from the project page: [https://radiusnyudecoder.github.io/warframe-tracker/](https://radiusnyudecoder.github.io/warframe-tracker/). Pick the build, keep the file, unzip to a folder you control. The link tracks version 1.0.0.

Launch normally first. If the settings folder is read-only, close the app, run it as administrator once, and let it create the folder.

## What has to be there

| Item | Detail |
|---|---|
| Platform | Windows desktop, 10 and 11 |
| Storage | A few hundred megabytes for the build and saved entries |
| Setup | Single archive |

## Usage notes

- A companion for planning only: it reads nothing from the game and writes nothing into it, so all values are entered by you.
- Drop chances change with updates; check the numbers against the current in-game codex before relying on a run estimate.
- Trading Prime parts follows Digital Extremes' terms and the in-game trading rules; this tool does not arrange or price trades.
- Keep goals personal: no automation, no unattended play, and no promises about how any account or anti-helper system will behave.
- Your relic counts and checklists stay in a local save you control, so export or copy it before a large update reshuffles drop tables.

Use it in offline and single-player modes only. The tool has no path to other players, no server access and no way to skip ownership checks.

## Notes and answers

<details>
<summary>Does the warframe tracker read my account or inventory?</summary>

No. Every relic, Prime part and resource value is entered by hand or imported from a list you paste in, and nothing is read from the game client. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>How does the farming calculator estimate run counts?</summary>

It divides 100 by the drop chance of the part you selected, then adjusts for the number of relics you can open per run and your refinement level. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Can I track multiple Prime sets at once?</summary>

Yes. Each Prime frame and weapon keeps its own checklist, and the overview ranks every open set by how many parts are still missing, so the cheapest set to finish appears first.
</details>
<details>
<summary>What do the rotation timers cover?</summary>

Survival, defence, interception and excavation rotations each get a countdown you can start, pause and reset, with the reward tier for every A, B and C window shown. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Does it sync with Warframe updates automatically?</summary>

No automatic sync. Drop tables are entered or edited by hand, and the snapshot keeps your previous values until you replace them after a patch. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>Is this a replacement for the wiki or a spreadsheet?</summary>

It replaces the bookkeeping, not the reference material. Keep the wiki open for mechanics, and use the tracker for what you own, what you need and how many runs remain.
</details>

## Legal note

Nobody from the game side runs this project. It names titles only to be findable; the marks stay with their owners. The tool is meant for local play, and your saves are worth backing up.

<sub>Warframe Tracker 1.0.0, 2026, MIT</sub>
