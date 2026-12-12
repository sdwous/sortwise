# SortWise — recycle right, measure the impact

Most recycling fails at the bin, not the plant. Contamination — greasy pizza boxes,
plastic film, batteries in the wrong stream — can downgrade or landfill an entire load,
and lithium batteries start fires in collection trucks and MRFs.

SortWise fixes the 3-second sorting decision: type or tap an item and get the correct
stream (recycle / compost / hazardous / landfill), **why**, and how to prep it, from a
curated rules engine covering the most-contaminating household items. Every logged sort
tracks mass diverted from landfill, estimated CO2e avoided (EPA WARM-style factors) and
contamination events avoided, against a monthly goal — the three numbers a campus,
office or city pilot can audit weekly.

## Run it
Zero backend, zero build: open `index.html` in any browser, or use the live demo
linked in the repo description. Progress persists in `localStorage`. Designed to be
QR-linked on public bins.

## Roadmap
Photo recognition, per-city rules (what your MRF actually accepts), QR codes on public
bins, dorm/office leaderboards.

Built for Arbiter Hacks V1 — Theme Track: Rethinking Waste.

## Features
- 27-family curated rules engine with word-boundary, longest-match classification
  (so "candy" never matches "can"), stream + reason + prep steps per item
- Measured impact dashboard: items, kg diverted, CO2e avoided, contamination
  events prevented, monthly goal, last-7-days chart
- Pilot simulator: scale your sorting rate to a dorm/office of 10–1,000 people
- Autocomplete, example chips, copyable impact summary, localStorage persistence
- Accessible (aria-live verdicts, focus states), mobile-first, zero external requests

## How it was built
Single self-contained `index.html` (no build, no backend, no dependencies),
deployed as a static site. Impact factors are EPA WARM-style estimates.

## Measuring success (pilot)
Correct-sort rate (spot audits), kilograms diverted per week, and contamination
events avoided per week — all three tracked in-app from day one.
