# Vyro Charts release notes

The newest version is at the top. The module files are attached to each [release](https://github.com/42applab/vyro-charts/releases).

## 2.1.0 - 2026-11-30

Files: `Vyro-Charts-2.1.0-ignition-8.1.modl` for Ignition 8.1 (tested on 8.1.55), `Vyro-Charts-2.1.0-ignition-8.3.modl` for Ignition 8.3 (tested on 8.3.10).

### New

- **Updates on the settings page.** About once a day the Gateway asks GitHub whether a newer Vyro Charts is out, and the settings page (8.1: Config → Vyro Charts → Settings; 8.3: Platform → Vyro Charts → Settings) shows the new version, what changed and a download link. **Check now** asks at once. Nothing about your Gateway is sent.
- **Install now on Ignition 8.1.** One click downloads the new version, checks its checksum and 42 App Lab signature, and installs it while the Gateway runs, with no restart. Ignition 8.3 applies module updates only at a Gateway start, so there you download the file, upload it on the Modules page and restart when it suits you.

### Changed

- **Vyro Charts collects no data.** The optional usage sharing of 2.0.0, its settings and the Designer question about it are removed. The settings page now has one setting, **Check for updates**, which can be switched off there or for good with `-Dvyro.updatecheck=false`.

### Upgrade notes

- **From 2.0.0:** the license text changed (the usage sharing section is gone), so Ignition asks you to accept it once when you upgrade.
- On Ignition 8.3, restart the Gateway after installing.

## 2.0.0 - 2026-11-29

Files: `Vyro-Charts-2.0.0-ignition-8.1.modl` for Ignition 8.1 (tested on 8.1.55), `Vyro-Charts-2.0.0-ignition-8.3.modl` for Ignition 8.3 (tested on 8.3.10).

The first public release, now called **Vyro Charts**, free to use under the MIT License and published by 42 App Lab.

### New

- **The Vyro look**: set `look.preset` to `vyro` and a chart gets smooth lines with a gradient fill, rounded bars and rings, a quiet grid, round legend markers and a soft tooltip, with colors from your theme. Anything you set on the chart still wins. A new palette entry, **Vyro Look**, has it switched on.
- **Smooth live charts**: the new `scroll` property moves a window over your data in the browser at an even speed, so live lines glide right to left instead of jumping.
- **Vyro light and dark themes** for the whole session: every Perspective component gets rounder corners, soft cards, pill buttons and thin scrollbars that only show on hover.
- **Charts follow the theme**: text, grid lines, font and palette come from the session theme, chart by chart, and `var(--token)` colors work in data as well as options.
- **Ignition datasets with a date column get a time axis by themselves.**
- **Annotations**: draw alarm limits and setpoints as lines, ranges as shaded boxes, and labels on any chart with an x and y axis.
- **Zoom and pan**: operators zoom into a trend with the wheel, a pinch or a dragged box and pan by dragging. A new `zoomHandler` event reports the visible range, so a view can load history for it, and `resetZoom()` shows everything again.
- **Data labels**: write values or percentages on bars, points and slices. Off unless a chart switches them on.
- **A demo** of a wind and solar park with 73 charts, a dashboard with a map and a table, a chart configurator and live data, ready to import into any project. See "Try the demo" in the README.
- **A live demo in your browser** at https://42applab.com/apps/vyro/demo/: every chart type, live scrolling, and a Configurator that copies JSON for the Designer, with no Ignition needed.
- **Optional anonymous usage sharing**, off unless an administrator turned it on. Removed again in 2.1.0.

### Fixed


- Pie, doughnut, polar area and radar charts no longer draw an empty x and y axis over the chart.
- A chart bound to an Ignition dataset (a query, named query or tag history binding) now draws. Before, it stayed empty.
- Charts follow a theme change at once. Before, text and grid kept the old theme's colors until the data changed.
- Text, ticks and grid lines take their colors from the Perspective theme when a view does not set them, so charts read well in dark themes.
- A mistake in an option callback, or an unknown chart type, no longer makes the chart disappear. The chart shows a short message, or draws without that callback.
- `hoverHandler` fires when the pointer moves to a different bar or point, not on every mouse move, so it no longer floods the Gateway.
- `toBase64Image()` always returns the image of its own call, or a clear error when the chart is not on screen.
- With a second y axis and options written by a script, bars no longer attach to the wrong axis.
- Charts fill their box on Ignition 8.3.
- Scrolling charts pause while out of sight, and a theme change only redraws charts whose colors changed.

### Changed

- The palette category is **Vyro** instead of "Chart.js", and a new chart is named `chart` instead of `chartjs`.
- The module is signed by 42 App Lab. The first time, the Gateway asks you to trust the 42 App Lab certificate.

### Upgrade notes

- **Views from Vyro 1.x need one change.** 2.0.0 has new ids, so Ignition treats it as a new module. Replace `ignai.display.chartjs` with `vyro.display.chart` in each view, then uninstall Vyro 1.x. Everything 1.x views use still works the same. Steps are in the README under "Upgrading from Vyro 1.x".
- On Ignition 8.3, restart the Gateway after installing.

## 1.1.0 - 2026-10-14

First release under the name Vyro: signed module, palette entries for every chart type, Chart.js 4.5.1 inside the module, four events and six script methods.
