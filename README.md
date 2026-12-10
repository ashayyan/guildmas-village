# Guildmas Village 🎄

A tiny gingerbread village built for Factory's **12 Days of Guildmas** (Dec 1–12, 2026).

Open `index.html` in a browser — no build step needed. Snow falls, the lights twinkle, and you can click the houses to light them up.

## Preview

![Guildmas Village — a gingerbread village with lit houses, candy and falling snow](village.png)

## What this repo is for

This one repo is designed to cover several Guildmas stops, one by one:

| Stop | How this repo covers it |
| --- | --- |
| **Wrapped** — Your Repo, Wrapped | Point Wrapped at this public repo. It's a real, public repo with a story to tell. |
| **'Twas the Night** — Factory Automation | `.github/workflows/nightly-naughty-or-nice.yml` — a scheduled automation that runs nightly, scans the repo for TODOs / stale branches, and posts a festive naughty-or-nice list. Run it once, submit the run link + one sentence. |
| **Gingerbread Village** — Workstreams | The village itself: `index.html` — houses, candy, snow. Built as a web page / little scene. Submit a link to the live page / repo / screenshot + a line about how it was built. |
| **Don't Bring Your Backlog Home** | See `BACKLOG.md` — one real stale item in this repo, fixed with Droid and closed with a PR. |

## The village

- `index.html` — the whole village in one file: gingerbread houses, candy canes, a snowman, falling snow, twinkling lights
- Click a house to toggle its lights. Click "Let it snow" for a snow burst.

## The automation

`nightly-naughty-or-nice.yml` runs every night at 02:00 UTC (and on demand):

1. Lists open TODOs in the code
2. Lists stale branches
3. Writes them up as a naughty-or-nice list in the workflow run log

That is the proof-of-run for the 'Twas the Night stop.

## How to use it for Guildmas

1. Push this repo to GitHub as a **public** repo
2. Get your boarding pass at https://factory.com/guildmas (sign in with your Factory email — it sends you a magic code)
3. Work the stops one by one, submitting the links Factory asks for before **Dec 12, 9:00 a.m. Pacific**
4. Share each build with `#Guildmas` and tag `@FactoryDevs` and `@factory`

## Local preview

Just open `index.html`, or:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```
