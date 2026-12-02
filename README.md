# Vyro Charts

**Beautiful, live Chart.js charts for Ignition Perspective, on 8.1 and 8.3.**

By [42 App Lab](https://42applab.com). Main developer: Y. Khalil. Free to use under the [MIT License](LICENSE).

![Vyro Charts: a live wind and solar park in the Vyro dark look](images/hero-dark.png)

Vyro Charts is a Perspective component that draws with [Chart.js 4.5.1](https://www.chartjs.org/docs/4.5.1/), packaged inside the module, so a session never loads a chart library from the internet. Drop a chart from the **Vyro** palette, bind `data`, shape it with `options`, and switch on the calm **Vyro look** with one property. The same view opens on Ignition 8.1 and 8.3.

![The hero chart scrolling live, right to left](images/live-hero.gif)

**[Try the live demo in your browser →](https://42applab.com/apps/vyro/demo/)** No Ignition needed: the charts are drawn by the module's own code, and the Configurator copies JSON you can paste straight onto a chart in the Designer.

## What's new in 2.1.0

- **Updates on the settings page.** The module checks GitHub about once a day and shows a newer version on its settings page. On 8.1, **Install now** installs it while the Gateway runs, with no restart. See [Updates](#updates).
- **No data collection.** The optional usage sharing of 2.0.0 is gone. Vyro Charts collects nothing.

## What came in 2.0.0

- **The Vyro look.** `look.preset = "vyro"` gives smooth lines with a gradient fill, rounded bars and rings, a quiet grid, pill legends and a soft tooltip, with colors from your theme. Anything you set yourself still wins.
- **Smooth live charts.** The `scroll` prop moves a window over your data in the browser, at an even speed, so live lines glide instead of jumping.
- **Two themes, light and dark**, that restyle every Perspective component: rounder corners, soft cards, pill buttons and thin scrollbars that only show on hover. See [Vyro themes](#vyro-themes).
- **Charts follow the theme**: text, grid, font and palette come from the session theme, and `var(--token)` colors work in `data` and `options`.
- **Zoom and pan, annotations and data labels** are built in, with a `zoomHandler` event and `resetZoom()` script method.
- **Ignition datasets just work**: a dataset with a date column gets a time axis by itself.
- A 73-chart demo you can import, plus fixes and speed-ups: see the [release notes](RELEASE-NOTES.md).

Download from the [latest release](https://github.com/42applab/vyro-charts/releases/latest):

| Gateway | File |
| --- | --- |
| Ignition 8.1 (tested on 8.1.55) | `Vyro-Charts-2.1.0-ignition-8.1.modl` |
| Ignition 8.3 (tested on 8.3.10) | `Vyro-Charts-2.1.0-ignition-8.3.modl` |

Module id `com.vyro.charts`. Component id `vyro.display.chart`.

**Vyro Charts collects no data.** Nothing about your Gateway, users, projects or charts leaves it. The only network request is the optional daily update check to github.com, which sends nothing about your Gateway. See [Updates](#updates).

## Install

1. Download the file that matches your Gateway from the [latest release](https://github.com/42applab/vyro-charts/releases/latest).
2. Open **Config → Modules → Install or Upgrade a Module** (8.1) or **Platform → Modules → Install or Upgrade** (8.3) and choose the file.
3. Read and accept the license, then accept the certificate for **42 App Lab**.
4. On 8.3, restart the Gateway so the install finishes.

The module is signed, so the Gateway does not need developer mode or `-Dignition.allowunsignedmodules=true`.

In the Designer, open the Perspective component palette, category **Vyro**, and drag a chart onto the view. The default name is `chart`. **Vyro Look** in the palette is a line chart with the look already on.

### Upgrading from Vyro 1.x

2.0.0 changed the ids, so Ignition treats Vyro Charts as a new module. Views saved with 1.x show "component not found" until the component id is changed.

1. Install Vyro Charts next to 1.x.
2. Close the views in the Designer. On the Gateway, in each `view.json` under `data/projects/<project>/com.inductiveautomation.perspective/views/`, replace `ignai.display.chartjs` with `vyro.display.chart`. Keep a copy of the files first. The Gateway picks up the change on its next project scan, within about five minutes; then update the project in the Designer.
3. Uninstall Vyro 1.x on the Modules page.

Everything a 1.x view used still works the same way. Vyro Charts only adds properties, events and script methods.

## Try the demo

The demo is one view with 73 charts around a wind and solar park, with sample data only: no tags, database or named queries. It is optimized for full HD and works on a phone.

![Overview: hero chart, KPI tiles with sparklines and a grid of charts](images/overview-grid-dark.png)

- **Overview**: a live hero chart, four KPI tiles, two charts per row, four round charts (availability ring, energy mix, health radar, wind rose) and three bar and line charts.
- **Dashboard**: a site filter, a map of the turbines, a turbine table, KPIs and charts that follow the filter. Click a turbine on the map or in the table.
- **Configurator**: pick one of 17 starting points, edit the options and data as JSON, and copy the result into your project.
- **Chart types, Lines and areas, Bars, Axes, Legends and tooltips**: about ten variations each.
- **Events and scripts**: every component event and script method, with what arrives in Python.
- **Ignition datasets**: tag history and query results as data, 5,000 points with zoom and pan, and the zoom range sent back to a script.

Try it out:

- **Live** (top right) is on at 3x: line charts glide right to left. Pick 1x to 5x, or press **New data**.
- **Copy icon** on any card copies the chart's `type`, `data` and `options` as JSON, ready to paste onto a chart's `props`.
- **Tune icon** opens a settings panel beside the charts: type, colors, smoothing, fill, bar corners, stacking, axes, labels, zoom and the whole `options` JSON.
- **Expand icon** opens the chart large, with the same settings, and keeps it live.
- **Dark / Light** switches the theme. The demo carries its own project stylesheet, so it looks the same on Ignition's built-in themes and on the Vyro themes.

| | |
| --- | --- |
| ![Dashboard with map, table and charts](images/dashboard-dark.png) | ![Chart types in light](images/chart-types-light.png) |
| ![Lines and areas](images/lines-dark.png) | ![The Configurator](images/configurator-dark.png) |
| ![Overview in light](images/overview-light.png) | ![Ignition datasets with zoom](images/ignition-datasets-dark.png) |

<p align="center"><img src="images/phone-overview-dark.png" width="260" alt="The demo on a phone"> <img src="images/phone-grid-dark.png" width="260" alt="Round charts on a phone"></p>

**Import into a project (Designer):**

1. Download [demo/vyro-charts-demo.zip](demo/vyro-charts-demo.zip). It holds the view and its project stylesheet.
2. In the Designer, **File → Import**, choose the zip, and import the view **Vyro Charts Demo** and the stylesheet.
3. Add a page for it: **Perspective → Page Configuration**, add a page, for example `/vyro-demo`, and set its primary view to `Vyro Charts Demo`.
4. Save, then open the session at `http://<gateway>:8088/data/perspective/client/<project>/vyro-demo`.

**Or as its own project (Gateway):** **Config → Projects → Import project** (8.1) or **Platform → Projects → Import** (8.3), choose the same zip, and name the project. Then add the page as in step 3.

The plain view folder is in [demo/vyro-charts-demo/](demo/vyro-charts-demo/), and its project stylesheet in [demo/vyro-charts-demo-stylesheet/](demo/vyro-charts-demo-stylesheet/), for people who copy project files directly. All demo styles are scoped under the view's own class, so importing it changes nothing else in your project.

## Properties

| Property | What it is |
| --- | --- |
| `type` | `bar`, `line`, `scatter`, `bubble`, `pie`, `doughnut`, `polarArea`, or `radar`. Default `line`. |
| `data` | Chart.js `labels` and `datasets`, a list of numbers, or an Ignition dataset. |
| `options` | Chart.js options, including `options.plugins`. Any other Chart.js option key belongs here. |
| `look` | The Vyro look: `{"preset": "vyro"}`, or single parts. See [The Vyro look](#the-vyro-look). |
| `scroll` | Live scrolling in the browser: `{"enabled": true, "mode": "loop", "window": 96, "speed": 3}`. See [Live scrolling](#live-scrolling). |
| `style` | Normal Perspective style. |

Changing `type` in the property editor does not rewrite `options` that are already saved. Drop a palette variant when you want that variant's starter data and options. A chart saved with `options: {}` stays empty until you fill it in or drop a new one.

If `responsive` or `maintainAspectRatio` is missing, Vyro uses `responsive: true` and `maintainAspectRatio: false`, so the canvas fills the component instead of keeping a fixed ratio.

<details>
<summary><strong>Palette variants</strong></summary>

Each entry in the **Vyro** palette is the same component with different starter props.

| Palette name | `type` | Starter idea |
| --- | --- | --- |
| Vyro | `line` | Empty labels and datasets, category X, linear Y |
| Vyro Line | `line` | Months and one series, `fill: false` |
| Vyro Bar | `bar` | Months and one series, Y axis `beginAtZero: true` |
| Vyro Pie | `pie` | Three slices, `cutout: 0` |
| Vyro Doughnut | `doughnut` | Three slices, `cutout: "50%"` |
| Vyro Polar Area | `polarArea` | Four values, radial scale, circular grid |
| Vyro Radar | `radar` | Five spokes, radial scale, point labels on |
| Vyro Scatter | `scatter` | Points `{x, y}`, linear axes, `showLine: false` |
| Vyro Bubble | `bubble` | Points `{x, y, r}`, linear axes |
| Vyro Time Series | `line` | Points `{x, y}` with millisecond timestamps, X scale `type: "time"` |
| Vyro Look | `line` | Two series with `look.preset: "vyro"` |

</details>

## Chart types

<details>
<summary><strong>Line</strong></summary>

A line joins values in order. Use category labels, or `{x, y}` points with a linear or time scale.

Starter from **Vyro Line**:

```json
{
  "type": "line",
  "data": {
    "labels": ["Jan", "Feb", "Mar", "Apr"],
    "datasets": [{ "label": "Series", "data": [12, 19, 8, 15], "fill": false }]
  },
  "options": {
    "responsive": true,
    "maintainAspectRatio": false,
    "animation": true,
    "plugins": {
      "legend": { "display": true, "position": "top" },
      "title": { "display": false, "text": "" },
      "tooltip": { "enabled": true }
    },
    "scales": {
      "x": { "type": "category", "display": true },
      "y": { "type": "linear", "display": true, "beginAtZero": false }
    }
  }
}
```

Useful dataset keys: `label`, `data`, `borderColor`, `backgroundColor`, `borderWidth`, `tension`, `fill`, `pointRadius`, `spanGaps`. Set `fill: true` to shade under the line. Set `tension` between `0` and `1` for a curve.

Chart.js: [Line chart](https://www.chartjs.org/docs/4.5.1/charts/line.html)

</details>

<details>
<summary><strong>Bar</strong></summary>

Bars share category labels. `indexAxis: "y"` turns them into horizontal bars. `beginAtZero: true` on the value axis keeps the baseline at zero.

```json
{
  "type": "bar",
  "data": {
    "labels": ["Line 1", "Line 2", "Line 3"],
    "datasets": [
      { "label": "Good", "data": [40, 55, 32] },
      { "label": "Scrap", "data": [4, 2, 6] }
    ]
  },
  "options": {
    "indexAxis": "x",
    "scales": {
      "x": { "stacked": true },
      "y": { "stacked": true, "beginAtZero": true }
    }
  }
}
```

Chart.js: [Bar chart](https://www.chartjs.org/docs/4.5.1/charts/bar.html)

</details>

<details>
<summary><strong>Pie and doughnut</strong></summary>

One dataset. `labels` name the slices. `data` is the slice values. Pie uses `cutout: 0`. Doughnut uses `cutout: "50%"`, or any percent or pixel cutout you set.

`rotation` is the start angle in degrees. `circumference` is how much of the circle to draw. `360` is a full chart. A smaller number draws a gauge.

```json
{
  "type": "doughnut",
  "data": {
    "labels": ["Running", "Idle", "Down"],
    "datasets": [{ "data": [70, 20, 10] }]
  },
  "options": {
    "cutout": "70%",
    "rotation": -90,
    "circumference": 180
  }
}
```

Pie and doughnut do not use `scales`. Chart.js: [Doughnut and pie](https://www.chartjs.org/docs/4.5.1/charts/doughnut.html)

</details>

<details>
<summary><strong>Polar area</strong></summary>

Each label gets a wedge. The radius follows the value. The starter uses a radial scale that begins at zero, hides spoke lines and point labels, and draws a circular grid.

```json
{
  "type": "polarArea",
  "data": {
    "labels": ["A", "B", "C", "D"],
    "datasets": [{ "data": [11, 16, 7, 14] }]
  },
  "options": {
    "scales": {
      "r": {
        "beginAtZero": true,
        "grid": { "circular": true }
      }
    }
  }
}
```

Chart.js: [Polar area](https://www.chartjs.org/docs/4.5.1/charts/polar.html)

</details>

<details>
<summary><strong>Radar</strong></summary>

Each label is a spoke. Each dataset is a polygon across those spokes. The starter shows angle lines and point labels.

```json
{
  "type": "radar",
  "data": {
    "labels": ["Speed", "Quality", "Yield", "Uptime", "Safety"],
    "datasets": [
      { "label": "Line 1", "data": [65, 59, 80, 81, 56] },
      { "label": "Line 2", "data": [40, 70, 55, 60, 90] }
    ]
  }
}
```

Chart.js: [Radar](https://www.chartjs.org/docs/4.5.1/charts/radar.html)

</details>

<details>
<summary><strong>Scatter</strong></summary>

Points are objects `{ "x": number, "y": number }`. Both axes are linear. `showLine: false` keeps it as points. Set `showLine: true` if you want a line through the points.

An Ignition dataset with only columns named `x` and `y` is converted into these points.

Chart.js: [Scatter](https://www.chartjs.org/docs/4.5.1/charts/scatter.html)

</details>

<details>
<summary><strong>Bubble</strong></summary>

Same as scatter, plus a radius on every point: `{ "x": 16, "y": 6, "r": 14 }`. `r` is in pixels. Bind a Chart.js data object for bubbles. A plain Ignition dataset does not map a third column to `r`.

Chart.js: [Bubble](https://www.chartjs.org/docs/4.5.1/charts/bubble.html)

</details>

<details>
<summary><strong>Time series</strong></summary>

This is a line chart whose X scale is `type: "time"`. Each point is `{ "x": timestamp, "y": value }`. `x` may be epoch milliseconds, a number the date adapter understands, or a date string. The adapter is date-fns, already in the module.

An Ignition dataset with a `t_stamp` or `timestamp` column is converted to these points. Every other numeric column becomes its own dataset.

```json
{
  "type": "line",
  "data": {
    "datasets": [{
      "label": "Temperature",
      "data": [
        { "x": 1710000000000, "y": 10 },
        { "x": 1710003600000, "y": 14 }
      ]
    }]
  },
  "options": {
    "scales": {
      "x": {
        "type": "time",
        "time": { "unit": "hour", "tooltipFormat": "MMM d, HH:mm" }
      },
      "y": { "beginAtZero": false }
    }
  }
}
```

Use `"type": "timeseries"` on the X scale when the timestamps are evenly spaced and you want Chart.js to place them that way. Chart.js: [Time scale](https://www.chartjs.org/docs/4.5.1/axes/cartesian/time.html), [Time cartesian axis](https://www.chartjs.org/docs/4.5.1/samples/scales/time-line.html)

</details>

## Data

`props.data` accepts three shapes. Vyro picks the first one that matches.

<details>
<summary><strong>Chart.js object</strong></summary>

If `data.datasets` is an array, it is passed through. This is the shape to use when you need colors, point objects, or more than one series with its own options.

```json
{
  "labels": ["Mon", "Tue", "Wed"],
  "datasets": [
    {
      "label": "Actual",
      "data": [10, 14, 9],
      "borderColor": "#3b6ea5",
      "backgroundColor": "#3b6ea533"
    }
  ]
}
```

Chart.js: [Data structures](https://www.chartjs.org/docs/4.5.1/general/data-structures.html)

</details>

<details>
<summary><strong>List of numbers</strong></summary>

A plain array of numbers becomes one dataset and no labels.

```json
[12, 19, 8, 15]
```

</details>

<details>
<summary><strong>Ignition dataset</strong></summary>

A query binding, named query, or tag history binding can return a dataset. Bind it straight to `data`; no transform is needed. Vyro also reads the JSON forms of a table:

- A list of row objects keyed by column name, `[{"t_stamp": 1767225600000, "Flow": 140.4}, …]`. This is how Perspective hands a dataset to the component.
- `columnNames` (or `columns`) plus `rows` or `data`, with rows as arrays or as objects

Conversion rules, in order:

1. A column named `t_stamp` or `timestamp` becomes the X value. Every other numeric column becomes a dataset of `{x, y}` points. Pair this with a time scale.
2. Columns named exactly `x` and `y`, and no other columns, become one scatter series.
3. The first column that contains a string becomes the labels. Every other numeric column becomes a dataset. The column name becomes `dataset.label`.
4. Otherwise every numeric column becomes a dataset.

Example query result:

| shift | output | scrap |
| --- | --- | --- |
| A | 120 | 4 |
| B | 98 | 7 |

becomes labels `["A", "B"]` and two datasets, `output` and `scrap`.

Historian-style rows with `t_stamp` and `temperature` become one time series named `temperature`.

Columns that are never numeric are skipped, except the label column and the timestamp column.

</details>

When `data` or `options` changes, Vyro updates the existing chart. When `type` changes, it destroys the chart and creates a new one.

## Options

`props.options` is the Chart.js options object. Put layout, animation, interaction, scales, and plugins here. A key Chart.js understands is used. A key it does not understand is ignored by Chart.js.

The object that ships on a new **Vyro** drop:

```json
{
  "responsive": true,
  "maintainAspectRatio": false,
  "animation": true,
  "plugins": {
    "legend": { "display": true, "position": "top" },
    "title": { "display": false, "text": "" },
    "tooltip": { "enabled": true }
  },
  "scales": {
    "x": { "type": "category", "display": true },
    "y": { "type": "linear", "display": true, "beginAtZero": false }
  }
}
```

<details>
<summary><strong>Layout and animation</strong></summary>

| Key | Role |
| --- | --- |
| `responsive` | Resize with the component. Vyro forces `true` when the key is missing. |
| `maintainAspectRatio` | Keep a fixed width-to-height ratio. Vyro forces `false` when the key is missing, so you can size the component in the view. |
| `aspectRatio` | Used only when `maintainAspectRatio` is `true`. |
| `animation` | `true`, `false`, or an object with `duration` and `easing`. |
| `animations` | Per-property animation. |
| `transitions` | Animation overrides for `active`, `show`, `hide`, and `resize`. |
| `layout.padding` | Space inside the component, as a number or `{top, right, bottom, left}`. |
| `indexAxis` | `"x"` or `"y"`. `"y"` makes horizontal bars. |

Chart.js: [Configuration](https://www.chartjs.org/docs/4.5.1/configuration/), [Animations](https://www.chartjs.org/docs/4.5.1/configuration/animations.html)

</details>

<details>
<summary><strong>Legend, title, subtitle, tooltip</strong></summary>

These live under `options.plugins`.

```json
{
  "plugins": {
    "legend": {
      "display": true,
      "position": "bottom",
      "labels": { "usePointStyle": true, "boxWidth": 8 }
    },
    "title": {
      "display": true,
      "text": "Line output",
      "font": { "size": 16 }
    },
    "subtitle": {
      "display": true,
      "text": "Last hour"
    },
    "tooltip": {
      "enabled": true,
      "mode": "index",
      "intersect": false
    }
  }
}
```

`legend.position` is `top`, `bottom`, `left`, `right`, or `chartArea`. `tooltip.mode` is commonly `index`, `nearest`, `dataset`, or `point`.

Set `plugins.legend.onClick` to the boolean `true` when you want the Perspective `legendClickHandler` event. That still runs Chart.js's normal legend click, which hides and shows the series. A string that starts with `function (` replaces the click handler instead. See [Events](#events) and [Scriptable options](#scriptable-options).

Chart.js: [Legend](https://www.chartjs.org/docs/4.5.1/configuration/legend.html), [Title](https://www.chartjs.org/docs/4.5.1/configuration/title.html), [Tooltip](https://www.chartjs.org/docs/4.5.1/configuration/tooltip.html)

</details>

<details>
<summary><strong>Scales</strong></summary>

Cartesian charts use `options.scales`. The key is the scale id (`x`, `y`, or a name you invent and point at with `dataset.xAxisID` / `dataset.yAxisID`).

```json
{
  "scales": {
    "x": { "type": "category", "title": { "display": true, "text": "Shift" } },
    "y": {
      "type": "linear",
      "beginAtZero": true,
      "title": { "display": true, "text": "Parts" },
      "grid": { "color": "var(--neutral-40, #e5e5e5)" }
    }
  }
}
```

| `type` | Use |
| --- | --- |
| `category` | Labels such as shift names or months |
| `linear` | Numbers |
| `logarithmic` | Values that span orders of magnitude |
| `time` | Dates. Needs `{x, y}` points. |
| `timeseries` | Evenly spaced dates |
| `radialLinear` | The `r` scale on radar and polar area |

Other keys you will use often: `display`, `min`, `max`, `suggestedMin`, `suggestedMax`, `stacked`, `reverse`, `offset`, `ticks`, `grid`, `border`, `title`.

Radar and polar area configure `scales.r` instead of `x` and `y`.

Chart.js: [Axes](https://www.chartjs.org/docs/4.5.1/axes/), [Linear](https://www.chartjs.org/docs/4.5.1/axes/cartesian/linear.html), [Category](https://www.chartjs.org/docs/4.5.1/axes/cartesian/category.html), [Radial](https://www.chartjs.org/docs/4.5.1/axes/radial/)

</details>

<details>
<summary><strong>Interaction</strong></summary>

`options.interaction` decides which elements a hover or click considers.

```json
{
  "interaction": { "mode": "index", "intersect": false },
  "hover": { "mode": "nearest" }
}
```

`mode: "index"` highlights every series at the same label. `intersect: false` allows that when the pointer is anywhere in the column, not only on the mark.

Chart.js: [Interactions](https://www.chartjs.org/docs/4.5.1/configuration/interactions.html)

</details>

<details>
<summary><strong>Dataset options</strong></summary>

Most of the look is per dataset, inside `data.datasets[]`, not in `options`.

```json
{
  "label": "Actual",
  "data": [10, 14, 9],
  "borderColor": "#3b6ea5",
  "backgroundColor": "rgba(59, 110, 165, 0.2)",
  "borderWidth": 2,
  "tension": 0.3,
  "fill": false,
  "pointRadius": 3,
  "yAxisID": "y"
}
```

For pie, doughnut, and polar area, `backgroundColor` is usually an array, one color per slice:

```json
"backgroundColor": ["#3b6ea5", "#d97706", "#6b7280"]
```

`order` controls draw order. Higher values are drawn first. `hidden: true` starts a series off. `stack` groups bars or filled lines that share a stack id.

Chart.js: [Line](https://www.chartjs.org/docs/4.5.1/charts/line.html#dataset-properties), [Bar dataset](https://www.chartjs.org/docs/4.5.1/charts/bar.html#dataset-properties), [Colors](https://www.chartjs.org/docs/4.5.1/general/colors.html)

</details>

## Annotations

Draw alarm limits and setpoints as lines, ranges as shaded boxes, and labels on any cartesian chart (line, bar, scatter, bubble). Vyro Charts includes [chartjs-plugin-annotation 3.1.0](https://www.chartjs.org/chartjs-plugin-annotation/3.1.0/); its options go under `options.plugins.annotation.annotations`, one entry per mark.

```json
"plugins": {
  "annotation": {
    "annotations": {
      "highAlarm": {
        "type": "line", "yMin": 58, "yMax": 58,
        "borderColor": "#ff375f", "borderWidth": 2, "borderDash": [6, 4],
        "label": { "display": true, "content": "High alarm 58", "position": "end", "backgroundColor": "#ff375f" }
      },
      "lowWarning": {
        "type": "box", "yMin": 20, "yMax": 32,
        "backgroundColor": "rgba(255, 159, 10, 0.15)", "borderWidth": 0
      }
    }
  }
}
```

- `line` with `yMin` and `yMax` equal draws a horizontal line; `xMin` and `xMax` equal draws a vertical one. On a category axis, positions are label indexes (`5.5` is between the sixth and seventh label).
- `box` shades a range. Leave out `xMin`/`xMax` to span the whole width.
- Other types: `label`, `point`, `ellipse`, `polygon`.
- Bind `yMin` and `yMax` to a tag or a view property to move a limit live.
- Theme colors like `var(--error)` and function strings work here as in any other option.

Chart.js: [Annotation plugin 3.1.0](https://www.chartjs.org/chartjs-plugin-annotation/3.1.0/guide/)

## Zoom and pan

Let operators zoom into a trend with the mouse wheel, a pinch or a dragged box, and pan by dragging. Vyro Charts includes [chartjs-plugin-zoom 2.2.0](https://www.chartjs.org/chartjs-plugin-zoom/2.2.0/); its options go under `options.plugins.zoom`.

```json
"plugins": {
  "zoom": {
    "zoom": {
      "wheel": { "enabled": true },
      "pinch": { "enabled": true },
      "drag": { "enabled": true, "modifierKey": "shift" },
      "mode": "x",
      "onZoomComplete": true
    },
    "pan": { "enabled": true, "mode": "x", "onPanComplete": true },
    "limits": { "x": { "min": "original", "max": "original" } }
  }
}
```

- `mode` is `"x"`, `"y"` or `"xy"`.
- With `drag` on, a plain drag pans and a shift-drag draws the zoom box. Leave out `modifierKey` and drag draws the box, but then panning needs another `modifierKey` on `pan`.
- `limits` with `"original"` stops zooming and panning beyond the data.
- `onZoomComplete: true` and `onPanComplete: true` fire the `zoomHandler` event with the visible range. See [Events](#events).
- `chart.resetZoom()` from a script shows the whole chart again.

Load history for the visible range: on the chart's `zoomHandler`, write `event.xMin` and `event.xMax` to view properties that a tag history binding uses as its start and end dates.

Chart.js: [Zoom plugin 2.2.0](https://www.chartjs.org/chartjs-plugin-zoom/2.2.0/guide/)

## Data labels

Write values on bars, points and slices. Vyro Charts includes [chartjs-plugin-datalabels 2.2.0](https://chartjs-plugin-datalabels.netlify.app/). Labels are off unless a chart switches them on:

```json
"plugins": {
  "datalabels": {
    "display": true,
    "anchor": "end",
    "align": "top",
    "color": "var(--label)",
    "formatter": "function (value) { return value + ' pcs'; }"
  }
}
```

For percentages on a pie: `"formatter": "function (value, ctx) { var sum = ctx.dataset.data.reduce(function (a, b) { return a + b; }, 0); return Math.round(value * 100 / sum) + '%'; }"`. On bars, add `grace` to the y scale (for example `"12%"`) so labels on the tallest bar are not cut off.

Chart.js: [Data labels guide](https://chartjs-plugin-datalabels.netlify.app/guide/)

## Theme colors

Any color string in `data` or `options` may use a CSS variable. Vyro resolves it from the chart component before the canvas is drawn, including a fallback.

```json
"borderColor": "var(--seq-2, #3b6ea5)"
```

`var(--seq-2)` reads that variable. `var(--seq-2, #3b6ea5)` uses `#3b6ea5` when the variable is missing. This works for `borderColor`, `backgroundColor`, grid colors, tick colors, and any other string in the tree.

Perspective theme variables and variables you set on a parent style are both visible to `getComputedStyle`. Chart.js cannot see unresolved `var(...)` strings, which is why Vyro resolves them first.

## The Vyro look

One property gives a chart a calm, polished look without styling each dataset.

```json
"look": {"preset": "vyro"}
```

| Part | What it does | Default with the preset |
| --- | --- | --- |
| `preset` | `"vyro"` turns on everything below. `"none"` (default) changes nothing. | |
| `palette` | Colors for datasets that have none: hex, `rgb()` or `var(--token)`. | The theme's `--vyro-chart-1` … `--vyro-chart-8`, else a built-in set |
| `gradientFill` | Fills under lines with a gradient of the line color. | on |
| `roundedBars` | Corner radius of bars, in pixels (0 to 100). | 8 |
| `smooth` | Line smoothing (tension), 0 to 1. | 0.4 |

The preset also hides points until hover, uses 2.5 px lines, hides the grid along the bars or lines, rounds doughnut segments, and gives the legend round markers and the tooltip soft corners in theme colors. Single parts work without the preset, for example `{"roundedBars": 12}`.

**What you set always wins.** A color, fill, tension or any option set on the chart itself is never overwritten.

## Live scrolling

`scroll` makes a line chart show a window of its data and move along the x axis by itself, in the browser, at an even speed. No point is added or removed while it moves, so the ends of the line never jump, and the Gateway sends nothing extra.

```json
"scroll": {"enabled": true, "mode": "loop", "window": 96, "speed": 3}
```

| Field | Meaning |
| --- | --- |
| `mode` | `loop`: move over data that does not change and start again at the end. `follow`: keep the newest sample at the right edge and glide to new samples as they arrive. |
| `window` | How many samples are visible (at least 2). |
| `speed` | `loop` only: samples per second. |

For `follow`, send more samples than the window shows, so the oldest drop off out of sight. Data needs numbers on the x axis (`{x: epoch ms, y}`) or plain lists of numbers. A chart scrolled out of sight pauses.

## Vyro themes

Two Perspective session themes, **vyro-light** and **vyro-dark**, come from the companion themes repository. They give every Perspective component the same calm design as the demo: soft cards, 10 to 16 px corners, pill buttons and tabs, rounded dropdown lists, tables with hairline rows, and thin scrollbars without a track that only show on hover. They also set the chart palette `--vyro-chart-1` … `--vyro-chart-8` that the Vyro look uses.

| | |
| --- | --- |
| ![Theme gallery: every Perspective component in vyro-light](images/theme-gallery.png) | ![The overview in light](images/overview-grid-light.png) |

Install them on 8.1 by copying the theme files to `data/modules/com.inductiveautomation.perspective/themes/`, and on 8.3 as theme resources under `data/config/resources/core/com.inductiveautomation.perspective/themes/`. Then set the session theme to `vyro-light` or `vyro-dark`.

## Scriptable options

Chart.js lets many options be a function of the element being drawn: color by value, radius by index, tooltip label text. In Perspective, props are JSON, so Vyro accepts that function as a string.

The string must start with `function (` or `function(`. Vyro compiles it in the browser and passes the function to Chart.js. Any other string stays a string.

```json
"backgroundColor": "function (context) { var value = context.parsed.y; return value != null && value < 10 ? '#b91c1c' : '#3b6ea5'; }"
```

The argument is the Chart.js context for that option. For a dataset color it includes `context.parsed`, `context.dataIndex`, and `context.dataset`. The exact fields depend on the option. Follow the Chart.js page for that option.

Chart.js: [Scriptable options](https://www.chartjs.org/docs/4.5.1/general/options.html#scriptable-options)

A function string replaces the option. It does not also fire a Perspective event. Use the boolean `true` form in [Events](#events) when you want an Ignition script.

**Security.** A function string runs as code in the browser of everyone who opens the view. Whoever can write a chart's `options` can therefore run code there: Designers, bindings and scripts. Never bind text from users, a database, tags or another outside source into `options`. A function string that does not compile is left out, and the browser console says which one.

## Events

Vyro emits a Perspective component event only when you opt in with the boolean `true`. Leaving the key out, or setting a function string, does not emit the event.

| Set this option to `true` | Perspective event |
| --- | --- |
| `options.onClick` | `clickHandler` |
| `options.onHover` | `hoverHandler` |
| `options.onResize` | `resizeHandler` |
| `options.plugins.legend.onClick` | `legendClickHandler` |
| `options.plugins.zoom.zoom.onZoomComplete` or `options.plugins.zoom.pan.onPanComplete` | `zoomHandler` |

`clickHandler`, `hoverHandler`, and `legendClickHandler` payload:

| Field | Meaning |
| --- | --- |
| `datasetIndex` | Dataset under the pointer, or `-1` |
| `index` | Point or slice index, or `-1` |
| `x`, `y` | Pointer position on the chart |
| `altKey`, `ctrlKey`, `shiftKey` | Modifier keys |

`resizeHandler` payload: `width` and `height` in pixels.

`zoomHandler` payload: `xMin`, `xMax`, `yMin`, `yMax` (the visible range; epoch milliseconds on a time axis) and `zoomed` (`false` after `resetZoom()`). Use it to load tag history for just the visible range.

Example. On the chart, set `options.onClick` to `true`. On the chart's **clickHandler** event:

```python
	if event.datasetIndex < 0:
		return
	self.view.custom.selectedLabel = self.props.data['labels'][event.index]
	self.view.custom.selectedValue = self.props.data['datasets'][event.datasetIndex]['data'][event.index]
```

`legendClickHandler` still toggles series visibility after your event runs.

`hoverHandler` fires when the pointer moves onto a different bar, point or slice, at most ten times a second. Keep that script short.

## Scripting

Call these methods on the chart component from a Perspective script. With the default name `chart` nested in `root`:

```python
chart = self.view.getChild("root").getChild("chart")
```

<details>
<summary><strong>update(mode)</strong></summary>

Redraws the chart. `mode` is optional: `"default"`, `"active"`, `"show"`, `"hide"`, `"resize"`, or `"none"`. `"none"` skips animation.

```python
chart.update("none")
```

You usually do not need this after a property change. Changing `props.data` or `props.options` already updates the chart.

</details>

<details>
<summary><strong>resize(width, height)</strong></summary>

Asks Chart.js to resize. Both arguments are optional. A `ResizeObserver` on the component also calls resize when the container changes size.

```python
chart.resize(640, 360)
```

</details>

<details>
<summary><strong>toBase64Image(type, quality)</strong></summary>

Returns a PNG (or other canvas type) as a data URL. `type` is optional, for example `"image/png"` or `"image/jpeg"`. `quality` is optional, from `0` to `1`, and applies to jpeg and webp.

The call waits up to two seconds for the browser to answer. If the session is not showing the chart, or the chart is not drawn yet, it raises a `RuntimeError` that says so. Two calls at once each get their own image.

```python
image = chart.toBase64Image("image/png")
```

</details>

<details>
<summary><strong>setDatasetVisibility(datasetIndex, visible)</strong></summary>

Shows or hides one dataset and redraws without animation. Both arguments are required. Indexes start at `0`.

```python
chart.setDatasetVisibility(0, False)
```

</details>

<details>
<summary><strong>toggleDataVisibility(index)</strong></summary>

Toggles one slice or category at `index` and redraws without animation. This is the pie, doughnut, and polar-area visibility toggle.

```python
chart.toggleDataVisibility(1)
```

</details>

<details>
<summary><strong>reset()</strong></summary>

Resets the chart to the state before user interactions such as legend hiding, then animates back.

```python
chart.reset()
```

</details>

<details>
<summary><strong>resetZoom()</strong></summary>

Shows the whole chart again after the user zoomed or panned. Fires `zoomHandler` with `zoomed` set to `false` when that event is switched on.

```python
chart.resetZoom()
```

</details>

## Examples

<details>
<summary><strong>Bind a named query</strong></summary>

1. Drop **Vyro Bar**.
2. Bind `props.data` to a named query that returns `label` plus one or more numeric columns.
3. Set the chart title:

```json
{
  "plugins": {
    "title": { "display": true, "text": "Output by shift" }
  }
}
```

If the query columns are `shift`, `output`, and `scrap`, Vyro builds the labels from `shift` and two bars from the numeric columns. You can still set colors by replacing the binding result in a script transform:

```python
	return {
		"labels": [row["shift"] for row in value],
		"datasets": [{
			"label": "Output",
			"data": [row["output"] for row in value],
			"backgroundColor": "var(--seq-2, #3b6ea5)"
		}]
	}
```

A script transform must return a Chart.js data object or a dataset-like object. The examples above assume the binding hands the transform a list of row dictionaries. Adjust the loop if your query returns a dataset object instead.

</details>

<details>
<summary><strong>Live tag on a time scale</strong></summary>

Keep history on the view, and append to `props.data` from a property change script. Use `{x, y}` points and a time scale.

```python
	from copy import deepcopy
	data = deepcopy(self.props.data)
	points = data["datasets"][0]["data"]
	points.append({"x": system.date.toMillis(system.date.now()), "y": newValue})
	if len(points) > 60:
		del points[0]
	self.props.data = data
```

```json
"scales": {
  "x": { "type": "time", "time": { "unit": "second" } },
  "y": { "beginAtZero": false }
}
```

</details>

<details>
<summary><strong>Click a bar and write a view property</strong></summary>

Set `options.onClick` to `true`. On `clickHandler`:

```python
	if event.index < 0:
		return
	self.view.custom.shift = self.props.data["labels"][event.index]
```

Give `view.custom.shift` an expression binding of `""` so the property stays on the view.

</details>

<details>
<summary><strong>Color a point from its value</strong></summary>

Put this string on the dataset `pointBackgroundColor` (or `backgroundColor` for bars):

```text
function (context) { var y = context.parsed.y; if (y == null) return "#6b7280"; if (y >= 80) return "#15803d"; if (y >= 50) return "#d97706"; return "#b91c1c"; }
```

</details>

## Chart.js documentation

Vyro Charts 2.1.0 matches Chart.js 4.5.1. Use that version of the docs when you look up an option.

- [Getting started and charts](https://www.chartjs.org/docs/4.5.1/getting-started/)
- [Options](https://www.chartjs.org/docs/4.5.1/general/options.html)
- [Data structures](https://www.chartjs.org/docs/4.5.1/general/data-structures.html)
- [Colors](https://www.chartjs.org/docs/4.5.1/general/colors.html)
- [Samples](https://www.chartjs.org/docs/4.5.1/samples/information.html)

When a sample shows `new Chart(ctx, config)`, copy `config.data` into `props.data`, `config.options` into `props.options`, and `config.type` into `props.type`.

## Updates

The module's settings page shows when a newer Vyro Charts is out: **Config → Vyro Charts → Settings** on 8.1, **Platform → Vyro Charts → Settings** on 8.3.

**How it checks.** With **Check for updates** on (the default), the Gateway asks GitHub for the latest release a few minutes after it starts and then about once a day. The request is a plain GET of `https://api.github.com/repos/42applab/vyro-charts/releases/latest` and carries nothing about your Gateway. **Check now** on the settings page asks at once. A Gateway without internet access finds nothing and writes no errors about it.

**When a newer version is out**, the page shows its version, what is new, a link to download the module file for your Ignition version, and the release page.

**Ignition 8.1: Install now, no restart.** **Install now** downloads the file from the Vyro Charts releases on GitHub, checks its size, SHA-256 checksum, module id, version and 42 App Lab signature, and installs it while the Gateway runs. The Gateway does not restart; open charts reload after a few seconds. If a new version changes the license text, Ignition asks you to accept it on **Config → Modules** first.

**Ignition 8.3: one restart.** Ignition 8.3 applies module installs and upgrades only when the Gateway starts, so there is no Install now. Download the file, upload it on **Platform → Modules**, and restart the Gateway when it suits you.

**Turning it off.** Untick **Check for updates** and save; nothing is requested any more. For sites that want it off for good, add `-Dvyro.updatecheck=false` to `ignition.conf` as a `wrapper.java.additional.<n>` line and restart.

Privacy policy: [PRIVACY.md](PRIVACY.md).

## Performance tips

- **Prefer `scroll` to pushing samples.** Moving the window happens in the browser; sending a new dataset every second makes the Gateway send the whole dataset to every open session.
- **Keep `data` lean.** Each session keeps its own copy of the chart's props on the Gateway, and every change is sent in full. Thousands of points are fine; for long history, aggregate first (tag history with a return size) and let users zoom.
- **Perspective's message limit.** One change larger than about 2 MB of JSON can be refused by the session's connection (`perspective.websocket.max-message-size`, 2048 KB by default).
- **Animations off for big charts:** `"animation": false` in `options` draws large charts faster.
- Charts out of sight pause their scrolling, and a theme change only redraws charts whose colors changed.

## Troubleshooting

| What you see | Why, and what to do |
| --- | --- |
| "Component not found" on a view | The view was saved with Vyro 1.x. See [Upgrading from Vyro 1.x](#upgrading-from-vyro-1x). |
| The chart shows "Chart could not be drawn" | Read the message: usually `type` is not one of the chart types, or an option is not valid for it. |
| A callback in `options` seems ignored | A callback that does not compile is dropped, and the option falls back to the Chart.js default. Check the function text in the browser console. |
| The chart is blank | `type` must be set, and `data` must have `datasets`. A dataset binding needs a numeric column. Open the browser console for Chart.js warnings. |
| Horizontal bars disappear | With `indexAxis: "y"` and your own `scales`, set x to `linear` and y to `category`. |
| A time axis shows numbers | Give `{x: epoch milliseconds, y}` points or a dataset with a date column. With no x axis type, or `category`, Vyro picks a time axis by itself; a type you set yourself is kept. |
| `toBase64Image()` raises an error | The chart must be open and drawn in a browser. The call waits up to 2 seconds for it. |
| Data labels do not show | They are off by default. Set `options.plugins.datalabels.display` to `true` on that chart. |

## Support

Questions and bug reports: open an [issue](https://github.com/42applab/vyro-charts/issues) in this repository.

## License

Vyro Charts is free to use under the [MIT License](LICENSE). Copyright (c) 2026 42 App Lab. Main developer: Y. Khalil.

Vyro Charts bundles Chart.js 4.5.1, @kurkle/color 0.3.4, chartjs-adapter-date-fns 3.0.0, date-fns 2.30.0, chartjs-plugin-annotation 3.1.0, chartjs-plugin-zoom 2.2.0, hammerjs 2.0.8 and chartjs-plugin-datalabels 2.2.0, all MIT licensed. Their copyright notices and license text ship inside the module and are in the module's license.

Ignition and Perspective are trademarks of Inductive Automation. Vyro Charts is not made or endorsed by Inductive Automation.
