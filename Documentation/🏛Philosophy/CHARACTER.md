# Character — AUDIO.Lenses

## What it cares about
It cares about one home for the code. It is a tile, an address and a set of notes.

## Its voice
The description on the tile says what it is and is not:

> EVENT: HARMONIC LENSES — a pointer: this tile opens AUDIO.Sampler, the home of the harmonic lens view and the DeepScan scanner (it opens on #/lenses) on a loaded sample). Nothing is built in this repo.
> — `display.json:7`

The code that it opens speaks like this:

> the contract: a renamed key is a broken tile (test/deeplink.test.mjs).
> — `AUDIO.Sampler/libControl/App/oaDeepLink.js:20`

> WHO USES IT: the AUDIO.* launcher pointers (Mixer, Reverb, TapeDelay,
> — `AUDIO.Sampler/libControl/App/oaDeepLink.js:16`

## Odd choices
- The tile is filed at pipeline stage `10`, group `Scanalyzer`, sub-group `3 · Inspect`. The other pointers use `Pipeline`.
- The tile gives a portal address (`APK:...`), not a relative path into a sibling repository.

## Scars
- A placeholder page lived here until 2026-10-30. It said "Not built here yet" and carried its own copy of the palette. The architecture audit removed it.
- Copies of Sampler components once sat in `src/`. PLAN-3324.01 removed them, because a copy that nothing loads drifts.
