# Northern Fields call-out roster

Live at **https://nf-roster.capins.workers.dev/**

A Cloudflare Worker (`nf-roster`) that serves the call-out roster page and its small API.
Everything is in `worker.js`: the page's HTML, CSS and script are one string (`HTML`), followed by the
web-app manifest, service worker, icons and the request handler.

## Rotation

- Crews take 7-day blocks in the order A → B → C → D.
- Inside a block, #1 steps through the crew's four slots a day at a time; #2 is the next slot in line.
- **Shift changes are set separately for A & C and for B & D.** A & C share alternate blocks, as do B & D.
  An A & C change swaps A and C from the first A or C block on or after the chosen date, and leaves
  B and D alone; a B & D change does the same for B and D. Setting both to the same date gives
  the order C → D → A → B.

## API

| Path | Method | Notes |
| --- | --- | --- |
| `/api/names` | GET / PUT | Crew names per slot (PUT needs the PIN) |
| `/api/config` | GET / PUT | `{ "ac": ["YYYY-MM-DD"], "bd": ["YYYY-MM-DD"] }`. PUT updates only the keys sent and needs the PIN. An old `{ "swaps": [...] }` value applies to both pairs. |
| `/api/check` | POST | Checks a PIN |

## Deploy

```sh
npx wrangler deploy
npx wrangler secret put EDIT_PIN   # first time only
```
