# NORDWAY Digital tools

Seven browser tools from *Digital tools* (MULTI-DIGITAL TOOLS), restyled to the NORDWAY identity, plus the brand library. The UX of each tool is unchanged.

| N° | Folder | Origin |
|----|--------|--------|
| 01 | `image-matrice/` | tools_Matrice_images_002 |
| 02 | `cairn-generator/` | tools_kinetic_v2_000 |
| 03 | `gradient-body/` | tools_gradient_body_001 |
| 04 | `mockup/` | tools_mockup_smartphone_000 |
| 05 | `card-ring/` | tools_DA_cercle_002 |
| 06 | `type-flyer/` | tools_flyer_001 (Flat in black and white only, Metal plate; no Skin or Gloss) |
| 07 | `technical-draw/` | tools_technical_draw_000 (Network and Flow, plus a new Radar drawing driven by a real weather simulation (shallow-water model with rain); Paper / Ink, square labels; not on the seal, list only) |
| LIB | `brand-assets/` | new: library of the files in `ASSETS/` |
| LIB | `logo-charter/` | tools_charte_logo_000 (captions in Helvetica Neue, paper #F4F4F4) |

`index.html` at the root is the entry point: the seal works as the navigation (six points, the first six tools; Technical draw is in the list only). The library (Brand assets, Logo charter) is in the list (no top bar on the home page).

## Run

Some tools load files with `fetch` (Image matrice: brand images and Mont Blanc terrain), so serve the folder:

```
python -m http.server 8000
```

then open http://localhost:8000/.

## Shared files

- `ui/nordway.css`, `ui/nordway.js`: the tools' interface (from `ui_001`, same selectors). Paper / Ink, square controls, 2 px and 1 px rules, Nord Pro + Helvetica Neue Regular, the Signal green only on the export point, keyboard focus and the hand skeleton.
- `ui/site.css`: the scrolling pages (home, Brand assets).
- `ui/wordmark*.png`, `ui/sceau*.png`, `ui/favicon.png`: rendered from `ASSETS/LOGO/svg/` (LOGO_TYPO, LOGO_TYPO_SMALL for the seal, LOGO_TYPO_BIG for the favicon); redo them when the logos change.
- `fonts/`: `Nord_pro_regular` (= MingLiU Prop), `Nord_pro_mono` (= MingLiU-01), `Nord_pro_SemiBold`, `HelveticaNeueLTStd-Roman` (Helvetica Neue Regular, interface and data).
- `apercu/`: 4:5 previews used by the home page.

## Adding brand files

Put the file in the matching `ASSETS/` folder, then:

```
cd brand-assets
python build_assets.py
```

Sub-folders are read too (`LOGO/svg/`); SVG files are shown as they are, without a web copy. This rewrites the web copies (`web/`, `thumb/`), the manifest `assets.js` and `image-matrice/brand-images.json` (the **Brand images** button). The originals in `ASSETS/` are never changed.
