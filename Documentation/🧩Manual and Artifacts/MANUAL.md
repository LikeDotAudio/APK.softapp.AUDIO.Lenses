# Harmonic Lenses & DeepScan — user manual

## Purpose
This tile opens the harmonic lens view and the DeepScan scanner of AUDIO.Sampler. The repository holds only the tile. The program is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Get the APK.audio portal or the published site that serves AUDIO.Sampler.
- Web MIDI permission is optional. The pads play by click and touch without it.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

To open the view without the Launch Pad, open this address on the portal:

```
/APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/lenses
```

## How to operate
1. Click the tile `Harmonic Lenses & DeepScan` on the Launch Pad.
2. Drop an audio file on the box, or select one.
3. Read the lens view that opens for the track.

## The screen
![Harmonic Lenses & DeepScan: the page that this tile opens (AUDIO.Sampler at #/lenses)](../%F0%9F%93%B8Shots/AUDIO.Lenses-lenses.png)

- The `LENSES` tab is selected.
- A box asks you to select or drop an audio track.
- The 16 pads of the loaded kit are below the box.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| A message says the browser blocked MIDI | Web MIDI permission is not given | Allow MIDI and click `Retry`, or click `Dismiss` |
| The Sampler opens but the view does not change | The browser holds an old bundle, or the hash has a wrong name | Reload the page and check the hash `#/lenses` |
| The tile is not on the Launch Pad | The application list is old | Run `build_os_manifests.py` |
| No sound | The browser has not started audio | Click in the page once |

## Limits
- This repository has no page, no program and no settings of its own.
- The tile works only where the server also serves AUDIO.Sampler.
- The screenshot shows the demo kit with no broker connected.
