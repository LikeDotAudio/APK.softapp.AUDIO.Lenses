# Development ideas — AUDIO.Lenses

These are directions that the code shows. They are not a plan. Plans live only in the root `roadmap.htm`.

- **A pointer is reversible.** Add an `index.html` here and point `app` at it. Then the feature has its own page. The README says why it has none now: the Sampler builds one bundle and its tests gate that bundle.
- **The deep link is the module boundary.** `OA_DEEP_LINKS` gives each tile a stable name for a view. No panel learns about URLs, because the link code only sends events.
- **The feature itself.** The scanner measures key, chroma, loudness, sections and cue points offline (`oaDeepScanner.js`). The lens view reads those results from a loaded sample.
- **Source of the feature.** `AUDIO.Sampler/libControl/MusicChart/`: `LensesView.jsx`, `MusicChartOverlay.jsx`, `oaDeepScanner.js`, `oaScanMeasure.js`, `oaWithoutContainer.js`.
