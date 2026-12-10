# French Ridge of Medina – Interactive Lot Map

This repository hosts the interactive lot map for the **French Ridge of Medina** development. It is published with GitHub Pages and embedded in the public website, [frenchridgeofmedina.com](https://frenchridgeofmedina.com) (built on Wix).

- **Live map:** https://rachel-contracting.github.io/French-Ridge-of-Medina/GeoMap
- **Hosting:** GitHub Pages (served directly from this repository)

## How it is used

The Wix site does not contain the map itself. Instead, a Wix embed element (an HTML iframe) points to the GitHub Pages URL above. When a visitor opens the map page on frenchridgeofmedina.com, the iframe loads `GeoMap.html` from this repository.

```
frenchridgeofmedina.com (Wix)
        └── iframe → https://rachel-contracting.github.io/French-Ridge-of-Medina/GeoMap
                          └── GeoMap.html (reads lots.geojson + lots.json)
```

Because the site is served straight from this repository, **any change pushed to the `main` branch goes live on the website** after GitHub Pages rebuilds (usually within two minutes).

## Repository contents

| File | Purpose |
|------|---------|
| `GeoMap.html` | The map page. This is the page that is embedded in Wix. Contains the HTML, styling, and JavaScript that render the map. |
| `lots.geojson` | Geographic (GeoJSON) outlines of the individual lots, used to draw the lots on the map. This is the static geometry and doesn't change. |
| `lots.json` | Lot data (such as per-lot details/status) that is displayed on the map. **This file is updated automatically – see below.** |
| `Plat.png` | Image of the plat / site plan. Reference artwork for the development. |

## What the code does

`GeoMap.html` is a self-contained page that draws the French Ridge lots as an interactive map. It loads the lot geometry from `lots.geojson` and the lot information from `lots.json`, and combines them so each lot on the map reflects its current data. Visitors can view and interact with the lots directly on the map.

## How the data is updated

`lots.json` is **not edited by hand**. It is maintained by an automated process:

1. A lot's record changes in **Smartsheet**.
2. A **Power Automate** flow is triggered by that Smartsheet change.
3. The flow automatically updates `lots.json` in this repository (creating a commit).
4. GitHub Pages republishes, and the embedded map shows the new data.

The same Power Automate flow also updates the CMS on the Wix site. That is outside the scope of this repository.

### Things to be aware of

- **Do not manually edit `lots.json`** unless necessary. Manual edits will be overwritten by the next automated run, and malformed JSON can break the map.
- If you must edit it manually, keep the existing structure and field names exactly as `GeoMap.html` expects them.
- Commits to `lots.json` made by the automation are expected; frequent commits are normal.
- Changing the file names, or the URL of the Pages site, will break the Wix iframe and the Power Automate flow. Update both if anything is renamed.
- `lots.geojson` only needs to change if lot boundaries change (e.g. replatting).