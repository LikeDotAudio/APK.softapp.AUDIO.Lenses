# Architecture — AUDIO.Lenses

## Use it

Open it from the APK.audio menu (*Harmonic Lenses & DeepScan*, group Scanalyzer), or open `index.html` in a
browser. It draws a header over an empty viewport. The working lens view is `AUDIO.Sampler`'s `LensesView`,
reached from the Sampler.

## How it works

**The page.** `index.html` is static HTML with inline styles: a header (`🔬` and the app's name) over an
empty `<main id="app-viewport">`. It has no `<script>`, so it neither subscribes nor publishes on the bus,
opens no port and reads no config.

**The manifest.** `display.json` is read by the OsApi's project walker
(`PODS/POD.THIN/WEB.OsApi/SRC/server.py`, `walk_project()` / `place_app()`), which writes the result to
`PODS/POD.THIN/OS/system/project-apps.json`. Of its keys, `name`, `icon`, `description`, `stage` (`10`),
`subGroup` (only the stage fallback, here an ordering label) and `group` (for the role default) are read.
`id`, `kind`, `class`, `app`, `autostart` and `topic` (`APK.audio/Gui/Display/Lenses`) are inert in this tree;
nothing publishes on that topic.

**The real component.** `AUDIO.Sampler/libControl/MusicChart/` (`LensesView.jsx`, `MusicChartOverlay.jsx`,
`oaDeepScanner.js`, `oaScanMeasure.js`, `oaWithoutContainer.js`), compiled into `AUDIO.Sampler/dist/app.js` by
`AUDIO.Sampler/build.mjs`; its tests are `AUDIO.Sampler/test/lenses.test.mjs` and `deepscan.test.mjs`.

| File | What |
|---|---|
| `index.html` | the placeholder page |
| `display.json` | the menu registration |
| `README.md` | the front door |
| `Documentation/` | this wiki |
