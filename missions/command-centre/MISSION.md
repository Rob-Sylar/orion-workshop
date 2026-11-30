# Mission: Command Centre

- **Date:** 2026-11-30
- **Status:** ✓ Complete
- **Asked:** One HUD dashboard that pulls live data from all the other tools, with tiles for each area, a big animated Today panel (greeting, next best action, life score ring), tap-through, "start here" prompts for empty tools, radar sweep, and read-only access.

## What was built
- Today panel: time-of-day greeting, live UK clock, date, a "next best action" picked by priority (overdue bills, over budget, exams within 14 days, overdue goals, study streak, cyber hours behind, gym gaps, unpaid valeting, no applications, empty tools) plus two queued actions.
- Life score ring that fills from the average of how well each area is kept up (gym 3 sessions/week, valeting 2 jobs/week, career applications and goals, cyber hours vs target, study days in the last week, finances money left and savings). Telly is shown but not scored.
- Tiles for Gym, Valeting, Career, Cyber, Study Hub, Finances and Telly, each with a headline number, detail lines, status chip and meter. Empty tools show a dashed "Start here" tile. Every tile taps through to its tool.
- Radar with a sweeping beam and a blip per area (nearer the edge means better kept up), plus links to Orion HQ and the Hub.
- Read-only: the code only ever calls `localStorage.getItem`, wrapped in try/catch.

## How to use
Open it on the same device and browser you use the other tools on. It refreshes when you return to the tab, every minute, and with the Refresh button. Data from other devices won't appear because each tool saves on-device.

## Storage keys read
orion-gym-v1, orion-valet-jobs-v1, orion-career-tracker-v1, orion-cyber-tracker-v1, orion-study-hub-v1, orion-financial-tracker-v1, orion-telly-v1

## Ideas for v2
- Weekly trend sparklines per area
- Editable targets (gym sessions per week etc.)
- Fuel cost and homelab progress tiles
- Streak celebrations and a "perfect week" badge
