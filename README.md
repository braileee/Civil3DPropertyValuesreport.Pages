# Spark Properties Report - Pages

Static GitHub Pages site for **Spark Properties Report**, a free app for AutoCAD and Civil 3D 2022 to 2027. The source code is in [braileee/Civil3DPropertyValuesReport](https://github.com/braileee/Civil3DPropertyValuesReport). No build step, no external resources.

Published at <https://braileee.github.io/Civil3DPropertyValuesreport.Pages/>

| URL | File | Origin |
|---|---|---|
| `/` | `index.html` | written by hand |
| `/help/` | `help/index.html` | generated from `docs/help/index.html` of the app |
| `/privacy-policy.html` | `privacy-policy.html` (and `help/privacy-policy.html`) | generated from `docs/help/privacy-policy.html` |

The help and privacy policy buttons of the app, the bundle manifest and the Autodesk App Store form use these addresses: do not rename the pages or the repository.

## Enable GitHub Pages

Settings > Pages > *Build and deployment* > Source: *Deploy from a branch* > Branch `main`, folder `/ (root)`.

## Update

In the checkout of the app, after a change of `docs/help`, the icon or `store/screenshots`:

```bash
python tools/sync-pages.py ../Civil3DPropertyValuesreport.Pages --screenshots
```

Then here:

```bash
python tools/check-links.py
```

Commit and push. `index.html`, `404.html` and `assets/site.css` are written by hand.
