# Crew Reserve & Fatigue-Risk Planner

An interactive portfolio project by **Ehsan Ullah**: are the next 14 days protected? Reserve coverage, the cost of getting it wrong in either direction, crew close to their hour limits, and pairings that need a fatigue review.

## What it does

Six tabs driven by one live model:

- **Overview** — alerts ordered by urgency, 14-day cost of rule-of-thumb vs risk-based reserve sizing, and planned vs recommended reserves by day.
- **Reserve sizing** — Poisson reserve-demand model: coverage probability, reserves needed for a target, and the cost-optimal level weighing a reserve day against an uncovered position.
- **Coverage heat map** — probability planned reserves cover demand, by base, rank, and day, with the worst cells to fix first.
- **Crew hours headroom** — rolling flight/duty hours projected one week ahead against editable FTL limits; flags crew at ≥90% of a limit and who drops out of the disruption-recovery pool.
- **Fatigue hotspots** — transparent points-based pairing screen (night window, long duty, sectors, short rest, early starts, time-zone shift). A screening aid, not a replacement for an approved FRMS.
- **Data & method** — CSV templates/import for duties, crew, and pairings; scenario save/load; the method in plain words; assumptions and limitations.

Base/rank filters, coverage-target and sickness-spike sliders, editable costs, FTL limits, and fatigue points all recalculate KPIs, alerts, and charts together. Everything runs in the browser; nothing is uploaded.

## Run it

Open `index.html` in any browser — a single self-contained file, no build step, no backend. It also works as-is on GitHub Pages (Settings → Pages → deploy from `main`).

On Streamlit Community Cloud, deploy this repo with main file path `streamlit_app.py`; it serves the same `index.html` full-page.

## Data note

All figures are illustrative sample data for a fictional carrier. Hour limits, costs, and fatigue thresholds are illustrative settings — set them to an approved FTL scheme, FRM policy, and finance rates before acting on any number.
