# AUDIO.Lenses

> 🔬 **Harmonic Lenses & DeepScan** — a Launch Pad pointer. This folder holds a `display.json` and its wiki: no page and no code.
> Its tile opens **AUDIO.Sampler**, the home of the harmonic lens view and the DeepScan scanner.

**Documents**: [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

---

## 🧩 Architectural Role
* **Family**: AUDIO — `PODS/POD.THIN/Softapps/AUDIO/`
* **Launch Pad**: group `Scanalyzer`, sub-group `3 · Inspect`, stage `10` (`display.json`).
* **The tile**: `display.json` says `"app": "APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/lenses"`, a portal address with the Sampler's deep link. `place_app()` in
  `PODS/POD.THIN/WEB.OsApi/SRC/server.py` carries a portal-path `app` onto the tile, and the Launch Pad frames it
  (`OS.projectAppUrl`, `OS/Apps/Project/mount-project-app/`). It is the same pointer form `AUDIO.reader` uses; a folder that
  points at an OS **window** says `"route"` instead (`HARDWARE.Bluetooth`), or has no manifest and is named by the OS
  display's `"launcher"` (`CAPTURE.Extractor`, `HARDWARE.BareMetal`). The Sampler has no OS window, so the page address is the stable
  name for it. The `#/lenses` fragment is one of the Sampler's declared deep links (`exports.json` `bundles.app.deepLinks`, `libControl/App/oaDeepLink.js`, AUDIO.Sampler `d7d879b`), so the tile opens that view.

Until 2026-10-30 this folder carried an `index.html`: a placeholder page ("Not built here yet") with its own copy of the palette tokens and a sibling link `../AUDIO.Sampler/`.
The 2026-10-30 architecture audit replaced it with this pointer. The page is at commit `4ab64d8` (`git show 4ab64d8:index.html`);
restoring it, or building a real page here, is a matter of adding `index.html` and pointing `app` at it.

---

## Change it
* **The tile**: edit `display.json`. The walker reads `name`, `icon`, `description`, `group`, `subGroup`, `stage` and `app`;
  nothing else is written there. Then regenerate the Launch Pad snapshot
  (`python3 PODS/POD.THIN/WEB.OsApi/SRC/build_os_manifests.py`; `--check` reports drift without writing).
* **The harmonic lens view and the DeepScan scanner**: edit `AUDIO.Sampler/libControl/MusicChart/` and run that repo's `./build.sh` (its tests gate the build).
* **Bus, ports, config**: none. Nothing here publishes, subscribes, listens or reads a config file.

## 📦 Where the code is (in AUDIO.Sampler)

The analysis / inspection itself is `AUDIO.Sampler/libControl/MusicChart/`, compiled into `AUDIO.Sampler/dist/app.js` by
`AUDIO.Sampler/build.mjs` from the file lists in `sources.json`:

* `LensesView.jsx` — the six-tab lens view and its exports
* `MusicChartOverlay.jsx` — the overlay the view opens in
* `oaDeepScanner.js` — `oaDeepScanAudio`, the offline scan (key, chroma, loudness, sections, cue points)
* `oaScanMeasure.js` — measurement helpers the scanner calls
* `oaWithoutContainer.js` — the one copy of the file-name-without-extension rule

Tests for that code live in `AUDIO.Sampler/test/` and run with `npm test` (or `node test/<name>.test.mjs`)
from `AUDIO.Sampler/`. Checked 2026-10-30:

* `test/lenses.test.mjs` — 18 cases, 18 pass
* `test/deepscan.test.mjs` — 23 cases, 23 pass
* `test/chroma.test.mjs`, `test/chopper.test.mjs`, `test/padmeta.test.mjs` also load the scanner

The 5 file(s) that used to sit in `src/` were copies of the Sampler's own components. They were removed by PLAN-3324.01
(2026-09-26), because a copy that nothing loads drifts, and a grep then reads it as live.

---

## 🏛 Philosophy
* **One source, no copies.** The code for the harmonic lens view and the DeepScan scanner is kept once, in AUDIO.Sampler. This folder carries no copy of code and no copy of
  the palette, so there is nothing here to drift.
* **A pointer, not a placeholder.** A tile that opens a notice is a dead end; this one opens the app that does the work.
* **Kept by design: two tiles, one app.** The Launch Pad shows this tile where people look for this feature and
  the Sampler's own tile beside it. Both open the one Sampler page, so the duplicate is a name, not a copy.

Detail: [`Documentation/🏛Philosophy/PRINCIPLES.md`](Documentation/%F0%9F%8F%9BPhilosophy/PRINCIPLES.md).

**Remote repository**: https://github.com/LikeDotAudio/APK.softapp.AUDIO.Lenses.git — a submodule of the monorepo.

## 📚 Wiki
Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 1/1 since 2026-11-12 00:15 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
