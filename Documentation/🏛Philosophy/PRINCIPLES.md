# Principles — AUDIO.Lenses

What this placeholder keeps, each with the file that keeps it. The softapp rules are the root's
([Soft Apps](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Soft%20Apps/readme.Soft%20Apps.md), [golden rule](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Soft%20Apps/goldenrule.md),
[Refusal over fabrication](../../../../../../../Documentation/%F0%9F%8F%9BPhilosophy/Doctrine/readme.Refusal%20over%20fabrication.md)); cited, not copied.

| Principle | Kept by |
|---|---|
| **One source, no copies.** The lens component exists once, in `AUDIO.Sampler/libControl/MusicChart/`; the five copies that sat in `src/` were deleted (PLAN-3324.01). | this repo holds no script (`index.html`) |
| **A folder declares itself.** `display.json` beside `index.html` is the whole registration; the OsApi walker files it. | `display.json`; `walk_project()` / `place_app()` in `PODS/POD.THIN/WEB.OsApi/SRC/server.py` |
| **A stage is declared, not inferred.** `"stage": "10"` places it with the Scanalyzer group; `subGroup` only orders it inside the group. | `display.json` (`place_app()` reads `stage` before `subGroup`) |
| **A placeholder says it is a placeholder.** Title and empty viewport; no topic, no port. | `index.html` |
| **Refusal over fabrication** — a property of the Sampler's scanner (`null` for what it could not measure), not of this repo. | headers of `AUDIO.Sampler/libControl/MusicChart/oaDeepScanner.js`, `LensesView.jsx` |

## Where it breaks a rule

- **Colours are inline literals** (`#1e1e1e`, `#fff`, `#333`, `#888` in `index.html`), against the two-tier
  token rule; the page ignores a theme change.
- **A dead stylesheet link**: `../../APK:FrontEnd/styles/apkos.css` resolves under `Softapps/` and 404s.
- **The manifest promises more than the page.** `description` describes the Sampler's component; `topic`,
  `kind`, `class`, `app`, `autostart` are read by nothing. Details: [KNOWN_ISSUES.md](../%F0%9F%94%8DAudits/KNOWN_ISSUES.md).
