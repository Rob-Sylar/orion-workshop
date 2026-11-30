# Relay HQ

_Published 2026-11-30 from the relay-hq project (scripts/deploy-hub.mjs). Don't edit this folder by hand: it is rebuilt on every deploy._

## What was asked
A phone-first dashboard for Relay HQ: tell me which AI tool to use for each task so the free tools do the everyday work and Claude's limit is kept for the hard stuff; write the prompt; track every tool's usage limits; a tick-off playbook of ways to stretch each limit; and keep the phone, tablet and PC in step.

## What was built
One self-contained page (works offline once opened):
- **Route**: type a task, get one tool, a backup and the reason, plus a ready-to-copy prompt. Coding and Personal workspaces never mix.
- **Budgets**: one card per tool; log a limit hit, a %, a use, or "works again".
- **Right now** and **Usage saved**: the best free tools at the moment, and how much of this week's work didn't touch Claude.
- **Playbook**: searchable tips with tick boxes, and a Daily Drill that resets each morning.
- **Sync**: optional, through a private GitHub repo with a token that stays on the device. Export/Import as a fallback.

No data is in this page: everything you log stays in your browser (and your private sync repo if you set one up).

## How to use it
Open https://rob-sylar.github.io/orion-workshop/missions/relay-hq/, pick Coding or Personal, type what you need and tap Route. Sync tab → "How to set this up" for syncing devices.

## Ideas for v2
- Save answers to the cache from the phone.
- Weekly usage history charts per tool.
- A "re-verify" button that writes the research prompt for registry facts that have gone stale.
