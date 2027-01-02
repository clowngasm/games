# Sweet Spot

A match-3 tennis RPG for your phone. One HTML file, nothing to install.

The Kim Chees have your dog, Pocky. You're a washed-up semi-pro who freezes on real courts but is very good in an alley. Fuzzy, your cornerman with wings, files your street fights as clean tennis. Win the prize money from four worlds, pay the ransom, get the dog.

## Play

Download `index.html` and open it in any modern browser. It's built for a phone held upright and works offline.

To play from a link, turn on GitHub Pages for this repository: **Settings > Pages > Deploy from a branch**, then pick `main` and `/ (root)`.

The first launch offers a short tutorial against a Scarecrow who can't hit back. Mostly.

## How it works

You and your opponent take turns on the same 8 by 8 board. First one out of HP loses.

| Tile | What it does |
| --- | --- |
| Red, blue, green, yellow gems | Fill your energy, which pays for spells |
| Smash Ball (tennis ball) | Breaks Guard, then deals damage |
| Water | Heals you |
| Coin | Gold for upgrades |

- **Your turn:** cast any spells you can afford, then swap two gems.
- **Four or five in a row:** always earns another turn.
- **Timing:** tap in the gold zone for a crisp hit. Tap when the ring closes on the ball to block a charged shot.
- **Position:** color matches move both players. Pull a rival to the Net, then hit the open court for double damage.

## What's in it

- Four connected worlds: Town Clay, Night League, Honeycomb Hills and League Finals
- 28 opponents, with a best-of-three boss match in each world
- 35 spells and five classes: Power, Striker, All-Rounder, Tricky and Defensive
- Drill puzzles, upgrades, companions, sponsors and racket charms
- Free play, plus Tour 2 and beyond with higher levels and a special rule in every world

## Saves

Progress saves automatically in your browser, on that device only. Clearing your browser data erases it, so keep a backup:

- **Back up:** open the map's three-line menu and pick **Back up or move save**. Copy the code, or save it as a file.
- **Move:** open the other copy of the game, go to the same screen (or tap **Already playing? Bring your save** on the first one), then paste the code or open the file. You see both saves side by side before anything is replaced.
- **Changed your mind:** **Save I replaced** on that screen brings the previous one back.

## For developers

Everything is in `index.html`: plain JavaScript, canvas and Web Audio, with no libraries or build step needed to run it.

Add `?seed=1` to the address to get the same boards every time. In the browser console:

```js
tennis.help()        // list every command
tennis.test(1, 20)   // run the rule checks and seeded matches
tennis.play("shark") // start a match against any opponent
```

Opponent and spell numbers are in the `TUNE` object.
