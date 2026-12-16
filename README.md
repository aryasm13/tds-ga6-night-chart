# GA6: the chart without a CSV

TDS (IIT Madras, Sep 2026) GA6 asks for the exact daily revenue behind an interactive chart that opens
at odd hours for a short time. There is no CSV, so an agent on my laptop does it unattended:

1. `watch.py` checks the question's status every 30 seconds.
2. When a chart opens, `extract.py` loads it in headless Chromium with `hooks.js` injected first. The hooks
   record text drawn on canvases, tooltip text added to the DOM, and data the page decodes at runtime.
3. The browser sweeps the mouse across the chart, down through every x-axis label, over every mark, then
   tries the keyboard and any pager controls, so every day's tooltip appears at least once.
4. `parse.py` pairs each date code with its revenue. Tooltip text (what a person sees) outweighs chart-library
   data, network JSON, and DOM labels or tables, which can be decoys.
5. `publish.py` commits `report.json` here and the permalink is submitted. If a value is still wrong, a
   Claude Code agent takes over with the captures and the grader's feedback (`agent_prompt.md`).

In case the laptop is asleep, `.github/workflows/watch.yml` runs the same watcher on GitHub Actions
(without the AI fallback) and gives the laptop a one-minute head start on each window.

`extract.txt` holds the full extraction code and the agent instructions for this commit. The code lives
in [aryasm13/tds](https://github.com/aryasm13/tds/tree/main/GA6/02).

## This commit

- Assignment: `2028981dec1f50f24bfe5109`
- Values: 12 date codes, whole dollars
- Generated: 2026-12-17 03:05:13 IST
- Method: Read the tooltip digit images (PNG per point) embedded in the page and checked them against the plotted point heights
