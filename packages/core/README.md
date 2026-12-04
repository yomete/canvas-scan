<!-- This README is packed with the canvas-scan package. -->

# canvas-scan

> Find out why a Canvas2D canvas is slow. Built for coding agents, usable by hand.

[![npm version](https://img.shields.io/npm/v/canvas-scan)](https://www.npmjs.com/package/canvas-scan)
[![license: MIT](https://img.shields.io/npm/l/canvas-scan)](./LICENSE)

![canvas-scan recording an investigation on a canvas-heavy app](docs/demo.gif)

React performance tools stop at the `<canvas>` element. canvas-scan records one interaction and ranks the Canvas2D calls that took the most time.

## Start with your coding agent

Install the skill:

```bash
npx skills add yomete/canvas-scan
```

Start your dev server. Then ask the agent:

> Use canvas-scan to find out why the chart is slow when I zoom.

The agent does the rest:

1. It loads canvas-scan in its own browser with Playwright. Your application does not change.
2. It records the interaction and reads the ranked findings.
3. It makes one change, records again, and compares the two recordings.

## Use it by hand

`init --write` adds the import without a guard. [Keep it out of production](https://github.com/yomete/canvas-scan/blob/main/docs/production.md) before you commit.

```bash
npm install -D canvas-scan
npx canvas-scan init --write   # adds the import to a Vite or Next entry file
```

Reload the page. Select **Record investigation** in the overlay, do the slow interaction once, and stop.

![the canvas-scan overlay with ranked findings](docs/overlay.png)

Without a bundler, load this script before all other scripts:

```html
<script src="https://unpkg.com/canvas-scan@0.8.0/dist/canvas-scan.iife.js"></script>
```

To explain a finding and compare a change with a baseline, follow the [investigation workflow](https://github.com/yomete/canvas-scan/blob/main/docs/workflow.md).

## What it finds

| Finding | Meaning |
| --- | --- |
| `heavy-canvas-work` | One canvas spent 8 ms or more in Canvas2D calls during one draw episode. |
| `repeated-draw-work` | The canvas sent the same commands again. This is a candidate to review. |
| `resize-churn` | The canvas was reset repeatedly while it drew. |
| `backing-store-mismatch` | The backing store is larger than the display needs. |

See the [full definitions](https://github.com/yomete/canvas-scan/blob/main/docs/findings.md).

## Limits

- canvas-scan sees main-thread Canvas2D only. It does not see WebGL, workers, or GPU time.
- Recording slows the page. Measure user latency in a run without canvas-scan.
- A comparison can answer `unknown`. That is a valid answer.

## Documentation

- [Investigation workflow](https://github.com/yomete/canvas-scan/blob/main/docs/workflow.md)
- [Findings](https://github.com/yomete/canvas-scan/blob/main/docs/findings.md)
- [Overlay](https://github.com/yomete/canvas-scan/blob/main/docs/overlay.md)
- [API, options, and sampling](https://github.com/yomete/canvas-scan/blob/main/docs/api.md)
- [Playwright and URL runs](https://github.com/yomete/canvas-scan/blob/main/docs/investigate-url.md)
- [Artifacts](https://github.com/yomete/canvas-scan/blob/main/docs/artifacts.md)
- [Overhead](https://github.com/yomete/canvas-scan/blob/main/docs/overhead.md)
- [Limits](https://github.com/yomete/canvas-scan/blob/main/docs/limits.md)
- [Keep it out of production](https://github.com/yomete/canvas-scan/blob/main/docs/production.md)

## License

MIT
