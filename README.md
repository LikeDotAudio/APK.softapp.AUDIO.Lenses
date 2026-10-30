# AUDIO.Lenses

> 🎵 **Harmonic Lenses & DeepScan** — Analysis — the music-chart inspection lenses over a scanned sample. This repo is a **placeholder page**: it registers the app in
> the APK.audio menu and draws an empty viewport. The working code lives once, in `AUDIO.Sampler`.

---

## 🧩 Architectural Role
* **Family**: AUDIO softapp (stub) — `PODS/POD.THIN/Softapps/AUDIO/`
* **Category**: Analysis / inspection
* **Pipeline Stage**: `10` (*Device Under Test*), declared by `"stage": "10"` in `display.json` like the rest of the Scanalyzer group. `place_app()` reads `stage` before `subGroup`, so `"3 · Inspect"` only orders the app inside the group and is no longer read as stage `03` (*Task*).

---

## ⚙️ Repository Overview
This repository is a standalone git repo, registered as a submodule of the APK.audio monorepo at
`PODS/POD.THIN/Softapps/AUDIO/AUDIO.Lenses`. It holds three things:

* `index.html` — `Lenses.Like.Audio — Harmonic Lenses & DeepScan`: a header and an empty `#app-viewport`. No script, no network, no MQTT.
* `display.json` — how the app files itself in the menu (`id` `Lenses`, group `Scanalyzer`,
  subGroup `3 · Inspect`, stage `10`).
* `Documentation/` — these notes.

There is nothing to build, no config file, no port and no test suite in this repo.

---

## 🚀 Usage & Integration
* **Web Portal Entry**: `/repo/PODS/POD.THIN/Softapps/AUDIO/AUDIO.Lenses/index.html` — the URL the OsApi's
  project walker gives it in `OS/system/project-apps.json`, under the name *Harmonic Lenses & DeepScan*.
* **Run it**: open `index.html` in a browser, or through the portal entry above. It draws the header only.
* **Remote Repository**: `https://github.com/LikeDotAudio/APK.softapp.AUDIO.Lenses.git`

## 📦 Where the code is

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

What this repo actually does, and where:

1. **One source, no copies.** `index.html` loads nothing; the component exists once, in
   `AUDIO.Sampler/libControl/MusicChart/`. A copy that nothing loads drifts and then reads as live to a grep —
   the reason given by PLAN-3324.01 when the copies here were deleted.
2. **A folder declares itself.** `display.json` sits beside `index.html`, and that is the whole
   registration: `WEB.OsApi/SRC/server.py` (`walk_project()` → `place_app()`) finds `index.html`,
   takes `name`, `icon` and `description` from the manifest, and files the stage from `stage`
   (falling back to the digits of `subGroup` only when `stage` is absent).
   No code in the OS changes to add or remove this app.
3. **A placeholder says it is a placeholder.** The page draws a title and an empty viewport and
   claims nothing on the bus — no topic is published, no port is opened (`index.html`).
4. **Refusal over fabrication.** The scanner returns `null` for what it could not measure and the view draws an absence as an absence; `lyrics` is always empty because nothing reads speech. Where: the headers of `AUDIO.Sampler/libControl/MusicChart/oaDeepScanner.js` and `LensesView.jsx`. A property of the Sampler's code, not of this repo.

Where the doctrine in `Documentation/🏛Philosophy/Soft Apps/` says otherwise, the code above is what
runs; the differences are listed in `Documentation/🔍Audits/KNOWN_ISSUES.md`.

## Wiki

Principles, architecture and delivery: [Documentation/README.md](Documentation/README.md).

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 2/2 since 2026-10-30 12:51 EDT — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
